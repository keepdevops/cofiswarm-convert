# cofiswarm-convert

Self-supporting Go module that runs a small HTTP job queue for converting Hugging Face models to quantized MLX weights.

Part of [Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/).

## What it does

`cofiswarm-convert` accepts a conversion request, runs `src/gguf_to_mlx.py` in the background, and exposes job status over HTTP. The Python converter downloads weights from a Hugging Face repo id and writes quantized MLX output via `mlx_lm.convert`. Despite the script name, the service input is an HF repo id (`hf_repo`), not a local GGUF file path.

Default listen address: `:8015` (`-listen`).

## HTTP API

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/healthz` | Liveness probe; responds `ok` |
| `POST` | `/api/models/convert` | Enqueue a conversion job |
| `GET` | `/api/models/convert/{job_id}` | Job status |

### `POST /api/models/convert`

Request body:

```json
{
  "hf_repo": "org/model-name",
  "output_name": "my-model-4bit",
  "q_bits": 4
}
```

- `hf_repo` (required) — Hugging Face repository id
- `output_name` (required) — directory name under the MLX output root
- `q_bits` — `8` or `4`; any value other than `8` is treated as `4` (default)

Response `202 Accepted`:

```json
{ "job_id": "cvt_…", "status": "running" }
```

### `GET /api/models/convert/{job_id}`

Returns the in-memory job record (`id`, `status`, `step`, `pct`, `output`, `error`, `hf_repo`, `output_name`, `created_at`). Unknown ids return `404` with `{"error":"unknown job"}`.

## Conversion pipeline

`internal/jobs` spawns:

```text
$COFISWARM_CONVERT_PYTHON $COFISWARM_CONVERT_SCRIPT \
  --hf-repo <hf_repo> --output <output_dir>/<output_name> --q-bits <n>
```

and streams NDJSON progress lines from stdout into the job (`status`, `step`, `pct`, `output`, `error`).

| Variable | Default | Role |
|----------|---------|------|
| `COFISWARM_CONVERT_PYTHON` | `python3` | Interpreter used to run the converter |
| `COFISWARM_CONVERT_SCRIPT` | resolved `src/gguf_to_mlx.py` | Converter script path |
| `COFISWARM_CONVERT_OUTPUT_DIR` | `$XDG_DATA_HOME/cofiswarm/models/MLX` (else `~/.local/share/cofiswarm/models/MLX`) | Base directory for MLX weights |
| `HF_TOKEN` | _(empty)_ | Passed through as `--hf-token` for gated/private repos |

Script resolution order when `COFISWARM_CONVERT_SCRIPT` is unset: next to the binary (`src/gguf_to_mlx.py` or `../src/…`), then repo-relative `src/gguf_to_mlx.py`.

## Python requirements

The converter needs a Python 3 environment with [`mlx_lm`](https://pypi.org/project/mlx-lm/) installed (`from mlx_lm import convert`). Optionally set `HF_TOKEN` (or pass it via the env above) for gated models.

## Build and run

```bash
make build
# or: go build -o bin/cofiswarm-convert ./cmd/cofiswarm-convert

./bin/cofiswarm-convert -listen :8015
```

Tests (layout check + HTTP gate with a fake converter script):

```bash
make test
```

### Optional observer presence

Default-off. When set:

- `COFISWARM_NATS_URL` — announce on the NATS observer bus (`convert` component)
- `COFISWARM_BRIDGE_URL` — broker-free presence over the zmq bridge

## Scripts

| Path | Role |
|------|------|
| `scripts/convert-to-mlx.sh` | Standalone batch helper that converts fixed Qwen2.5-14B / Llama-3.1-8B GGUF paths under `$MATRIX_MODEL_DIR` into MLX dirs (expects a conda `mlx-env` and an older `gguf_to_mlx.py` CLI with `--gguf-path` / `--mlx-path`) |
| `scripts/mlx-conversion.sh` | Regenerates `scripts/convert-to-mlx.sh` into this repo’s `scripts/` directory |

The HTTP service path above is the supported API; these shell scripts are separate offline helpers and are not invoked by the Go server.

## Legacy C++

`legacy/cpp/` holds the previous httplib-based convert routes (`proxy_routes_convert*.{h,cpp}`) that forked a shell running the Python converter. Kept for reference; the live service is the Go binary in `cmd/cofiswarm-convert`.

## Layout

```text
cmd/cofiswarm-convert/   # main: -listen, optional bus presence
internal/httpapi/        # /healthz and /api/models/convert*
internal/jobs/           # queue, python3 spawn, NDJSON progress
internal/bus/            # optional NATS .convert.{info,health}
internal/xdgpath/        # XDG config/state/log roots
src/gguf_to_mlx.py       # HF → quantized MLX (mlx_lm)
scripts/                 # offline conversion helpers
legacy/cpp/              # prior C++ route implementation
test/                    # standalone layout + HTTP gate
```

## License

Apache License 2.0. Copyright 2026 Bret Kuhne, Coficube LLC.
