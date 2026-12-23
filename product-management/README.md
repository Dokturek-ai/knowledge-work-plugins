# Produkt (`product-management`)

Pomáhá s produktovou prací mimo návrh klinických obrazovek: specifikace, roadmapa, týdenní sprinty v GitHub Issues, reporty pro tým a vedení a vyhodnocení rozhovorů s lékaři.

Pro koho: Honza (rozsah a priority) a Petr (technika, registr rozhodnutí).

## Jak plugin správně použít

> [!IMPORTANT]
> Plugin navrhuje, nerozhoduje. Issues, milníky a změny dokumentů provede až po vašem potvrzení přesného seznamu.

| Otázka | Odpověď |
| --- | --- |
| **Kdy ho použít?** | Píšete specifikaci neklinické funkce, měníte roadmapu, plánujete sprint, připravujete report nebo vyhodnocujete rozhovory. |
| **Kdy ne?** | Navrhujete klinickou obrazovku: použijte `ehr-design`. Stand-upy a zápisy z porad dělá OpenClaw. |
| **Co připravit?** | Problém a pro koho ho řešíte, omezení, termín a odkaz na související issue nebo rozhodnutí. Rozhovory vkládejte anonymizované. |
| **Co dostanete?** | Specifikaci, návrh změny roadmapy jako diff, plán sprintu, report nebo přehled zjištění. |
| **Co zkontrolovat?** | Že rozsah odpovídá prvnímu dni provozu a že návrh rozhodnutí má vlastníka a není vydávaný za schválený. |

Zkopírujte a doplňte údaje v lomených závorkách:

```text
/product-management:write-spec
Problém: <co dnes nefunguje a komu>
Cíl: <co se má změnit>
Mimo rozsah: <co neřešit>
Omezení a termín: <popis>
Související issue: <odkaz>
```

## Instalace v Claude Code

```text
/plugin marketplace add Dokturek-ai/knowledge-work-plugins
/plugin install product-management@dokturek-work
```

V Claude Desktop a Cowork otevřete **Customize → Plugins**, přidejte marketplace z repozitáře a zadejte `Dokturek-ai/knowledge-work-plugins`. [Návod Anthropicu](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · Instalaci v těchto aplikacích jsme neověřili.

### Než začnete

- **Fakta o Doktůrku** čte plugin z privátního repozitáře `Dokturek-ai/dokturek-docs`. V Claude Code potřebujete přihlášené `gh` nebo místní kopii repozitáře, v claude.ai konektor GitHub. Bez přístupu plugin fakta neověří; doplňte je do zadání.
- **Slack a Notion** připojíte v Claude Code příkazem `/mcp` a přihlášením. Bez připojení vložte potřebný text do zadání.

## Skilly

Skill se spustí sám podle zadání, nebo ho zavolejte jménem, například `/product-management:write-spec`.

| Skill | K čemu slouží |
| --- | --- |
| `write-spec` | Specifikace neklinické funkce (onboarding ordinace, předplatné, migrace, web); klinické obrazovky předá `ehr-design`. |
| `roadmap-update` | Návrh změny `wiki/planovani/produktova-roadmapa.md` jako diff. |
| `sprint-planning` | Týdenní sprint jako milník v GitHub Issues `dokturek-docs`; issues zakládá až po potvrzení. |
| `stakeholder-update` | Report pro tým, vedení, poradce nebo pilotní ordinaci ze `STAV.md` a registru. |
| `synthesize-research` | Vyhodnocení rozhovorů s lékaři a zpětné vazby z pilotu. |
| `product-brainstorming` | Hledání nápadů vůči rozsahu prvního dne a hlavnímu sdělení. |

## Jak plugin pracuje

- Každý skill nejdřív načte [kontext Doktůrku](shared/dokturek-context.md): tým, zdroje pravdy, pravidla pro data a potvrzování, hlas značky a předávání jiným pluginům.
- Odpovídá česky. Fakta o Doktůrku cituje z `dokturek-docs` a u tvrzení značí jistotu: [Z] ověřeno s důkazem, [P] předpoklad, [N] neověřeno.
- Rozhodnutí skill nikdy nepřijímá. Navrhne položku R nebo Q do registru `rozhodnuti/README.md` s vlastníkem.
- Issues, milníky, změny stavů a příspěvky do Slacku připraví jako návrh a provede je až po Vašem potvrzení.
- Stand-upy, zápisy z porad a připomínky dělá týmový asistent OpenClaw; plugin je neduplikuje.

## Konektory

Viz [CONNECTORS.md](CONNECTORS.md).

## Původ

Plugin vychází z pluginu `product-management` v [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) (Apache 2.0). Změny pro Doktůrek popisuje [CHANGELOG](https://github.com/Dokturek-ai/knowledge-work-plugins/blob/main/CHANGELOG.md).
