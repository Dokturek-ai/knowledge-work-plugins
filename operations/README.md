# Provoz (`operations`)

Pomáhá s provozem: incidenty, kontrola před nasazením, změnové požadavky, kapacita týmu, technický dluh a popis procesů. Obsahuje i skilly přesunuté z původního pluginu engineering.

Pro koho: Petr, Kuba (infrastruktura) a Martin Marhold (Keycloak, gov-gateway).

## Jak plugin správně použít

> [!IMPORTANT]
> Plugin nic nenasazuje ani nerestartuje. Při incidentu nejdřív popište, co víte, a pokus o eRecept s nejasným výsledkem neopakujte.

| Otázka | Odpověď |
| --- | --- |
| **Kdy ho použít?** | Řešíte incident, chystáte nasazení nebo změnu, plánujete kapacitu, zapisujete technický dluh nebo popisujete proces. |
| **Kdy ne?** | Potřebujete zasáhnout do Coolify, Medplumu nebo Keycloaku: to dělá jejich vlastník. Technický runbook napište pluginem `technical-documentation`. |
| **Co připravit?** | U incidentu čas, příznaky a dotčené služby. U nasazení název služby, verzi a co se mění. Bez tajemství a údajů pacientů. |
| **Co dostanete?** | Postup s vlastníky, checklist, změnový požadavek nebo návrh zápisu do registru. |
| **Co zkontrolovat?** | Že u každého kroku je skutečný vlastník. Body checklistu odškrtávejte až podle důkazu, ne podle návrhu. |

Zkopírujte a doplňte údaje v lomených závorkách:

```text
/operations:incident-response
Co se děje: <příznaky>
Od kdy: <datum a čas> Trvá: <ano / ne>
Prostředí: <testovací / produkční>
Dotčené služby: <seznam>
Mohly uniknout osobní údaje: <ano / ne / nevím>
Co už je ověřeno: <fakta>
```

U možného úniku osobních údajů to napište hned v prvním zadání. Skill pak připraví i podklady pro oznámení ordinaci.

## Instalace v Claude Code

```text
/plugin marketplace add Dokturek-ai/knowledge-work-plugins
/plugin install operations@dokturek-work
```

V Claude Desktop a Cowork otevřete **Customize → Plugins**, přidejte marketplace z repozitáře a zadejte `Dokturek-ai/knowledge-work-plugins`. [Návod Anthropicu](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · Instalaci v těchto aplikacích jsme neověřili.

### Než začnete

- **Fakta o Doktůrku** čte plugin z privátního repozitáře `Dokturek-ai/dokturek-docs`. V Claude Code potřebujete přihlášené `gh` nebo místní kopii repozitáře, v claude.ai konektor GitHub. Bez přístupu plugin fakta neověří; doplňte je do zadání.
- **Slack a Notion** připojíte v Claude Code příkazem `/mcp` a přihlášením. Bez připojení vložte potřebný text do zadání.

## Skilly

Skill se spustí sám podle zadání, nebo ho zavolejte jménem, například `/operations:incident-response`.

| Skill | K čemu slouží |
| --- | --- |
| `incident-response` | Postup při incidentu: vlastníci, komunikace, postmortem; nejasný pokus o eRecept se nikdy slepě neopakuje. |
| `deploy-checklist` | Kontrola před nasazením přes Coolify, včetně release gate Keycloaku a předprodukčního checklistu. |
| `change-request` | Změnový požadavek s dopadem a plánem návratu; schvaluje Petr, klinické chování i Anna. |
| `capacity-plan` | Kapacita týmu podle plánu první ordinace. |
| `tech-debt` | Návrh řádků do registru technického dluhu (`technicky-dluh.md` v `dokturek-docs`) nebo do předprodukčního checklistu platformy. |
| `process-doc` | Popis obchodního nebo provozního procesu (onboarding ordinace, podpora); runbooky předá `technical-documentation`. |

## Jak plugin pracuje

- Každý skill nejdřív načte [kontext Doktůrku](shared/dokturek-context.md): tým, zdroje pravdy, pravidla pro data a potvrzování, hlas značky a předávání jiným pluginům.
- Odpovídá česky. Fakta o Doktůrku cituje z `dokturek-docs` a u tvrzení značí jistotu: [Z] ověřeno s důkazem, [P] předpoklad, [N] neověřeno.
- Skill nic nenasazuje, nerestartuje ani nemění Coolify, Medplum, Keycloak nebo gov-gateway.

## Konektory

Viz [CONNECTORS.md](CONNECTORS.md).

## Původ

Plugin vychází z pluginu `operations` v [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) (Apache 2.0). Změny pro Doktůrek popisuje [CHANGELOG](https://github.com/Dokturek-ai/knowledge-work-plugins/blob/main/CHANGELOG.md).
