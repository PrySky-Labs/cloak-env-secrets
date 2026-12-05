**Env Shield** — zero-dependency local secret leak scanner, `.env.example` sanitizer, and one-step `.gitignore / .claudeignore / .cursorignore / .aiexclude` lock by **[PrySky Labs](https://prysky.com)**.

![Env Shield Demo](https://raw.githubusercontent.com/alter7/alter7/main/cloak-env-secrets-demo.gif)

## Features
- **Redacted Workspace Leak Audit (`env_shield_scan`):** Detects hardcoded OpenAI, Anthropic, Gemini, GitHub, AWS, Slack, and DB credentials without echoing raw secret values into AI chat context.
- **1-Step Git & AI Ignore Shield (`env_shield_protect_ignores`):** Locks `.env`, `.pem`, and `.key` across `.gitignore`, `.claudeignore`, `.cursorignore`, and `.aiexclude`.
- **Safe Template Builder (`env_shield_generate_example`):** Generates shareable `.env.example` files with comments preserved and secrets stripped.
- **IDE Companion:** Pair with the visual zero-flash screen masker on [Open VSX](https://open-vsx.org/extension/PRYSKY-Studio/cloak-env-secrets) & [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=PRYSKY-Studio.cloak-env-secrets).
