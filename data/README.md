# Data (`data`)

Pomáhá s analýzou dat: SQL, průzkum datové sady, statistika, grafy a dashboardy. Typické použití je vyhodnocení pilotu (čas na návštěvu před a po) a práce se schématem a agregacemi z kopie databáze AIS.

Pro koho: kdokoli z týmu, kdo vyhodnocuje pilot nebo datové podklady.

## Jak plugin správně použít

> [!IMPORTANT]
> Nevkládejte řádky s údaji pacientů. Pracujte se syntetickými daty, agregacemi nebo skutečně anonymizovaným exportem. Skupiny menší než 5 se nezobrazují.

| Otázka | Odpověď |
| --- | --- |
| **Kdy ho použít?** | Vyhodnocujete pilot, potřebujete SQL dotaz, graf či dashboard, nebo chcete zkontrolovat analýzu před sdílením. |
| **Kdy ne?** | Potřebujete číst živá data z Medplumu: použijte `medplum-mcp` z marketplace `dokturek-dev-toolkit`. |
| **Co připravit?** | Otázku, na kterou hledáte odpověď, soubor nebo popis tabulek, období a význam sloupců. U SQL uveďte databázi (PostgreSQL, nebo Firebird 3). |
| **Co dostanete?** | Odpověď s postupem výpočtu, SQL dotaz, graf nebo HTML dashboard. |
| **Co zkontrolovat?** | Počet záznamů, chybějící hodnoty a období. U malého pilotu čtěte výsledek s uvedenou nejistotou. |

Zkopírujte a doplňte údaje v lomených závorkách:

```text
/data:analyze
Otázka: <na co potřebujete odpověď>
Data: <přiložte anonymizovaný soubor>
Význam sloupců: <popis>
Období: <od, do>
Uveď postup, omezení a nejistotu.
```

Než výsledek pošlete dál, spusťte `/data:validate-data`.

## Instalace v Claude Code

```text
/plugin marketplace add Dokturek-ai/knowledge-work-plugins
/plugin install data@dokturek-work
```

V Claude Desktop a Cowork otevřete **Customize → Plugins**, přidejte marketplace z repozitáře a zadejte `Dokturek-ai/knowledge-work-plugins`. [Návod Anthropicu](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · Instalaci v těchto aplikacích jsme neověřili.

### Než začnete

- **Fakta o Doktůrku** čte plugin z privátního repozitáře `Dokturek-ai/dokturek-docs`. V Claude Code potřebujete přihlášené `gh` nebo místní kopii repozitáře, v claude.ai konektor GitHub. Bez přístupu plugin fakta neověří; doplňte je do zadání.
- Žádný konektor plugin nepřibaluje. Podklady vložte do zadání nebo přiložte jako soubor.

## Skilly

Skill se spustí sám podle zadání, nebo ho zavolejte jménem, například `/data:analyze`.

| Skill | K čemu slouží |
| --- | --- |
| `analyze` | Odpověď na datovou otázku od rychlého dotazu po celou analýzu. |
| `explore-data` | Profil datové sady; u kopie AIS jen schéma a agregace. |
| `write-query` | SQL pro PostgreSQL (Medplum) nebo Firebird 3 (kopie AIS), bez řádků s daty pacientů. |
| `statistical-analysis` | Statistika pro malé vzorky z pilotu s nejistotou místo tvrzení o významnosti. |
| `create-viz` | Graf v barvách Doktůrku. |
| `build-dashboard` | Interaktivní HTML dashboard se syntetickými nebo agregovanými daty. |
| `validate-data` | Kontrola analýzy před sdílením, včetně ochrany malých skupin. |

## Jak plugin pracuje

- Každý skill nejdřív načte [kontext Doktůrku](shared/dokturek-context.md): tým, zdroje pravdy, pravidla pro data a potvrzování, hlas značky a předávání jiným pluginům.
- Odpovídá česky. Fakta o Doktůrku cituje z `dokturek-docs` a u tvrzení značí jistotu: [Z] ověřeno s důkazem, [P] předpoklad, [N] neověřeno.
- Žádná data na úrovni pacienta. Jen syntetická data, agregace nebo skutečně anonymizované exporty.

## Konektory

Viz [CONNECTORS.md](CONNECTORS.md).

## Původ

Plugin vychází z pluginu `data` v [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) (Apache 2.0). Změny pro Doktůrek popisuje [CHANGELOG](https://github.com/Dokturek-ai/knowledge-work-plugins/blob/main/CHANGELOG.md).
