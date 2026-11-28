# PŘÍPRAVA NA VYUČOVACÍ HODINU – INFORMATIKA

| Předmět | Ročník | Téma | Hodina |
|---|---:|---|---:|
| Informatika | 7. ročník | Porovnání a ladění algoritmu | H3 |

| Dotace | Cíle | RVP kód | Metody | Pomůcky |
|---:|---|---|---|---|
| 45 minut | Žák porovná dva algoritmy pro nalezení maxima, upraví algoritmus pro jiné zadání a ověří správnost několika vstupy. | I-9-2-03 – vhodný algoritmus a zdůvodnění volby, úprava a návrh jiné varianty | demonstrační demo, párové ladění, samostatná práce | Scratch nebo Python, pracovní list |

## ÚVOD / Motivace (0–5 min)
Prodejna zaznamenala zisky `7, 2, 12, 12, -1`. Otázka: Jak najít maximum a jak ověřit výsledek?

## DEMO (5–15 min)
Dvě varianty:

```text
A: projdi celý seznam a neustále nahraď „největší“ větší hodnotou
B: použij vestavěnou funkci max(seznam)
```

Obě varianty dají výsledek `12`. Žáci porovnají přehlednost, ověřitelnost a možnost úpravy pro prázdný seznam.

## SAMOSTATNÁ PRÁCE (15–35 min)
1. Spusť variantu A na vstupu `[7, 2, 12, 12, -1]`, očekávej `12`.
2. Uprav algoritmus tak, aby počítal minimum; očekávej `-1`.
3. Přidej po každém vstupu kontrolu prázdného seznamu.
4. Porovnej výsledek varianty A a B na vstupu `[]`, `[-3,-8,-1]` a `[5,5,5]`.
5. Zdůvodni svou volbu v jedné větě.

## PREZENTACE A SHRNUTÍ (35–40 min)
Dvě dvojice ukážou jeden běžný a jeden hraniční vstup. Druhá dvojice hledá chybu ve výpisu.

## OVĚŘENÍ CÍLE (40–43 min)
Exit ticket:
- jeden zvolený vstup;
- očekávaný výsledek;
- důvod volby algoritmu;
- jedna nalezená chybu a oprava.

## DOMÁCÍ ÚKOL (DÚ)
Uprav maximum na hledání druhé největší hodnoty; vstup `[7,2,12,12,-1]`, očekávaný výsledek `12`.

## ULOŽENÍ A REFLEXE (43–45 min)
Uložit jako `D24_algoritmus_JMENO.py` nebo `D24_algoritmus_JMENO.sb3` do `Informatika/D24`.
SVP: kratší vzor, jeden vstup, číslovaný postup.
Nadaní: duplikáty, prázdný seznam a záporné hodnoty.

## DIFERENCIACE
- Pomalejší/SVP: připravený vzor kroku 1–3 a pouze vstup `[7,2,12]`.
- Nadaní: řešte stejný problém bez vestavěné funkce a porovnejte počet kroků pro seznam o 5, 100 a 1000 prvků.
