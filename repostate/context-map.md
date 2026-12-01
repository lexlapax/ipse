# Agent context map

Static structural map for Ipse. [AGENTS.md](../AGENTS.md) sets the repository contract, invariants, and source conventions.

## Start here

| Path | Role | Read when |
| --- | --- | --- |
| [AGENTS.md](../AGENTS.md) | Repository rules, invariants, dependency policy, and commands | Every session |
| [repostate/context-map.md](context-map.md) | This structural map | Every session |
| [repostate/machine.json](machine.json) | Self-contained workflow state machine (`python3 repostate/repostate.py status`, plus [milestone-delivery](workflows/milestone-delivery.json)) | Every session |
| [README.md](../README.md) | Current behavior and credential-free quick start | First orientation or user-facing changes |
| [docs/plan.md](../docs/plan.md) | Priorities, active milestone scope, and acceptance criteria | Choosing or verifying a milestone |
| [docs/index.md](../docs/index.md) | Documentation map and operator/developer audience boundary | Updating any manual or guide |
| [docs/developer/architecture.md](../docs/developer/architecture.md) | Process ownership and trust boundaries | Changing host runtime or extension boundaries |
| [docs/developer/dependencies.md](../docs/developer/dependencies.md) | Dependency inventory and approval policy | Before adding or changing any dependency or helper |
| [docs/developer/testing.md](../docs/developer/testing.md) | Verification procedures and fixture boundaries | Running source or installed checks |
| [docs/operator/index.md](../docs/operator/index.md) | Operator manual entry point | Changing user-facing commands or recovery |
| [docs/developer/index.md](../docs/developer/index.md) | Contributor training manual entry point | Changing internals or extension SDK |

## Key areas

- `lib/ipse/`: Elixir/OTP host runtime (application, config, session, journal, extension SDK, providers, tools, MCP, CLI).
- `extensions/`: Bundled (`extensions/bundled/`) and optional (`extensions/knowledge/`) domain feature packages.
- `native/`: Small Rust OS helpers (`priv/ipse-runner`, optional `ipse-pdf`).
- `dev/`: Build/packaging scripts (`dev/build.sh`, `dev/package.sh`), docs checker (`elixir dev/check-docs.exs`), evaluation and verification harnesses.
- `test/`: Matching host (`test/ipse/`), extension (`test/extensions/`), and dev-tool (`test/dev/`) tests.
- `.githooks/pre-commit`: Local pre-commit guard (`python3 repostate/repostate.py guard pre-commit`).
