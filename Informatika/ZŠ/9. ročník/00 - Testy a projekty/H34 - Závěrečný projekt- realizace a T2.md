# H34 – Závěrečný projekt: realizace a T2

**Ročník:** 9. · **Zařazení:** povinné jádro · **Čas:** 30 minut (25 práce + 5 kontrola) · **Maximum:** 12 bodů
**RVP:** I-9-2-05, I-9-2-06, I-9-4-02

### Zadání

1. Proměnná skóre začíná na 0. Uveď očekávání po 0, 1 a 3 předmětech. (3 b)
2. Po druhém spuštění skóre ukazuje 6 místo 3. Uveď pravděpodobnou příčinu a opravu. (3 b)
3. Zapiš běžný test, hraniční test a test opakovaného startu s očekáváním. (3 b)
4. Popiš lokální uložení a ověření opětovného otevření bez účtu. (3 b)

### Klíč

1. `0, 1, 3`. (3 b)
2. Chybí reset skóre při startu; vložit nastavení skóre na 0. (3 b)
3. Např. 1 předmět → 1; 0 předmětů → 0; druhý start po 3 předmětech → 3. (3 b)
4. Uložit lokální soubor, zavřít jej, otevřít znovu a zopakovat stejné testy. (3 b)

**SVP:** předvyplněná tabulka skóre, vzor jednoho testu a více času.  
**Rozšíření:** přidej test, že skóre nesmí po restartu převzít starou hodnotu.  
**Reflexe:** Uveď jeden test a jeho očekávaný výstup.

