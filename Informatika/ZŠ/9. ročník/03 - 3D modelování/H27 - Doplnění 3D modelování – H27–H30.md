# Alternativní příprava – 3D modelování a export (9. ročník)

> Jde o samostatnou alternativu k původní přípravě `H55 - 3D modelování – model a tisk – H55.md`, nikoli o další čtyři hodiny. Použij ji místo původní varianty pro H27–H30; H se v tematickém plánu započítají pouze jednou. Původní informace a vazby na konkrétní ŠVP zůstávají beze změny v původním souboru. Před použitím ověř soulad s konkrétním školním ŠVP a dostupným nástrojem.

- **Hodiny:** H27–H30 · **Dotace:** 4 × 45 minut
- **Nástroj:** lokální 3D editor připravený školou; bez účtu a bez veřejného sdílení
**RVP vazba:** I-9-1-03, I-9-1-04, I-9-4-02

## Pozorovatelný cíl
Žák navrhne rozměrový model `40 × 20 × 5 mm`, sestaví jej z těles, zkontroluje geometrii a exportuje jej do STL, které znovu otevře a ověří rozměry.

**Povinné jádro v této variantě:** digitální model a ověřený export. Fyzický tisk, slicer a G-kód jsou volitelné rozšíření; tiskárna není podmínkou. Pokud místní ŠVP stanoví jinak, řiď se ověřeným školním plánem.

## H27 – Požadavek a skica

| Čas | Činnost |
|---|---|
| 0–5 | Motivace: porovnej papírovou skicu a 3D model jednoduchého organizéru. |
| 5–12 | Demo: osy X, Y, Z a rozměry v milimetrech. |
| 12–32 | Navrhni mělký organizér s maximálním rozměrem `40 × 20 × 5 mm`; skica má základnu `40 × 20 × 2 mm` a dvě stěny vysoké 3 mm. |
| 32–40 | Spolužák zkontroluje 3 rozměry a zda model odpovídá účelu. |
| 40–45 | Ulož skicu a napiš, co budeš ověřovat při tvorbě. |

**Výstup a uložení:** skica `H27_skica_organizeru` v učitelem připravené lokální složce `Informatika_9`; není-li složka připravena, papírové portfolio. Žák vysvětlí spolužákovi jednu volbu rozměru.

## H28 – Tvorba modelu

| Čas | Činnost |
|---|---|
| 0–5 | Otevři lokální editor nebo učitelem připravenou ukázku; připomeň mm a maximální rozměry. |
| 5–12 | Demo: vytvoř základnu `40 × 20 × 2 mm` a dvě stěny `2 × 20 × 3 mm` a `40 × 2 × 3 mm`. |
| 12–32 | Sestav organizér ze tří těles a spoj je do jednoho modelu. |
| 32–40 | Zkontroluj rozměrový limit a ulož zdrojový soubor pod neosobním názvem. |
| 40–45 | Reflexe a záznam jedné provedené kontroly. |

**Výstup a uložení:** zdrojový model `H28_organizer` do lokální složky `Informatika_9`; žák ukáže základnu a obě stěny.

## H29 – Kontrola geometrie

| Čas | Činnost |
|---|---|
| 0–5 | Otevři uložený model a porovnej jej se skicou. |
| 5–12 | Demo: hledej mezery, překrývající se oddělené části a rozměry přesahující limit. |
| 12–32 | Zkontroluj model ze 3 pohledů; oprav jednu učitelem připravenou chybu, například stěnu posunutou mimo základnu. |
| 32–40 | Ověř, že opravený model stále měří nejvýše `40 × 20 × 5 mm`. |
| 40–45 | Ulož opravenou verzi a napiš, jak chyba ovlivnila výsledný model. |

**Výstup a uložení:** opravený model `H29_organizer_kontrola` a kontrolní list v `Informatika_9`; žák představí nalezenou chybu a její opravu.

## H30 – Export a ověření

| Čas | Činnost |
|---|---|
| 0–5 | Zopakuj rozdíl mezi zdrojovým modelem a výměnným formátem STL. |
| 5–12 | Demo: použij vestavěný export STL v připraveném 3D editoru. GIMP není 3D modelovací nástroj. |
| 12–30 | Exportuj soubor jako `model_organizér.stl` a znovu jej otevři v dostupném nástroji nebo v učitelem připraveném prohlížeči. |
| 30–40 | Ověř rozměry `40 × 20 × 5 mm` a zapiš výsledek kontroly. |
| 40–45 | Reflexe, uložení a odevzdání lokální kopie. |

**Výstup a uložení:** zdrojový model, `model_organizér.stl` a kontrolní záznam v `Informatika_9`; žák ukáže, že export znovu otevřel a ověřil všechny tři rozměry.

Pokud škola nemá dostupný lokální editor, žák dokončí rozměrovou skicu a kontrolní list; učitel poskytne připravené STL k ověření. Online registrace není náhradou.

## SVP diferenciace
- Připravená základna, ze které žák doplní dvě stěny; rozměry jsou uvedeny ve vzoru.
- Méně pohledů (2 místo 3), číslovaný postup, více času nebo ústní popis kontroly.

## Rozšíření
Učitel může předvést slicer na připraveném modelu a vysvětlit, že fyzický tisk a nastavení materiálu jsou dobrovolné. Žáci nevytvářejí ani nespouštějí G-kód.

## Reflexe
Žák vysvětlí, kterou kontrolou ověřil/a rozměry a proč exportovaný STL znovu otevřel/a.

## DÚ
Na papír zakresli těleso o rozměrech `20 × 10 × 5 mm`, označ osy X/Y/Z a uveď, který rozměr bys zkontroloval/a po exportu. Očekávání: kontrolovat všechny tři rozměry.
