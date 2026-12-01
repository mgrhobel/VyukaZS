# Sjednocení struktury Informatiky 7.–9. ročníku

## Cíl

Převést přípravy Informatiky 7., 8. a 9. ročníku do stejné navigační a souborové struktury jako 6. ročník: každá hodina povinného jádra má vlastní soubor `HNN - název.md`, tematické složky odpovídají prvním hodinám a sekvence H1–H35 slouží jako hlavní roztřídění. Testy a projekty mají být přímou součástí příslušných témat a závěrečné čtvrtletní testy mají mít H a klíč ve stejném souboru.

## Rozsah

- zahrnout pouze existující složky `Informatika/ZŠ/7. ročník`, `Informatika/ZŠ/8. ročník` a `Informatika/ZŠ/9. ročník`;
- 5. ročník nezahrnovat, protože ve pracovním stromu není odpovídající složka ani zdrojové přípravy;
- upravit H1–H35 povinného jádra;
- u H36–H70 zachovat rozšíření a explicitně označit mimo povinné jádro;
- zachovat historické přípravy, jejich obsah, varianty `v1`/`v2` a neupravovat odborné údaje odhadem.

## Principy

- soubor obecně začíná `NN - `; hodinová příprava používá `HNN - `;
- jednoznačná hodina má vlastní soubor;
- vícesouborová původní příprava se rozdělí na samostatné hodiny, obsah se přesune a neduplikuje;
- historické přípravy a varianty se zachovají, pokud nejsou přejmenovatelné bez ztráty obsahu;
- nové `v1`/`v2` varianty vzniknou pouze při stejné hodině a stejném názvu; `v2` je novější;
- test má zadání i klíč ve stejném souboru;
- tematické testy jsou krátké ověření na konci tématu;
- čtvrtletní testy jsou označeny `T1`–`T4` a rozložené během roku podle existující sekvence ročníku;
- projekty a testy z původního souhrnného dokumentu se přesunou k příslušné tematické složce;
- RVP vazby se ověřují proti `RVP/ZŠ/RVP_ZV_2023_cista_verze.md`, přičemž pouze potvrzený výstup se označuje jako povinný;
- rozšiřující téma bez školního potvrzení se označuje jako rozšíření;
- všechny nové části mají SVP diferenciaci, konkrétní časy, výstup, rozšíření a reflexi.

## Existující stav

- 7. ročník má `00 - Sekvence hodin.md` a blokové soubory, které často pokrývají více hodin.
- 8. ročník má vlastní sekvenci, projektový rozcestník a historické soubory rozčleněné po tématech i rozsazích.
- 9. ročník má vlastní sekvenci, projektový rozcestník a dílčí soubory pro přesahy a povinná témata.
- ve 7.–9. ročníku není jednotná série samostatných souborů H1–H35.
- T1/T2/T3 jsou v sekvencích označené různě a rozcestníky testů/projektů se liší od 6. ročníku.

## Zvolený přístup

Použít konzervativní rozdělení podle původního obsahu:

1. nejprve vytvořit nebo opravit navigaci H1–H35 a H36–H70;
2. každou vícesouborovou přípravu rozdělit podle skutečných hodin, které jsou v názvu nebo obsahu;
3. novému souboru přiřadit nejspolehlivější první H z původního rozsahu a potvrdit obsah z návazností;
4. historickou přípravu ponechat jako `v1`, novou část jako `v2`, pokud se překrývá stejná hodina;
5. testy a projekty připojit k tématu podle původní sekvence;
6. automatické softwarové testy nebo kompilaci nespouštět; provádět ruční kontrolu materiálů a `git diff --check`.

Alternativou by bylo celé přepsat přípravy 7.–9. ročníku od nuly podle sekvencí. Ta by byla rychlejší na jednotnost, ale riskovala by ztrátu ověřeného historického obsahu. Proto se nepoužije.

## Výstup

Po dokončení bude 7., 8. a 9. ročník mít:

- sjednocené tematické složky a přípravy;
- vlastní soubor pro každou hodinou vyjmenovanou příslušnou sekvencí;
- aktualizované `00 - Sekvence hodin.md`;
- aktualizovaný `00 - Tematický plán.md`;
- aktualizovaný rozcestník `00 - Testy a projekty/*.md`;
- zachovaný historický obsah a varianty;
- seznam neobsazených hodin, pokud zdrojová příprava pro konkrétní H existuje jen ve zkrácené podobě;
- ruční průchod po změně bez osobních údajů, s konkrétními čísly, výsledky a RVP vazbou.

## Kontrolní kritéria

- H1–H35 jsou přítomné a jedinečné v každém ročníku;
- žádný soubor povinného jádra se nepotají ve vícesouborovém rozcestníku;
- čtvrtletní testy mají H a T1–T4 přiřazené bez konfliktu;
- tematické testy jsou 10–15 minut pokud jsou vložené do přípravy;
- DÚ, citace SÚ, SVP, rozšíření a reflexe jsou ve všech nových přípravách;
- relativní odkazy v sekvencích vedou na existující soubory;
- `git diff --check` je bez chyby;
- žádná služba ani školní dostupnost nejsou tvrzeny bez zdroje.
