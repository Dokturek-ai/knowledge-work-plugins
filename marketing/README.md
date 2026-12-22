# Marketing (`marketing`)

Pomáhá s kampaněmi a texty pro lékaře: newsletter, e-mailové sekvence, texty na web a sociální sítě, kontrola tónu značky a SEO.

Pro koho: Filip (obchod a marketing).

## Jak plugin správně použít

> [!IMPORTANT]
> Výstup je vždy koncept. Klinická tvrzení musí před zveřejněním potvrdit Anna.

| Otázka | Odpověď |
| --- | --- |
| **Kdy ho použít?** | Plánujete kampaň, píšete text pro web, newsletter nebo sociální sítě, nebo kontrolujete tón a SEO. |
| **Kdy ne?** | Píšete jedné konkrétní ordinaci: použijte `sales:draft-outreach`. Upravujete text v aplikaci: použijte `design:ux-copy`. |
| **Co připravit?** | Cíl, publikum, kanál, jednu požadovanou akci čtenáře a doložená fakta. Pro kontrolu vložte celý text. |
| **Co dostanete?** | Plán kampaně, návrh textu, sekvenci e-mailů nebo seznam oprav s konkrétním zněním. |
| **Co zkontrolovat?** | Tvrzení o funkcích, ceně a výsledcích. Slevy, reference a čísla, které nemáte doložené, do textu nepatří. |

Zkopírujte a doplňte údaje v lomených závorkách:

```text
/marketing:draft-content
Formát: <newsletter / příspěvek / stránka>
Téma: <o čem>
Publikum: <praktičtí lékaři / sestry>
Co má čtenář udělat: <jedna akce>
Podklady: <vložte text nebo odkaz>
```

Hotový text před zveřejněním zkontrolujte skillem `/marketing:brand-review`.

## Instalace v Claude Code

```text
/plugin marketplace add Dokturek-ai/knowledge-work-plugins
/plugin install marketing@dokturek-work
```

V Claude Desktop a Cowork otevřete **Customize → Plugins**, přidejte marketplace z repozitáře a zadejte `Dokturek-ai/knowledge-work-plugins`. [Návod Anthropicu](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · Instalaci v těchto aplikacích jsme neověřili.

### Než začnete

- **Fakta o Doktůrku** čte plugin z privátního repozitáře `Dokturek-ai/dokturek-docs`. V Claude Code potřebujete přihlášené `gh` nebo místní kopii repozitáře, v claude.ai konektor GitHub. Bez přístupu plugin fakta neověří; doplňte je do zadání.
- **Slack** připojíte v Claude Code příkazem `/mcp` a přihlášením. Bez připojení vložte potřebný text do zadání.

## Skilly

Skill se spustí sám podle zadání, nebo ho zavolejte jménem, například `/marketing:campaign-plan`.

| Skill | K čemu slouží |
| --- | --- |
| `campaign-plan` | Plán kampaně: cíl, publikum, sdělení, kanály, kalendář (Meta reklamy, newsletter). |
| `draft-content` | Návrh textu pro veřejné kanály: web, newsletter, sociální sítě, tiskové zprávy. Podklady pro jednu ordinaci připraví `sales:create-an-asset`. |
| `email-sequence` | Sekvence e-mailů pro seznam nebo segment lékařů s jednou výzvou k akci v každém e-mailu. Zprávu jedné ordinaci napíše `sales:draft-outreach`. |
| `brand-review` | Kontrola marketingových a obchodních textů proti hlasu a slovníku Doktůrku z `DESIGN.md` a českým pravidlům psaní. Texty v aplikaci kontroluje `design:ux-copy`. |
| `seo-audit` | SEO audit `dokturek.ai` a `get.dokturek.ai` pro české hledané výrazy. |

## Jak plugin pracuje

- Každý skill nejdřív načte [kontext Doktůrku](shared/dokturek-context.md): tým, zdroje pravdy, pravidla pro data a potvrzování, hlas značky a předávání jiným pluginům.
- Odpovídá česky. Fakta o Doktůrku cituje z `dokturek-docs` a u tvrzení značí jistotu: [Z] ověřeno s důkazem, [P] předpoklad, [N] neověřeno.
- Texty nenabízejí slevy, pobídky ani časově omezené nabídky; cenu uvádějí jen odkazem na `dokturek.ai/cenik`. Reference a případové studie ordinací před 1. 1. 2027 skill nevymýšlí.
- Klinická tvrzení v textech potvrzuje Anna. Tvrzení o MDR, certifikaci nebo přesnosti AI skill nepřipustí, pokud je dokumenty nedokládají.

## Konektory

Viz [CONNECTORS.md](CONNECTORS.md).

## Původ

Plugin vychází z pluginu `marketing` v [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) (Apache 2.0). Změny pro Doktůrek popisuje [CHANGELOG](https://github.com/Dokturek-ai/knowledge-work-plugins/blob/main/CHANGELOG.md).
