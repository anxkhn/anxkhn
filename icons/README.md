# Tech stack icons

These SVG strips are generated from the source SVGs in [LelouchFR/skill-icons](https://github.com/LelouchFR/skill-icons/tree/main/assets) (a fork of [tandpfun/skill-icons](https://github.com/tandpfun/skill-icons/tree/main/icons)) and committed here so the profile README does not break when hosted icon APIs go down.

## Rows

- `programming.svg`: `python-auto`, `golang`, `c`, `cpp`, `ruby`, `rust-auto`, `java-auto`
- `frontend.svg`: `html`, `css`, `javascript`, `typescript`, `react-auto`, `nextjs-auto`
- `ui-libraries.svg`: `bootstrap`, `tailwindcss-auto`, `picocss-auto`, `materialui-auto`, `shadcn-auto`
- `backend.svg`: `fastapi`, `flask`, `django`, `nodejs-auto`, `expressjs-auto`, `nestjs-auto`, `rails`
- `database.svg`: `mongodb`, `mysql-auto`, `postgresql-auto`, `sqlite`, `redis-auto`, `supabase-auto`, `pocketbase-auto`
- `ai-ml.svg`: `pytorch-auto`, `huggingface-auto`, `streamlit-auto`, `gradio-auto`, `pydantic-auto`
- `llm-vector.svg`: `ollama-auto`, `llamaindex-auto`, `langchain-auto`, `pinecone-auto`, `qdrant-auto`, `n8n-auto`, `mcp-auto`
- `tools.svg`: `git-auto`, `bash-auto`, `linux-auto`, `postman`, `docker-auto`, `playwright-auto`, `selenium`

## Adding or updating icons

1. Browse available SVGs in [LelouchFR/skill-icons/assets](https://github.com/LelouchFR/skill-icons/tree/main/assets) (prefer `*-auto.svg` when available so light and dark themes switch automatically).
2. Each icon is `256x256` placed on a `300`-unit horizontal grid (`translate(index * 300, 0)`), with outer `viewBox="0 0 (n*300 - 44) 256"` and `width="(n*300 - 44) * 48/256"`, `height="48"`.
3. Namespace any internal `defs`/`gradient`/`clipPath` IDs per icon so gradients do not collide across icons in the same strip.
