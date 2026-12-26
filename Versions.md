| Version | Date | Changes |
|---|---|---|
| 0.9.0 | 2026-12-25 | `kvfit` counts a quantized KV cache (`--kv`, registry `kv_cache`); a budget of 0 is refused. |
| 0.8.1 | 2026-12-25 | `bench` refuses `--ctx`, `--runs` and `--predict` below 1; a run whose prompt was cut is an error and never a baseline. |
| 0.7.2 | 2026-12-22 | Models under 2 GB no longer make a quiet host busy; `pick --role llm` uses a host that only has a model loaded; `status` says when a loaded model goes. |
| 0.7.1 | 2026-12-12 | Research note: Qwen4-35B-A3B on a 12 GB card. Released with 0.7.2. |
| 0.7.0 | 2026-12-03 | `bench`: speed of an Ollama model against a stored baseline. |
| 0.6.0 | 2026-12-03 | `kvfit`: the largest context that stays on the GPU. |
| 0.5.0 | 2026-12-03 | `status` marks a host whose model is split between card and processor as degraded. |
| 0.4.0 | 2026-11-21 | `draining`, `ready` and `idle.max_pending`; the registry has a `schema_version`. |
| 0.3.0 | 2026-11-18 | `free`, `--json` for every command, a warning about old ComfyUI-Manager snapshots, temperature and power in `status`. |
| 0.2.0 | 2026-11-15 | First public release. Held VRAM on idle hosts is reported; `pick --vram` notes when a job will not fit; README, SECURITY.md. |
| 0.1.0 | 2026-11-15 | First version (private): `lw.py` with hosts, status, where, pick, place and doctor; registry format; idle rules; placement; probes; unit and leak tests. |

Upgrading: update the plugin with `/plugin` in Claude Code. Your registry lives outside the plugin and is kept. The full changelog is [CHANGELOG.md](https://github.com/m4bwav/labwright/blob/main/skills/labwright/CHANGELOG.md).
