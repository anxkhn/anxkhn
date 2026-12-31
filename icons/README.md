# Tech stack icons

These SVG strips are committed here so the profile README does not break when a hosted icon API goes down. Most tiles come from [LelouchFR/skill-icons](https://github.com/LelouchFR/skill-icons/tree/main/assets).

| strip | icons, in order |
| :-- | :-- |
| `programming.svg` | python, rust, golang, typescript, javascript, swift, kotlin, ruby, c, cpp, java, lean4 |
| `ai-ml.svg` | pytorch, huggingface, pydantic, streamlit, gradio, numpy, pandas, scikitlearn |
| `llm-vector.svg` | mcp, ollama, vllm, langchain, llamaindex, qdrant, chromadb, pinecone, n8n |
| `backend.svg` | fastapi, rails, django, flask, nodejs, expressjs, nestjs, grpc |
| `frontend.svg` | react, nextjs, tanstack, html, css, webassembly, webgpu, threejs, zed |
| `ui-libraries.svg` | tailwindcss, shadcn, materialui, bootstrap, picocss |
| `database.svg` | postgresql, sqlite, redis, mysql, mariadb, mongodb, supabase, pocketbase, bigquery |
| `cloud-edge.svg` | cloudflare, workers, aws, lambda, gcp, azure, vercel |
| `tools.svg` | linux, docker, kubernetes, git, bash, githubactions, playwright, selenium, postman, airflow, spark |

`zed` is the skill-icons Zed tile. It stands for GPUI, Zed's UI framework.

skill-icons has no tile for four tools. These use the project's own mark on the same tile (`256x256`, `rx="60"`, `#242938` dark, `#F4F2ED` light):

| tile | source of the mark |
| :-- | :-- |
| `lean4` | [leanprover/vscode-lean4](https://github.com/leanprover/vscode-lean4/tree/master/vscode-lean4/media), redrawn as strokes |
| `vllm` | [Simple Icons](https://simpleicons.org/?q=vllm), with the two vLLM brand colors |
| `chromadb` | [chroma-core/chroma](https://github.com/chroma-core/chroma/blob/main/docs/mintlify/images/favicon.svg) |
| `webgpu` | [gpuweb/gpuweb](https://github.com/gpuweb/gpuweb/tree/main/logo), one shade lighter on the dark tile for contrast |

Each icon sits on a `300`-unit horizontal grid. Use the `*-auto.svg` source when it exists so the strip follows the light or dark theme. Prefix every internal `id` per icon so gradients do not collide.
