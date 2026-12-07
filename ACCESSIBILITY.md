# Zpráva o přístupnosti

Zpráva shrnuje testování stránky nástroji i ručně, nalezené problémy s hashem
opravného commitu, test media rules a stav všech kritérií WCAG 2.2 úrovně A a AA.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 (nesmyslné alt texty ani řádek mimo `tbody` nepoznal) | 100 |
| WAVE (Errors a Contrast Errors) | Počty nezaznamenány, v Alerts upozornění na stejné nevýstižné alt texty u obrázků | 0 Errors, 0 Contrast Errors, 0 Alerts (nasazená stránka, 7. 12. 2026) |
| Test klávesnicí | Fokus nebyl vidět, nebylo poznat, kde jsem | Obrys fokusu vidět u všech odkazů, skip link funguje, nikde neuvíznu |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Obrázky měly nevýstižný alt („Prvni projekt“ u všech tří projektů) | WAVE (Alerts), ruční kontrola | `d6ac982` | 1.1.1 |
| Neplatné HTML: koncové značky `</img>` a řádek tabulky mimo `<tbody>` | Validátor W3C | `e63ca1b` | 1.3.1 |
| Chyběl viditelný styl fokusu, při ovládání klávesnicí nebylo vidět, kde jsem | Test klávesnicí | `1041a64` | 2.4.7 |
| Odkaz na styly `css/style.css` mířil na neexistující soubor, stránka byla bez stylů | Ruční kontrola v prohlížeči | `0d43a81` | 1.3.1 |
| Barva odkazů po vyřešení konfliktu (`#1a73e8`) měla kontrast jen 4,0 : 1 | Kontrola kontrastu (WebAIM Contrast Checker) | `215c798` | 1.4.3 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí, světlý text, světle modré odkazy, tmavé posuvníky; text čitelný. | Ano |
| prefers-contrast: more | Černý text na bílém, silné černé okraje karet, podtržené odkazy, bez přechodu na pozadí. | Ano |
| prefers-reduced-motion: reduce | Karty se zobrazí hned bez animace, odkazy mění barvu bez přechodu, rolování skokem. | Ano |
| prefers-reduced-transparency: reduce | Karty mají plné pozadí bez rozostření. | Ano |
| prefers-color-scheme: dark + prefers-contrast: more | Bílý text na černém, bílé okraje, žlutý fokus. | Ano |
| forced-colors: active | Okraje karet, tabulky a odkazů v navigaci viditelné v systémových barvách, fokus v barvě Highlight. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky mají výstižný alt (portrét, tři projekty), dekorativní obrázky na stránce nejsou. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádné audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není video. |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické prvky header, nav, main, section, article, footer, address; nadpisy h1–h3 bez vynechání; tabulka má caption a th se scope. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v HTML odpovídá vizuálnímu pořadí, CSS grid pořadí nemění. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádný pokyn se neopírá jen o tvar, polohu nebo zvuk. |
| 1.3.4 | Orientation | AA | Splněno | Orientace není nijak omezena, stránka funguje na výšku i na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje formulář ani vstupní pole. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou kromě barvy i podtržené. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Text 15,5 : 1, odkazy 5,9 : 1 ve světlém a 8,5 : 1 v tmavém schématu (vše nad 4,5 : 1). |
| 1.4.4 | Resize Text | AA | Splněno | Písmo v rem, při zvětšení na 200 % se nic neztratí. |
| 1.4.5 | Images of Text | AA | Splněno | Text je skutečný text; plakát a snímek hry jsou ukázky projektů, ne obrázky textu. |
| 1.4.10 | Reflow | AA | Splněno | Mobile first rozvržení, obrázky max-width: 100 %; při 400 % (320 CSS px) není vodorovný posuvník. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje karet 4,3 : 1, obrys fokusu 5,8 : 1 vůči pozadí (minimum 3 : 1). |
| 1.4.12 | Text Spacing | AA | Splněno | Žádné pevné výšky textových bloků; po úpravě line-height, letter-spacing a word-spacing v DevTools se nic nepřekrývá. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce není obsah zobrazovaný při najetí nebo zaostření (jen změna barvy odkazu). |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy jsou dostupné klávesnicí (Tab, Enter). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Nikde se fokus nezasekne, Tab i Shift+Tab projdou celou stránku. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nemá žádný časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Jediná animace (objevení karet) trvá 0,6 s, nic se nehýbe déle než 5 s ani neopakuje. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Nic na stránce nebliká. |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip link „Přejít na obsah“ na začátku stránky; oblasti header, nav, main. |
| 2.4.2 | Page Titled | A | Splněno | Titulek „Lukáš Kulich – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu: skip link, navigace, odkaz v kontaktu – odpovídá pořadí čtení. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů jsou srozumitelné (názvy sekcí, e-mailová adresa). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jednostránkový web; navigace s odkazy na všechny sekce je přesto k dispozici. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy popisují obsah sekcí (O mně, Projekty, Dovednosti, Kontakt). |
| 2.4.7 | Focus Visible | AA | Splněno | Výrazný obrys :focus-visible (3 px) u všech odkazů, nikde outline: none bez náhrady. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Na stránce není lepivá ani pevně ukotvená hlavička, zaostřený prvek nic nezakryje; navíc scroll-padding-top. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nepoužívá gesta více prsty ani gesta po dráze. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují až při uvolnění tlačítka (výchozí chování prohlížeče). |
| 2.5.3 | Label in Name | A | Splněno | Přístupný název odkazů je shodný s viditelným textem. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Nic se neovládá pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka nepoužívá přetahování. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají min-height 2,75rem (44 px); odkaz v textu odstavce je výjimka „inline“. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | <html lang="cs">. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Stránka neobsahuje souvislý text v jiném jazyce (jen vlastní jména). |
| 3.2.1 | On Focus | A | Splněno | Zaostření prvku nezpůsobí žádnou změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka nemá formulářové prvky. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Jediná stránka, navigace je na jednom místě a stejná. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné funkce jsou pojmenované stejně. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka nenabízí nápovědu ani kontaktní mechanismus na více stránkách (je jen jedna). |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka nemá formulář, nevznikají chyby zadání. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka nemá vstupní pole. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka nemá formulář. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní ani finanční transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka nemá vícekrokový proces se zadáváním údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlašování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Používají se jen nativní prvky (a, nav, table) se správnou rolí a názvem; navigace má aria-label. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se nic samo nemění, nejsou stavové zprávy. |
