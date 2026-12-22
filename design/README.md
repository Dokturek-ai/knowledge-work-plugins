# Design (`design`)

Doplňuje plugin `ehr-design` o dvě věci, které tam nejsou: české texty rozhraní a kontrolu přístupnosti podle pravidel `DESIGN.md`.

Pro koho: Jan Uchytil (UI/UX) a frontend.

## Jak plugin správně použít

> [!IMPORTANT]
> Přiložte snímek obrazovky, HTML nebo přesný text. Bez nich posoudí plugin jen popis. Ve snímcích smí být jen syntetičtí pacienti.

| Otázka | Odpověď |
| --- | --- |
| **Kdy ho použít?** | Potřebujete český text tlačítka, chyby nebo prázdného stavu, nebo chcete ověřit přístupnost obrazovky. |
| **Kdy ne?** | Navrhujete klinickou obrazovku nebo upozornění pro lékaře: použijte `ehr-design`. Marketingový text patří do `marketing`. |
| **Co připravit?** | Kde se text zobrazí, co uživatel právě udělal a co má udělat dál. Pro kontrolu přístupnosti snímek, HTML nebo popis obrazovky. |
| **Co dostanete?** | Doporučený text s alternativami, nebo seznam nálezů podle WCAG 2.1 AA s návrhem opravy. |
| **Co zkontrolovat?** | Kontrast a ovládání klávesnicí ve skutečné aplikaci. Ze snímku je nelze ověřit spolehlivě. |

Zkopírujte a doplňte údaje v lomených závorkách:

```text
/design:ux-copy
Místo: <obrazovka a prvek>
Situace: <co se stalo>
Další krok uživatele: <co má udělat>
Současný text: <text, nebo žádný>
```

## Instalace v Claude Code

```text
/plugin marketplace add Dokturek-ai/knowledge-work-plugins
/plugin install design@dokturek-work
```

V Claude Desktop a Cowork otevřete **Customize → Plugins**, přidejte marketplace z repozitáře a zadejte `Dokturek-ai/knowledge-work-plugins`. [Návod Anthropicu](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · Instalaci v těchto aplikacích jsme neověřili.

### Než začnete

- **Fakta o Doktůrku** čte plugin z privátního repozitáře `Dokturek-ai/dokturek-docs`. V Claude Code potřebujete přihlášené `gh` nebo místní kopii repozitáře, v claude.ai konektor GitHub. Bez přístupu plugin fakta neověří; doplňte je do zadání.
- Žádný konektor plugin nepřibaluje. Podklady vložte do zadání nebo přiložte jako soubor.

## Skilly

Skill se spustí sám podle zadání, nebo ho zavolejte jménem, například `/design:ux-copy`.

| Skill | K čemu slouží |
| --- | --- |
| `ux-copy` | Texty rozhraní v češtině: tlačítka, chyby, prázdné stavy, potvrzení. |
| `accessibility-review` | Audit přístupnosti WCAG 2.1 AA podle pravidel kontrastu a fokusu z `DESIGN.md`. |

## Jak plugin pracuje

- Každý skill nejdřív načte [kontext Doktůrku](shared/dokturek-context.md): tým, zdroje pravdy, pravidla pro data a potvrzování, hlas značky a předávání jiným pluginům.
- Odpovídá česky. Fakta o Doktůrku cituje z `dokturek-docs` a u tvrzení značí jistotu: [Z] ověřeno s důkazem, [P] předpoklad, [N] neověřeno.
- Klinické obrazovky a human factors posuzuje plugin `ehr-design` (`ehr-ux-reference`).

## Konektory

Viz [CONNECTORS.md](CONNECTORS.md).

## Původ

Plugin vychází z pluginu `design` v [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) (Apache 2.0). Změny pro Doktůrek popisuje [CHANGELOG](https://github.com/Dokturek-ai/knowledge-work-plugins/blob/main/CHANGELOG.md).
