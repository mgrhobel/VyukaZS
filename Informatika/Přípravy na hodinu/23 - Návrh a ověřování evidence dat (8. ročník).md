# PŘÍPRAVA NA VYUČOVACÍ HODINU – INFORMATIKA

| Předmět | Ročník | Téma | Hodina |
|---|---:|---|---:|
| Informatika | 8. ročník | Návrh a ověřování evidence dat | H14 |

| Dotace | Cíle | RVP kód | Metody | Pomůcky |
|---:|---|---|---|---|
| 45 minut | Žák navrhne tabulku pro zadání, nastaví typy a pravidla záznamů, ověří 12 fiktivních záznamů a navrhne opravu chyby. | I-9-3-03 – vymezení problému a sestavení evidence dat; I-9-3-04 – vyzkoušení evidence a návrh úpravy | motivace, práce s modelovým případem, párová práce, prezentace | papír nebo Excel/LibreOffice Calc, pracovní list |

## ÚVOD / Motivace (0–5 min)
Ředitel knihovny chce evidovat výpůjčky 12 fiktivních názvů. Úvodní otázka: Jaké sloupce musí evidence mít a jak poznáme chybný záznam?

## DEMO (5–12 min)
Modelová tabulka:

| ID | Kategorie | Rok vydání | Stav |
|---|---|---:|---|
| 101 | Próza | 1985 | vypůjčeno |
| 102 | Pohádka | 2018 | dostupné |

Žáci najdou dvě chyby: rok `-24` a stav `běhá`. Učitel ukáže omezení roku 1800–2026 a seznam `dostupné/vypůjčeno`.

## SAMOSTATNÁ / PÁROVÁ PRÁCE (12–35 min)
Návrh evidence pro školní turnaj, kde je 12 fiktivních týmů:
- sloupec `ID_týmu`: celé číslo 1–12;
- sloupec `kategorie`: Mladší, Starší;
- sloupec `body`: celé číslo 0–100;
- sloupec `schválení`: ano/ne.

Úkoly:
1. Uprav tabulku pro všechny 12 týmů bez jmen žáků.
2. Přidej pravidlo, že body nesmí být záporné ani větší než 100.
3. Najdi a oprav dvě chyby: `ID_týmu=13`, `body=-4`.
4. Nastav filtrování kategorií a vypiš počet týmů v kategorii Mladší.

Očekávaný výstup: 12 platných záznamů, dvě opravené hodnoty a kratší tabulka po filtrování.

## PREZENTACE A SHRNUTÍ (35–40 min)
Jedna dvojice ukáže jeden pravidelný a jeden chybný záznam; vysvětlí, jak evidence zabránila jejich uložení.

## OVĚŘENÍ CÍLE (40–43 min)
Rychlý exit ticket:
- zapište jeden typ dat;
- napište jedno pravidlo;
- uveďte jednu chybu a její opravu.

## DOMÁCÍ ÚKOL (DÚ)
Vytvoř na 6 fiktivních sportovních událostech tabulku se třemi sloupci a dvěma pravidly. Výsledek uložit jako `D23_evidence_JMENO.xlsx` nebo na papír.

## ULOŽENÍ A REFLEXE (43–45 min)
Soubor ukládat do `Informatika/D23`. Bez osobních údajů; záloha podle školního postupu.
Jedna věta: „Největší problémy při návrhu evidence byly…“ a jedna věta k opravenému záznamu.

## DIFERENCIACE
- Pomalejší/SVP: předpřipravená tabulka, pouze 6 záznamů, 2 pravidla již vyznačená.
- Nadaní: přidejte relaci mezi týmem a disciplínou a navrhněte pravidlo, které ověřuje platný pár.

## REFLEXE PO HODINĚ
Co se podařilo: ______________________  
Co upravit příště: ____________________
