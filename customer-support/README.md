# Podpora (`customer-support`)

Pomáhá s požadavky ordinací od začátku placeného provozu: třídění, odpovědi lékařům, eskalace, dohledání odpovědi a články do znalostní báze.

Pro koho: tým, který od 1. 1. 2027 obsluhuje platící ordinace.

## Jak plugin správně použít

> [!IMPORTANT]
> Nevkládejte jméno, rodné číslo ani zdravotní údaje pacienta. Pokus o eRecept s nejasným výsledkem nikdy neopakujte. Zadejte ho do `/customer-support:ticket-triage`, předá ho k řešení jako incident.

| Otázka | Odpověď |
| --- | --- |
| **Kdy ho použít?** | Ordinace něco hlásí nebo se ptá a vy potřebujete určit prioritu, připravit odpověď nebo předat problém správnému člověku. |
| **Kdy ne?** | Jde o výpadek nebo možný únik údajů: použijte `operations:incident-response`. Klinický dotaz patří Anně. |
| **Co připravit?** | Co ordinace napsala (bez údajů pacienta), kdy se to stalo, koho se to týká a co už jste zkusili. |
| **Co dostanete?** | Prioritu a vlastníka, návrh odpovědi, podklad pro eskalaci nebo článek do znalostní báze. |
| **Co zkontrolovat?** | Že odpověď neslibuje termín a netvrdí, že je něco vyřešené nebo předané, pokud se to nestalo. Odesíláte ji vy. |

Zkopírujte a doplňte údaje v lomených závorkách:

```text
/customer-support:ticket-triage
Co ordinace hlásí: <popis bez údajů pacienta>
Kdy: <datum a čas>
Prostředí: <demo / ostrý provoz>
Dopad: <jeden uživatel / celá ordinace>
Co jsme zkusili: <kroky>
```

Obvyklé pořadí: `ticket-triage`, potom `customer-research` nebo `customer-escalation`, nakonec `draft-response`. Opakovaný dotaz zpracujte do `kb-article`.

## Instalace v Claude Code

```text
/plugin marketplace add Dokturek-ai/knowledge-work-plugins
/plugin install customer-support@dokturek-work
```

V Claude Desktop a Cowork otevřete **Customize → Plugins**, přidejte marketplace z repozitáře a zadejte `Dokturek-ai/knowledge-work-plugins`. [Návod Anthropicu](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · Instalaci v těchto aplikacích jsme neověřili.

### Než začnete

- **Fakta o Doktůrku** čte plugin z privátního repozitáře `Dokturek-ai/dokturek-docs`. V Claude Code potřebujete přihlášené `gh` nebo místní kopii repozitáře, v claude.ai konektor GitHub. Bez přístupu plugin fakta neověří; doplňte je do zadání.
- **Slack a Notion** připojíte v Claude Code příkazem `/mcp` a přihlášením. Bez připojení vložte potřebný text do zadání.

## Skilly

Skill se spustí sám podle zadání, nebo ho zavolejte jménem, například `/customer-support:ticket-triage`.

| Skill | K čemu slouží |
| --- | --- |
| `ticket-triage` | Zařazení a priorita požadavku; selhání eReceptu nebo eNeschopenky jde do řešení incidentu. |
| `draft-response` | Návrh odpovědi lékaři nebo sestře: klidně, konkrétně, s dalším krokem. |
| `customer-escalation` | Eskalace na správného vlastníka (Petr, Kuba, Martin Marhold, Anna, Honza). |
| `customer-research` | Dohledání odpovědi v `dokturek-docs`, GitHub Issues a oficiálních zdrojích SÚKL, ČSSZ, MZČR. |
| `kb-article` | Článek do znalostní báze pro ordinace se syntetickými daty. |

## Jak plugin pracuje

- Každý skill nejdřív načte [kontext Doktůrku](shared/dokturek-context.md): tým, zdroje pravdy, pravidla pro data a potvrzování, hlas značky a předávání jiným pluginům.
- Odpovídá česky. Fakta o Doktůrku cituje z `dokturek-docs` a u tvrzení značí jistotu: [Z] ověřeno s důkazem, [P] předpoklad, [N] neověřeno.
- Doktůrek zatím nemá dohodnuté SLA ani úrovně podpory: skill ordinaci neslíbí termín odpovědi ani vyřešení a nenapíše, že je něco zapsáno, eskalováno nebo opraveno, dokud to nepotvrdíte.
- Šablony odpovědí jsou česky, s vykáním a s dalším krokem bez termínu. Eskalace jde na konkrétního vlastníka z týmu, ne na obecný tým.

## Konektory

Viz [CONNECTORS.md](CONNECTORS.md).

## Původ

Plugin vychází z pluginu `customer-support` v [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) (Apache 2.0). Změny pro Doktůrek popisuje [CHANGELOG](https://github.com/Dokturek-ai/knowledge-work-plugins/blob/main/CHANGELOG.md).
