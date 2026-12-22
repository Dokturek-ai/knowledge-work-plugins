# Konektory: Marketing

Skilly odkazují na nástroje obecnou kategorií se znaky `~~` (například `~~chat`). Tabulka uvádí, čím je kategorie v Doktůrku obsazená a jestli plugin konektor přibaluje v `.mcp.json`.

| Kategorie | Nástroj v Doktůrku | Server v `.mcp.json` | Poznámka |
| --- | --- | --- | --- |
| `~~chat` | Slack | slack |  |
| `~~CRM` | Pipedrive | — | Konektor není součástí pluginu. |
| `~~knowledge base` | `dokturek-docs` (hlas značky v `zdroje/design/Doktůrek-brand/DESIGN.md`) | — | V Claude Code přes `gh` nebo místní klon, v claude.ai přes konektor GitHub. Notion je jen archiv pro čtení. |
| `~~email marketing, ~~marketing automation` | — | — | Nástroj pro newsletter dokumentace neuvádí; skill připraví text ke zkopírování. |
| `~~product analytics, ~~SEO tools` | — | — | Bez připojeného nástroje skill pracuje s exporty a veřejnými daty. |

Kategorie bez nástroje skill obejde: pracuje s vloženým textem nebo nahraným souborem a řekne, co nepoužil. Přidání konektoru popisuje [CONTRIBUTING](https://github.com/Dokturek-ai/knowledge-work-plugins/blob/main/CONTRIBUTING.md#konektory).
