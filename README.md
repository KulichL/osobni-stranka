# Osobní stránka – Lukáš Kulich

Osobní webová stránka s úvodem, sekcí O mně, projekty, tabulkou dovedností
a kontaktem. Stránka má splňovat WCAG 2.2 na úrovni AA a pomocí CSS media
rules se přizpůsobovat šířce okna i nastavení systému uživatele.

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| `min-width: 40em / 60em / 80em` | Od mobilu po široký monitor se zvětšuje počet sloupců projektů (1 → 2 → 3) a navigace se z pod sebe přeskupí do řádku, aby stránka byla čitelná na každém displeji bez vodorovného posuvníku. |
| `prefers-color-scheme: dark` | Proměnné v `:root` se přepnou na tmavé barvy a `color-scheme` přizpůsobí i posuvníky a formulářové prvky, aby tmavý režim neoslňoval a text měl stále kontrast alespoň 4,5 : 1. |
| `prefers-contrast: more` | Text je černý na bílém (kontrast úrovně AAA), okraje jsou silnější, odkazy výrazně podtržené a zmizí přechod na pozadí, aby obsah dobře přečetli i lidé se slabším zrakem. |
| `prefers-reduced-motion: reduce` | Vypne se animace objevování karet, přechody při najetí na odkaz i plynulé rolování, protože pohyb může lidem s vestibulárními potížemi způsobit nevolnost. |
| `prefers-reduced-transparency: reduce` | Poloprůhledné pozadí karet a rozostření (`backdrop-filter`) se nahradí plnou barvou, aby text nebyl na proměnlivém pozadí hůř čitelný. |
| `forced-colors: active` | Karty, buňky tabulky a odkazy v navigaci dostanou okraje v systémových barvách (`CanvasText`, `LinkText`) a fokus obrys v barvě `Highlight`, protože `box-shadow` a vlastní barvy v tomto režimu mizí. |
| `prefers-color-scheme: dark and prefers-contrast: more` | Kombinace: bílý text na čistě černém pozadí, bílé okraje a žlutý fokus, aby i v tmavém režimu byl kontrast na úrovni AAA. |

