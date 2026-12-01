# Rozšiřující závěrečný test – celý rok (nepovinný)

> Volitelný průřezový materiál bez samostatného H označení; nenahrazuje čtvrtletní testy T1–T4 ani povinné ověření.
Test obsahuje látku mimo povinné jádro. Nepoužívej jej místo T1–T4 a nehodnoť jej jako povinný výstup.
**Termín:** Červen  
**Délka:** 45 minut  
**Max bodů:** 20 b

---

### Instrukce pro žáky
Pracuj samostatně. Nepoužívej internet. Čas: 45 minut.

---

### ČÁST A – Teorie (8 b)

**1. (2 b)** Co je to **bitová hloubka** a proč záleží na velikosti souboru?

**2. (2 b)** Vysvětli rozdíl: `opakuj stále` vs. `opakuj dokud <podmínka>`.  
Kdy použiješ každou z nich? Uveď příklad ze hry, například pohyb postavy do chvíle, než se dotkne cíle.

**3. (2 b)** Proč je důležité používat absolutní reference ($A$1) při kopírování vzorce v Excelu?  
Uveď příklad.

**4. (2 b)** Co je Creative Commons a proč by tě to mělo zajímat při stahování obrázků z internetu?

---

### ČÁST B – Scratch a algoritmy (6 b)

**5. (3 b)** Napiš, co dělá tento Scratch pseudokód, a odhadni výsledek:
```
nastav x na 1
opakuj 5 krát:
  zvyš x o x
  řekni x
```

**6. (3 b)** Nakresli vývojový diagram pro: *„Program přijímá čísla dokud uživatel nezadá 0. Pak vypíše součet."*

---

### ČÁST C – Tabulkový procesor (6 b)

**7. (3 b)** Co vypočítá tento vzorec v buňce C1? `=COUNTIF(B1:B20;">"&PRŮMĚR(B1:B20))`

**8. (3 b)** Máš sloupec A: ceny (100, 250, 80, 310, 150).  
Napiš vzorce pro: průměr, maximální cenu, počet cen vyšších než 200.

---

### 🔑 Klíč – Závěrečný test

**1.** Bitová hloubka = počet bitů pro pixel → více bitů = více barev = větší soubor  
**2.** Opakuj stále: nekonečně (např. čekání na ovládání ve hře), Opakuj dokud: skončí po splnění podmínky (např. pohyb postavy do dotyku s cílem).  
**3.** Absolutní ref. = nemění se při kopírování; př: sazba DPH v $A$1, ceny v B1:B10 → =B1*$A$1  
**4.** CC = typ licence; CC-BY = lze použít s uvedením autora; CC-ND = nelze upravovat  
**5.** x: 2, 4, 8, 16, 32 (každé opakování se x zdvojnásobí)  
**6.** Diagram: Start → nastav součet=0 → zadej číslo → je číslo=0? NE→přičti k součtu→zpět; ANO→vypíše→Konec  
**7.** Počet hodnot v B1:B20 větších než průměr  
**8.** =PRŮMĚR(A1:A5)=178; =MAX(A1:A5)=310; =COUNTIF(A1:A5;">200")=2
