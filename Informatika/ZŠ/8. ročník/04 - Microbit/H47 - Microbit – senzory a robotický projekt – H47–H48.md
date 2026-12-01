> **Novější alternativa — ne další hodina.** Tento soubor zachovává novější návrh odděleně od původní přípravy. Použij jej místo ní pro hodiny uvedené v tomto souboru; nekombinuj obě varianty ani jejich hodinovou dotaci.
> Původní příprava: [H32 - Microbit – senzory a robotický projekt – H32–H33.md](<./H32 - Microbit – senzory a robotický projekt – H32–H33.md>).

# Přípravy – Micro:bit: senzor a návrh robotického postupu (8. ročník)

**Hodiny:** H47–H48 · **Dotace:** 2 × 45 minut · **Zařazení:** rozšíření  
**RVP vazba:** I-9-2-02, I-9-2-05, I-9-2-06  
**Pomůcky:** karty hodnot senzoru a mřížka 5×5; hardware či lokální editor pouze tehdy, je-li předem připraven

Micro:bit a robotická stavebnice nejsou podmínkou. Hodiny lze plně uskutečnit papírovým modelem; nepředpokládej přístup k účtu, internetu ani konkrétnímu simulátoru.

## Společný pozorovatelný cíl
Žák zpracuje modelovou hodnotu senzoru podmínkou, rozloží navigační úlohu na kroky a ověří dva testovací případy.

## H47 – Senzor a podmínka
**Motivace (5 min):** porovnej naměřené hodnoty světla `10` a `40` s hranicí `20`.  
**Model (7 min):** zakresli `hodnota senzoru → podmínka → výstup`; při hodnotě pod `20` zobraz „tma“, jinak „světlo“.  
**Aktivita (20 min):** dvojice sestaví blokový nebo papírový algoritmus a doplní stavovou tabulku pro `10`, `20` a `40`.  
**Ověření (8 min):** výstupy musí být `10 → tma`, `20 → světlo`, `40 → světlo`; žák vysvětlí, proč hranice patří do druhé větve.  
**Reflexe (5 min):** napiš, co by se změnilo, kdyby hranice byla `21`.

## H48 – Robotický projekt: návrh a testy
**Motivace (5 min):** na mřížce 5×5 se figurka přesune ze souřadnic `(1,1)` do `(4,3)`.  
**Model (7 min):** rozlož úlohu na pohyb 3 polí doprava a 2 nahoru; definuj stavy `pohybuje se` a `cíl dosažen`.  
**Aktivita (20 min):** navrhni posloupnost kroků a zapiš dva testy: `(1,1) → (4,3)` má skončit po 5 krocích; start `(4,3)` má skončit bez pohybu.  
**Ověření (8 min):** ručně projdi oba testy a zkontroluj konečné souřadnice i stav.  
**Reflexe (5 min):** uveď, který test ověřil hraniční situaci.

## SVP diferenciace
Použij mřížku s vyznačenou startovní pozicí, předvyplněný začátek algoritmu, pouze hodnoty `10` a `40`, méně kroků, více času nebo ústní vysvětlení.

## Rozšíření
Žák přidá překážku na souřadnici `(2,2)` a navrhne bezpečnou objížďku se třetím testem. Programování rádia, fyzický robot a práce se skutečnými senzory jsou dobrovolné.

## Reflexe
Na konci každé hodiny žák zaznamená očekávaný výstup a výsledek testu.

## DÚ
Dobrovolně vytvoř na papír další senzorové pravidlo s konkrétními hodnotami `5`, `10` a hranicí `8`; uveď očekávané výstupy.
