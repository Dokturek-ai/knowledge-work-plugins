# Obchod (`sales`)

Pomáhá s prodejem Doktůrku ordinacím praktických lékařů: od průzkumu ordinace přes přípravu a shrnutí hovoru až po námitky a přehled obchodů v Pipedrive.

Pro koho: Filip (obchod a marketing) a Honza (zákaznické vztahy a smlouvy).

## Jak plugin správně použít

> [!IMPORTANT]
> Plugin připravuje návrhy. Nic neodešle, nezarezervuje ani nezmění v Pipedrive bez vašeho výslovného potvrzení. Před odesláním zkontrolujte příjemce a fakta.

| Otázka | Odpověď |
| --- | --- |
| **Kdy ho použít?** | Připravujete se na ordinaci nebo hovor, zpracováváte poznámky z hovoru, odpovídáte na námitku nebo procházíte rozpracované obchody. |
| **Kdy ne?** | Píšete kampaň pro celý seznam lékařů: použijte `marketing`. Řešíte požadavek ordinace, která už Doktůrek používá: použijte `customer-support`. |
| **Co připravit?** | Název ordinace nebo IČO, poznámky či přepis hovoru, u přehledu obchodů export z Pipedrive. Plugin se k Pipedrive sám nepřipojí. |
| **Co dostanete?** | Podklad k ordinaci, návrh e-mailu, shrnutí hovoru nebo seznam změn, které v Pipedrive uděláte sami. |
| **Co zkontrolovat?** | Údaje označené [P] a [N], cenu proti ceníku a zda má každý obchod další úkol. |

Zkopírujte a doplňte údaje v lomených závorkách:

```text
/sales:call-summary
<vložte poznámky nebo přepis hovoru>
Ordinace: <název>
Připrav návrh follow-up e-mailu, interní shrnutí a změny pro Pipedrive.
```

Postup u jedné ordinace: `account-research` před oslovením, `call-prep` před hovorem, `call-summary` po hovoru. Každý další krok použije výstup předchozího, když ho necháte ve stejné konverzaci.

## Instalace v Claude Code

```text
/plugin marketplace add Dokturek-ai/knowledge-work-plugins
/plugin install sales@dokturek-work
```

V Claude Desktop a Cowork otevřete **Customize → Plugins**, přidejte marketplace z repozitáře a zadejte `Dokturek-ai/knowledge-work-plugins`. [Návod Anthropicu](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · Instalaci v těchto aplikacích jsme neověřili.

### Než začnete

- **Fakta o Doktůrku** čte plugin z privátního repozitáře `Dokturek-ai/dokturek-docs`. V Claude Code potřebujete přihlášené `gh` nebo místní kopii repozitáře, v claude.ai konektor GitHub. Bez přístupu plugin fakta neověří; doplňte je do zadání.
- **Slack a Notion** připojíte v Claude Code příkazem `/mcp` a přihlášením. Bez připojení vložte potřebný text do zadání.

## Skilly

Skill se spustí sám podle zadání, nebo ho zavolejte jménem, například `/sales:account-research`.

| Skill | K čemu slouží |
| --- | --- |
| `account-research` | Průzkum ordinace nebo sítě ordinací z veřejných zdrojů (NRPZS, web ordinace). |
| `call-prep` | Podklad před hovorem nebo ukázkou: kdo přijde, historie, otevřené otázky. |
| `call-summary` | Z poznámek nebo přepisu hovoru připraví návrh follow-up e-mailu, interní shrnutí a změny pro Pipedrive. |
| `draft-outreach` | Návrh oslovení a navazujících e-mailů pro jednu ordinaci nebo lékaře, jen jako koncept. Pro seznam ordinací použijte `marketing:email-sequence`. |
| `handle-objection` | Odpověď na námitku: přechod z dosavadního AIS, státní integrace, ochrana dat, cena. |
| `competitive-intelligence` | Srovnání s PC Doktorem, SmartMedixem, Medistarem a dalšími AIS z doložených zdrojů. |
| `create-an-asset` | One-pager, prezentace nebo leave-behind pro ordinaci podle brandu Doktůrku. |
| `stakeholder-map` | Kdo v ordinaci rozhoduje a kdo ovlivňuje: majitel, další lékaři, sestry. |
| `pipeline-review` | Kontrola obchodů z exportu Pipedrive: stáří, riziko, chybějící další úkol. |
| `win-loss-review` | Co rozhodlo u získaných a ztracených ordinací. |
| `schedule-meeting` | Návrh termínu a pozvánky; rezervace jen po potvrzení. |

## Jak plugin pracuje

- Každý skill nejdřív načte [kontext Doktůrku](shared/dokturek-context.md): tým, zdroje pravdy, pravidla pro data a potvrzování, hlas značky a předávání jiným pluginům.
- Odpovídá česky. Fakta o Doktůrku cituje z `dokturek-docs` a u tvrzení značí jistotu: [Z] ověřeno s důkazem, [P] předpoklad, [N] neověřeno.
- Vše připraví jako koncept; odeslání, rezervace i změny v Pipedrive proběhnou jen po vašem výslovném potvrzení. Ceny uvádí jen z [ceníku](https://dokturek.ai/cenik) s odkazem a nenabízí slevy.

## Konektory

Viz [CONNECTORS.md](CONNECTORS.md).

## Původ

Plugin vychází z pluginu `sales` v [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) (Apache 2.0). Změny pro Doktůrek popisuje [CHANGELOG](https://github.com/Dokturek-ai/knowledge-work-plugins/blob/main/CHANGELOG.md).
