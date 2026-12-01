# H32 – Mini projekt: testování a ladění

**Společné zadání a rubrika H30–H33:** [Scratch – hra](<H30-H33 - Scratch – hra – zadání a rubrika.md>).

**Ročník:** 6. · **Čas:** 45 minut  
**Návaznost:** H31 – prototyp „Sběrač 3 hvězd“ → H32 – testy a oprava chyby → H33 – představení hry.  
**Cíl:** Žák provede 3 testy hry, zaznamená očekávaný a skutečný výsledek a opraví chybu v resetu skóre.  
**RVP:** I-9-2-06, I-9-4-04.

| Čas | Průběh |
|---|---|
| 0–5 min | **Motivace:** připomeň, že program může fungovat při prvním spuštění, ale selhat při opakovaném startu. |
| 5–10 min | **Demo:** modeluj test „skóre je 3, kliknu na zelenou vlajku“; očekává se skóre 0, chyba je chybějící blok `nastav skóre na 0`. |
| 10–25 min | **Aktivita:** žák otestuje prototyp H31 nebo připravenou kopii s jedinou chybou; vyplní tabulku očekávaný/skutečný výsledek a doplní reset skóre při startu. |
| 25–33 min | **Procvičení a ověření:** proveď 3 testy: start → skóre 0; sebrání 1 hvězdy → skóre 1; restart z hodnoty 3 → skóre 0. Po opravě zopakuj neúspěšný test. |
| 33–38 min | **Prezentace:** dvojice si ukážou tabulku před opravou a po ní; vysvětlí, který test odhalil chybu. |
| 38–45 min | **Reflexe a uložení:** žák zapíše, co změnil, zda opravu znovu ověřil, a uloží tabulku i opravenou verzi. |

**Pomůcky a výstup:** vlastní kopie projektu nebo připravený papírový program s chybějícím resetem; tabulka se 3 testy a opravená verze `H32_test_hry`. Původní verzi ponech beze změny.  
**SVP:** připrav tabulku se sloupci a jedním vyplněným vzorem, poskytni kratší sadu 2 testů, očísluj kroky nebo nabídni více času a ústní popis.  
**Rozšíření:** přidej hraniční test, kdy hráč spustí hru dvakrát bez sebrání hvězdy, a ověř, že skóre zůstane 0.  
**DÚ:** zapiš jeden vlastní test pro hru: vstupní stav, očekávaný výsledek a skutečný výsledek.  
**Reflexe učitele:** sleduj, zda žák odlišil očekávaný výsledek od skutečného a po opravě zopakoval neúspěšný test.
