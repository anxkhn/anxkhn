# Tech stack icons

These SVG strips are generated from the source SVGs in [LelouchFR/skill-icons](https://github.com/LelouchFR/skill-icons/tree/main/assets) (a fork of [tandpfun/skill-icons](https://github.com/tandpfun/skill-icons/tree/main/icons)) and committed here so the profile README does not break when hosted icon APIs go down.

## Rows

- `languages.svg`: `python-auto`, `rust-auto`, `golang`, `typescript`, `swift`, `kotlin-auto`, `cpp`
- `ai-agents.svg`: `pytorch-auto`, `huggingface-auto`, `ollama-auto`, `mcp-auto`, `langchain-auto`, `qdrant-auto`, `pydantic-auto`
- `backend-edge.svg`: `fastapi`, `rails`, `nextjs-auto`, `react-auto`, `cloudflare-auto`, `postgresql-auto`, `redis-auto`, `sqlite`
- `systems-infra.svg`: `docker-auto`, `linux-auto`, `git-auto`, `bash-auto`, `playwright-auto`, `aws-auto`, `gcp-auto`

## Adding or updating icons

1. Browse available SVGs in [LelouchFR/skill-icons/assets](https://github.com/LelouchFR/skill-icons/tree/main/assets) (prefer `*-auto.svg` when available so light and dark themes switch automatically).
2. Each icon is `256x256` placed on a `300`-unit horizontal grid (`translate(index * 300, 0)`), with outer `viewBox="0 0 (n*300 - 44) 256"` and `width="(n*300 - 44) * 48/256"`, `height="48"`.
3. Namespace any internal `defs`/`gradient`/`clipPath` IDs per icon so gradients do not collide across icons in the same strip.
