# T3 – Volitelné rozšíření: Python nebo lokální HTML (H69)

## T3 – Volitelné rozšíření: Python nebo lokální HTML (H69)

**Čas:** 45 minut · **Max.:** 12 b · **Rozšíření, nikoli povinný výstup**  
Vyber jednu variantu. Internet ani osobní účet nejsou potřeba; ulož výsledek lokálně a znovu jej otevři.

### Varianta A – Python: součet a testování (12 b)

```python
hodnoty = [2, 4, 6]
soucet = 1
for hodnota in hodnoty:
    soucet += hodnota
print(soucet)
```

1. Urči skutečný výstup programu. (3 b)  
2. Najdi chybu a zapiš opravenou počáteční hodnotu i správný výsledek. (4 b)  
3. Uveď očekávaný výsledek pro prázdný seznam po opravě. (3 b)  
4. Popiš, jak ověříš lokální kopii programu. (2 b)

### Varianta B – HTML/CSS: lokální seznam (12 b)

```html
<h1>Pomůcky</h1>
<u1>
  <li>Pravítko</li>
  <li>Guma</li>
</u1>
```

1. Najdi chybnou značku a oprav ji. (4 b)  
2. Doplň CSS, které nastaví světlé pozadí a tmavý text. (3 b)  
3. Popiš, jaké dvě položky se mají v seznamu zobrazit. (2 b)  
4. Uveď, jak stránku uložíš a ověříš lokálně bez internetu. (3 b)

### Klíč T3

**Varianta A:** 1. Výstup `13`. 2. Součet se inicializuje na `0`; opravený výsledek je `12`. 3. Prázdný seznam dá součet `0`. 4. Uložit lokální kopii a znovu spustit testy `[2,4,6] → 12` a `[] → 0`.  
**Varianta B:** 1. `u1` se opraví na `ul`. 2. Např. `body { background: white; color: #111; }`. 3. Nadpis „Pomůcky“ a položky „Pravítko“, „Guma“. 4. Uložit jako lokální `.html` soubor a znovu otevřít; očekávají se dvě položky bez síťového načítání.

---
