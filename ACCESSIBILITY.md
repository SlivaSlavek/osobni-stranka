# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | Splněno 100 | Splněno 100 |
| WAVE (Errors a Contrast Errors) | Splněno | Splněno |
| Validátor HTML W3C | Splněno | Splněno |
| Test při přiblízení 200%/500% | Splněno | Splněno |
| Test klávesnicí | Splněno | Splněno |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Gramatická chyba (vynechané písmeno) v úvodu. | Čtečka | `f74f848` | - |

(Jiné chyby (třeba s přístupností) jsem nenašel.)

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Stránka používá tmavé pozadí a světlé barvy textu. | Ano |
| prefers-contrast: more | Odkazy jsou podtržené a okraje karet jsou výraznější. | Ano |
| prefers-reduced-motion: reduce | Animace a přechody jsou vypnuté a rolování není plynulé. | Ano |
| prefers-reduced-transparency: reduce | Pozadí karet používá plné barvy a případné rozostření je vypnuté. | Ano |
| forced-colors: active | Okraje tlačítek a karet i zvýraznění fokusu jsou dobře viditelné. | Ano |
| dark + contrast: more | Při současném zapnutí tmavého režimu a vyššího kontrastu jsou barvy výraznější a odkazy podtržené. | Ano |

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
| 1.1.1 | Non-text Content | A | Splněno | Informační obrázky mají alternativní text, dekorativní obrázky mají prázdný alternativní text. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | 	Stránka neobsahuje audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | 	Stránka neobsahuje předtočené video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | 	Stránka neobsahuje předtočené video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé video. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.3.1 | Info and Relationships | A | Splňeno | 	HTML používá sémantické elementy, správnou hierarchii nadpisů a tabulka má označená záhlaví. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Obsah je v HTML řazen logicky a čtečka obrazovky jej čte ve správném pořadí. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Stránka neobsahuje pokyny závislé pouze na barvě, tvaru nebo umístění prvků. |
| 1.3.4 | Orientation | AA | Splněno | 	Stránka funguje v orientaci na výšku i na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje formulářová pole pro zadávání osobních údajů. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou rozlišitelné nejen barvou, ale také podtržením nebo vzhledem navigačních prvků. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka automaticky nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | 	Kontrast textu vůči pozadí splňuje požadavky WCAG AA ve světlém i tmavém režimu. |
| 1.4.4 | Resize Text | AA | Splněno | Při zvětšení textu na 200 % nedochází ke ztrátě obsahu ani funkcí. |
| 1.4.5 | Images of Text | AA | Splněno | Text je prezentován jako běžný HTML text; obrázek loga je použit jako logo projektu. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce 320 CSS px se obsah přizpůsobí a běžný obsah nevyžaduje vodorovné posouvání. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení navigačních odkazů a indikátor fokusu mají dostatečný kontrast vůči okolí. |
| 1.4.12 | Text Spacing | AA | Splněno | 	Stránka zůstává čitelná a obsah se nepřekrývá při zvětšení řádkování, mezer mezi písmeny a slovy. |
| 1.4.13 | Content on Hover or Focus | AA | TONevztahuje se | 	Při najetí myší nebo zaostření se nezobrazuje žádný dodatečný obsah. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Navigační odkazy a ostatní odkazy lze ovládat klávesnicí pomocí Tab a Enter. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Stránka neobsahuje prvky, které by uživatele uvěznily v ovládání klávesnicí. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá klávesové zkratky tvořené pouze znaky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka neobsahuje časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Stránka neobsahuje automaticky se pohybující, blikající nebo posouvající se obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Nevztahuje se | Stránka neobsahuje blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | 	Na začátku stránky je odkaz „Přejít na obsah“, který umožňuje přeskočit navigaci. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má v HTML definovaný výstižný titulek. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí procházení odpovídá pořadí prvků v HTML. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | 	Odkazy jsou srozumitelné ze svého textu a okolního obsahu, například z názvu příslušného projektu. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web obsahuje pouze jednu stránku, není tedy potřeba nabízet více způsobů vyhledávání jednotlivých stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy jako „O mně“, „Projekty“, „Dovednosti“ a „Kontakt“ výstižně popisují obsah jednotlivých částí. |
| 2.4.7 | Focus Visible | AA | Splněno | CSS obsahuje :focus-visible, které zobrazuje orámování právě aktivního prvku. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá pevně umístěné překryvné prvky. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje složitá ani vícedotyková gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Stránka používá běžné HTML odkazy a neobsahuje vlastní akce spouštěné nestandardním způsobem pomocí ukazatele. |
| 2.5.3 | Label in Name | A | Splněno | Viditelné texty odkazů odpovídají jejich přístupným názvům. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka neobsahuje funkce ovládané pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka neobsahuje funkce vyžadující tažení prvků. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační odkazy mají dostatečnou velikost a rozestupy. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | HTML obsahuje lang="cs", který určuje češtinu jako hlavní jazyk stránky. |
| 3.1.2 | Language of Parts | AA | Splněno | Obsah je v češtině. Anglické názvy projektů jsou vlastní názvy. |
| 3.2.1 | On Focus | A | Splněno | Pouhé zaměření prvku nezpůsobuje změnu stránky ani neočekávanou akci. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje vstupní formuláře ani ovládací prvky, jejichž změna by způsobovala změnu kontextu. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web obsahuje pouze jednu stránku, takže není možné porovnávat navigaci mezi více stránkami. |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web obsahuje pouze jednu stránku a neobsahuje opakující se komponenty napříč více stránkami. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka neobsahuje mechanismy nápovědy, které by se opakovaly na více stránkách. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje formuláře, ve kterých by mohly vznikat chyby při zadávání údajů. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje formulářová pole vyžadující popisky nebo pokyny k vyplnění. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formuláře ani chybová hlášení při zadávání údajů. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní, finanční ani jiné významné operace s uživatelskými údaji. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje procesy, při kterých by uživatel musel opakovaně zadávat stejné informace. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje přihlašování ani ověřování uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Stránka používá správné sémantické HTML elementy, například odkazy <a>, navigaci <nav>, tabulku <table> a nadpisy. Odkazy mají textové názvy a není zde vlastní interaktivní ovládání vyžadující další ARIA atributy. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka neobsahuje stavové zprávy, například oznámení o úspěšném odeslání formuláře nebo změně výsledku. |
