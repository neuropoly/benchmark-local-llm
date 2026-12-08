# Running the lab model server on tassan

The server moved to its own repo, **[neuropoly/vllm-server](https://github.com/neuropoly/vllm-server)** (December 2026). The NeuroPoly admins deploy it on tassan under `/opt/vllm` (with ansible), and it runs as the `vllm` service account, so it no longer depends on who started it. Lab members only need [`USER_GUIDE.md`](USER_GUIDE.md).

## Who does what

| What | Who | How |
|---|---|---|
| Start, stop, status, logs, change the model | any lab member, on tassan | `vllm-server status`, `start`, `stop [--force]`, `logs vllm`, `model` ([commands](https://github.com/neuropoly/vllm-server#commands)) |
| Checks and setup (preflight, install, PDF check) | NeuroPoly admins and the `vllm_server_admin` group | `vllm-admin preflight`, `setup vllm`, `setup search`, `check-pdf` |
| Change the server scripts or settings | anyone, by pull request | a PR in neuropoly/vllm-server; once merged, open an issue in [neuropoly/computers](https://github.com/neuropoly/computers) to ask the admins for a redeploy |
| The lab key | NeuroPoly admins | deployed to `/opt/vllm/vllm.key`, readable by lab members; the client installer fetches it |

`vllm-server stop` refuses while requests are running (someone is using it); `--force` stops anyway. Nothing restarts the server after a tassan reboot: `vllm-server start` (about a minute).

To try a change before the PR, run a copy of the scripts in your own home with `VLLM_ROOT` and `GPU` set (see the vllm-server README), on a card nobody uses.

## Ports on tassan

All bound to `127.0.0.1`; clients reach 8000 and 8002 through their SSH tunnel.

| tassan port | what | laptop side (tunnel) |
|---|---|---|
| 8000 | the PDF proxy (`doc_proxy.py`): what every client talks to | 8001 |
| 8010 | vLLM itself, behind the proxy | not forwarded |
| 8002 | the web search MCP server | 8002 |
| 8888 | SearXNG, only the MCP server queries it | not forwarded |

The client scripts in `client/` have 8000 and 8002 written in: change both sides together.

## History

Until December 2026 the server scripts lived here, in `lab_server/cluster/`, and ran from one person's home (`~/llm-bench`). They are in the git history (last version: commit `e98b671`). How the setup was built, and the benchmarks that led to it, are in [`PLAN.md`](PLAN.md).
