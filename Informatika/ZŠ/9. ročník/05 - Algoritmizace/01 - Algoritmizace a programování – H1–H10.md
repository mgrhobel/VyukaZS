# Přípravy – algoritmizace a programování (9. ročník)

**Hodiny:** H1–H10 · **Dotace:** 10 × 45 minut · **Zařazení:** povinné jádro  
**RVP vazba:** I-9-2-01 až I-9-2-03, I-9-2-05 a I-9-2-06  
**Pomůcky:** papírové karty, tabule a připravené blokové ukázky; bez účtů a instalací

## Společný cíl bloku
Žák vysvětlí postup algoritmu, rozdělí problém na části, vybere a upraví vhodný postup, použije podmínku, cyklus, proměnnou a vlastní blok a ověří řešení konkrétními testy.

Každá hodina trvá 45 minut: **5 min motivace, 7 min učitelský model, 20 min aktivita, 8 min procvičení a ověření, 5 min reflexe**. Výstupy lze vytvořit v předem připraveném blokovém prostředí nebo na papíře.

| Hodina a pozorovatelný cíl | Motivace – 5 min | Model a aktivita – 7 + 20 min | Procvičení a ověření – 8 min | Reflexe – 5 min |
|---|---|---|---|---|
| **H1 – Čtení algoritmu a odpovědnost.** Žák vysvětlí účel postupu a pojmenuje důsledek chybného kroku. | Seřaď 7 karet s kroky přípravy výstavy fiktivních obrázků. | Učitel ukáže, jak vstup, pořadí a výstup ovlivňují výsledek; dvojice označí problém v jednom záměrně chybném kroku. | Žák vysvětlí 6 ze 7 kroků a navrhne bezpečnou opravu chybného pořadí. | Napiš, komu může vadit nesprávný výstup a proč. |
| **H2 – Dekompozice.** Žák rozdělí úlohu na 5 řešitelých částí s určeným vstupem a výstupem. | Zadání: připravit rezervaci 4 míst na fiktivní školní představení bez jmen návštěvníků. | Učitel rozloží ukázkový problém na vstup, pravidla, zpracování a výstup; skupiny rozepíší kontrolu míst, výběr, součet a potvrzení. | Každá z 5 částí má jasný vstup a pozorovatelný výstup; spolužák zkontroluje, zda lze části provést samostatně. | Zakroužkuj část, kterou by bylo možné znovu použít. |
| **H3 – Výběr algoritmu.** Žák zvolí postup a doloží jej počtem kontrol. | Najdi číslo 42 v seřazeném seznamu 12 hodnot dvěma způsoby. | Učitel modeluje postupné a půlení seznamu; žáci porovnají počet porovnání a podmínku, že data musí být seřazena. | Pro 12 seřazených hodnot půlení potřebuje nejvýše 4 porovnání, postupné hledání až 12; žák odhadne, proč se rozdíl zvětší při 1 000 položkách. | Uveď jednu situaci, kdy by půlení nebylo vhodné. |
| **H4 – Podmínky.** Žák správně vyhodnotí hranici 15. | Rozhodni, zda hodnoty 10, 15 a 20 splňují pravidlo „alespoň 15“. | Učitel ukáže větev `>= 15`; žáci ji převedou do bloků nebo vývojového schématu. | Zapiš výstup pro všechny 3 hodnoty: 10 nesplněno, 15 splněno, 20 splněno. | Vysvětli, proč je důležité otestovat přesně hraniční hodnotu 15. |
| **H5 – Cyklus.** Žák použije cyklus pro zpracování 6 hodnot a ověří součet. | Sečti 6 čísel `1, 2, 3, 4, 5, 6` bez vynechání. | Učitel ukáže opakování příkazu pro každou hodnotu; žáci zaznamenají počet průchodů a mezisoučty. | Výstup musí být součet 21 po 6 průchodech; žák označí, kde by vznikla chyba při 5 průchodech. | Napiš, co cyklus zjednodušil oproti šesti kopírovaným příkazům. |
| **H6 – Proměnná a reset.** Žák nastaví čítač, zvýší jej pro 4 události a připraví opakovaný běh. | Sleduj počítadlo při 4 stiscích modelového tlačítka. | Učitel modeluje stav `0 → 1 → 2 → 3 → 4` a reset při startu; žáci vytvoří blokový nebo papírový postup. | Spusť postup dvakrát: oba běhy musí skončit hodnotou 4, nikoli 8. | Popiš, proč se hodnota musí při novém běhu nastavit na 0. |
| **H7 – Vlastní blok a parametr.** Žák vytvoří opakovaně použitelný blok se vstupem 3 a 5. | Porovnej dva téměř stejné postupy, které se liší počtem opakování. | Učitel ukáže vlastní blok `opakuj N krát`; dvojice jej použije s parametry 3 a 5 bez kopírování těla. | Výstupem jsou přesně 3 a 5 opakování; žák ukáže, kde se parametr předává. | Uveď jednu výhodu vlastního bloku při opravě programu. |
| **H8 – Ladění.** Žák najde chybnou inicializaci a ověří opravu. | Program sčítá `2, 3, 4`, ale začíná hodnotou 1. | Učitel projde mezistavy; žáci označí chybný řádek a upraví počáteční hodnotu na 0. | Chybný výsledek je 10, správný 9; po opravě znovu proveď výpočet a zaznamenej test. | Napiš, jak chyba změnila výsledek a jak jsi to zjistil/a. |
| **H9 – Testovací případy a odpovědnost programu.** Žák sestaví normální, hraniční a neplatný test. | Aplikace přijímá celé skóre od 0 do 20 bodů. | Učitel modeluje testovací tabulku; žáci vyberou vstupy 12, 0 a 21 a zapíší očekávanou reakci. | Očekávané výstupy: 12 přijato, 0 přijato, 21 odmítnuto s vysvětlením; chybný vstup se nesmí tiše přijmout. | Vyber test, který nejlépe odhalí chybu, a zdůvodni volbu. |
| **H10 – T1.** Žák vysvětlí, otestuje a opraví krátké blokové algoritmy. | Učitel připomene samostatnou práci a čas 45 minut. | Žáci samostatně vypracují T1 v souboru `9. ročník - Projekty a testy.md`; učitel neukazuje řešení. | Zkontroluj úplnost odpovědí; hodnocení podle klíče ve stejném souboru. | Jednou větou pojmenuj postup, který nyní umíš vysvětlit nebo opravit lépe. |

## SVP diferenciace
Použij předvyplněný začátek bloků, číslované kartičky a vzorový test; zkrať počet vstupů (např. 3 místo 6), rozděl zadání na menší kroky, poskytni více času nebo umožni ústní či papírový výstup.

## Rozšíření
Žák porovná dva algoritmy pro 1 000 položek, doplní čtvrtý hraniční test nebo vytvoří parametrizovaný blok pro další vstup. Implementace v Pythonu není součástí povinného jádra.

## DÚ
Dobrovolně zapiš na papír 5 kroků bezpečného algoritmu pro roztřídění 10 fiktivních knih podle žánru; nepoužívej jména žáků ani skutečná data.
