# Právo (`legal`)

Připraví podklady k smlouvám s ordinacemi, zpracovatelským smlouvám (DPA), NDA, GDPR a rizikům. Advokát zatím není angažovaný, proto každý výstup končí seznamem bodů pro právníka.

Pro koho: Honza (smlouvy se zákazníky), Petr a poradce Lukáš Peter (GDPR, MDR).

## Jak plugin správně použít

> [!IMPORTANT]
> Výstup není právní rada ani schválení. Nic podle něj nepodepisujte. Rozhoduje Honza a sporné body patří advokátovi.

| Otázka | Odpověď |
| --- | --- |
| **Kdy ho použít?** | Dostali jste smlouvu, DPA nebo NDA, ověřujete dodavatele nebo potřebujete zmapovat rizika z pohledu GDPR. |
| **Kdy ne?** | Potřebujete kvalifikaci nebo třídu podle MDR či AI Act: použijte `mdr-compliance` nebo `cz-health-ai` z marketplace `dokturek-team`. |
| **Co připravit?** | Celý text smlouvy včetně příloh, na čí straně jste a co je pro vás nepřijatelné. Osobní údaje fyzických osob předem začerněte. |
| **Co dostanete?** | Seznam odchylek a rizik, návrh úprav a body pro právníka. U NDA zařazení GREEN, YELLOW nebo RED. |
| **Co zkontrolovat?** | Citovaná ustanovení proti originálu. GREEN je doporučení, ne souhlas s podpisem. |

Zkopírujte a doplňte údaje v lomených závorkách:

```text
/legal:review-contract
<přiložte soubor nebo vložte text smlouvy>
Naše strana: <kdo jsme ve smlouvě, například odběratel>
Protistrana: <ordinace / dodavatel>
Nejvíc nás zajímá: <odpovědnost / údaje / ukončení>
Vypiš rizika, návrh úprav a otázky pro právníka.
```

## Instalace v Claude Code

```text
/plugin marketplace add Dokturek-ai/knowledge-work-plugins
/plugin install legal@dokturek-work
```

V Claude Desktop a Cowork otevřete **Customize → Plugins**, přidejte marketplace z repozitáře a zadejte `Dokturek-ai/knowledge-work-plugins`. [Návod Anthropicu](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · Instalaci v těchto aplikacích jsme neověřili.

### Než začnete

- **Fakta o Doktůrku** čte plugin z privátního repozitáře `Dokturek-ai/dokturek-docs`. V Claude Code potřebujete přihlášené `gh` nebo místní kopii repozitáře, v claude.ai konektor GitHub. Bez přístupu plugin fakta neověří; doplňte je do zadání.
- **Slack a Notion** připojíte v Claude Code příkazem `/mcp` a přihlášením. Bez připojení vložte potřebný text do zadání.

## Skilly

Skill se spustí sám podle zadání, nebo ho zavolejte jménem, například `/legal:review-contract`.

| Skill | K čemu slouží |
| --- | --- |
| `review-contract` | Revize smlouvy nebo DPA s ordinací: odchylky, rizika, návrh úprav. |
| `triage-nda` | Rychlé zařazení NDA podle českého práva: GREEN, YELLOW, RED. Výsledek je doporučení pro Honzu, bez něj se nic nepodepisuje. |
| `compliance-check` | GDPR, stav DPA a DPIA, retence dokumentace podle vyhlášky 444/2024 Sb.; MDR předá pluginu `mdr-compliance`. |
| `legal-risk-assessment` | Posouzení právního a smluvního rizika s vlastníkem a návrhem položky do registru. |
| `legal-response` | Textový návrh odpovědi na právní dotaz, například předání žádosti pacienta ordinaci jako správci. Nic neodesílá. |
| `vendor-check` | Kontrola dodavatele jako dalšího zpracovatele podle čl. 28 odst. 2 a 4 GDPR: povolení správce, smlouva se stejnými povinnostmi, zpracování v EU/EHP, uvedení v příloze DPA, SCC při přenosu mimo EHP. |

## Jak plugin pracuje

- Každý skill nejdřív načte [kontext Doktůrku](shared/dokturek-context.md): tým, zdroje pravdy, pravidla pro data a potvrzování, hlas značky a předávání jiným pluginům.
- Odpovídá česky. Fakta o Doktůrku cituje z `dokturek-docs` a u tvrzení značí jistotu: [Z] ověřeno s důkazem, [P] předpoklad, [N] neověřeno.
- Výstupy nejsou právní rada. Šablonu DPA skill nikdy nepředstaví jako hotovou k podpisu.

## Konektory

Viz [CONNECTORS.md](CONNECTORS.md).

## Původ

Plugin vychází z pluginu `legal` v [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) (Apache 2.0). Změny pro Doktůrek popisuje [CHANGELOG](https://github.com/Dokturek-ai/knowledge-work-plugins/blob/main/CHANGELOG.md).
