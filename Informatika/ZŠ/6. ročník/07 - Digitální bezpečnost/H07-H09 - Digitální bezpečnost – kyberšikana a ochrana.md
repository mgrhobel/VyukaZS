# Příprava na hodinu – Digitální bezpečnost a kyberšikana (6. ročník)

> **Zkrácená varianta bloku H7–H9.** Tato 45minutová přehledová hodina spojuje témata současných [H7 – zabezpečení účtů](<./H07 - Digitální bezpečnost – hesla, phishing a stopa – H7.md>), [H8 – phishing](<./H08 - Phishing a podvodné zprávy – H8.md>) a [H9 – kyberšikana](<./H09 - Kyberšikana – podpora a reakce – H9.md>). Je přehledem bloku, nikoli plnou náhradou tří samostatných hodin. Při použití pracuj jen s fiktivními zprávami a účty.

```
═══════════════════════════════════════════════════════
PŘÍPRAVA NA VYUČOVACÍ HODINU – INFORMATIKA
═══════════════════════════════════════════════════════

Datum:          _______________
Třída:          6.
Hodiny:         H7–H9  (zkrácená varianta bloku digitální bezpečnosti)
Časová dotace:  45 minut

NÁSTROJ:   ✓ Prohlížeč – howsecureismypassword.net
           ✓ Volitelně: Google formulář s anketou pro úvodní diskusi
           ✓ Kartičky / scénáře pro hraní rolí (příloha)

TEMATICKÝ CELEK: Blok 1 – Digitální technologie (DT)
TÉMA HODINY:     Digitální bezpečnost – hesla, phishing, kyberšikana, digitální stopa
```

---

## CÍLE HODINY

**Kognitivní:**
- Žák **vysvětlí**, co tvoří silné heslo a proč správce hesel pomáhá
- Žák **rozpozná** příznaky phishingového e-mailu nebo podvodné stránky
- Žák **popíše**, co je kyberšikana a jaké jsou možnosti pomoci
- Žák **uvede** příklady dat, která tvoří jeho digitální stopu

**Procesní:**
- Žák vyhodnotí sílu svého vzorového hesla na testovacím nástroji
- Žák analyzuje scénář kyberšikany a navrhne postup řešení

---

## VÝCHOZÍ ZNALOSTI

- Základní práce s počítačem a internetem
- Přihlašování do školního systému (žáci mají vlastní účet)

**Ověření na začátku (2 min):**
*„Kdo z vás používá pro různé stránky stejné heslo?"* (anketa rukou – bez odhalení hesla)

---

## POMŮCKY A ZDROJE

- ✓ Počítačová učebna nebo projektovaná demonstrace
- ✓ Tester hesel: https://howsecureismypassword.net/
- ✓ Pracovní list `H05_bezpecnost.pdf` – scénáře kyberšikany, phishing příklady
- ✓ Propagační materiál: Bezpečný internet (saferinternet.cz nebo e-bezpecí.cz)
- ✓ Videa (volitelně): Nevídáno.cz – kyberšikana (~5 min)

---

## PRŮBĚH HODINY

### 0–5 min: ZAHÁJENÍ

- Cíl: *„Dnes se budeme chránit – digitálně. Stejně jako zamykáte kolo, musíte chránit svůj účet."*
- Diskusní otázka: *„Kdyby vám někdo ukradl heslo k Instagramu – co nejhoršího by mohl udělat?"*

---

### 5–18 min: HESLA A ÚČTY

**Proč jsou slabá hesla nebezpečná?**

```
Útok hrubou silou (brute force):
  heslo "1234"     → cracking za < 1 sekundu
  heslo "password" → cracking za < 1 sekundu
  heslo "K0f0la!8" → cracking za ~10 let
  heslo "Pes-hraje-fotbal-v-Praze" → cracking za > 1 000 let
```

**Pravidla silného hesla:**
- Délka ≥ 12 znaků (délka > složitost!)
- Kombinace: malá + VELKÁ + číslo + speciální znak
- Jiné heslo pro každou službu (e-mail, škola, hry)
- Správce hesel (Bitwarden, KeePass) – žáci nemusí pamatovat vše

**Praktická ukázka:**

```
1. Otevři howsecureismypassword.net
2. Zkus "qwerty123"           → zobrazí: méně než sekunda
3. Zkus "Mojim-pes-Franta@1" → zobrazí: stovky let
4. Porovnáme výsledky → proč délka pomáhá více?
```

**Dvoufaktorová autentizace (2FA):**
- i když útočník heslo zná, potřebuje i kód z telefonu
- Ukázka: Google Authenticator, SMS kód, e-mail potvrzení

---

### 18–30 min: PHISHING A PODVODY

**Co je phishing?**
```
Phishing = podvodná zpráva/e-mail/SMS, která se tváří jako banka, škola, YouTube...
Cíl: Získat heslo, platební kartu, nebo nainstalovat malware
```

**Rozpoznávání phishingu – příznaky:**

| Příznak | Příklad |
|---|---|
| Podivná doména | `skola-login.xyz` místo `zsbolevec.cz` |
| Naléhavost | „Váš účet bude smazán za 24 hodin!" |
| Gramatické chyby | „Vítáme vás v náš systém" |
| Podezřelý odesílatel | `support@g00gle.com` (dvě nuly) |
| Odkaz nesouhlasí s textem | Tlačítko „Klikni zde" → URL je jiná |

**Aktivita – Analýza phishingového e-mailu:**
*(Učitel promítne připravený falešný e-mail – příklad na pracovním listu)*

```
ÚKOL: Označte v e-mailu minimálně 3 příznaky, že jde o podvod.
```

---

### 30–40 min: KYBERŠIKANA

**Definice a formy:**
```
Kyberšikana = opakované záměrné ubližování prostřednictvím digitálních technologií

Formy:
  • Hanlivé komentáře, posměšné obrázky / memy
  • Vydávání se za jinou osobu (falešný profil)
  • Sdílení soukromých fotek bez souhlasu (sexting)
  • Záměrné vyloučení ze skupiny / hry
  • Hrozby, vydírání
```

**Scénáře k diskusi (skupinová práce):**

```
Scénář A: Spolužák vyfotí Adélu při obědu a pošle foto do třídní skupiny 
          s podpisem "look at this pig 😂". Ostatní lajkují a přidávají emoji.
          → Kdo je kyberšikana? Co by měl udělat: Adéla? Spolužáci? Učitel? Rodiče?

Scénář B: Marek dostává anonymní zprávy: "Nikdo tě nemá rád. Přestaň chodit do školy."
          → Jak by měl Marek reagovat? Kde hledat pomoc? Proč neodpovídat útočníkovi?

Scénář C: Jana zjistí, že někdo vytvořil falešný Instagram s jejím jménem a sdílí 
          tam nepravdivé informace.
          → Co může Jana udělat? (nahlásit, screenshot, kontaktovat školu/policii)
```

**Kde hledat pomoc:**
- Rodiče, třídní učitel, výchovný poradce
- Linka bezpečí: 116 111 (zdarma, 24h)
- e-bezpecí.cz – poradna online
- Policie ČR – pokud jde o trestný čin

---

### 40–43 min: DIGITÁLNÍ STOPA

```
Digitální stopa = vše, co o tobě existuje online

Aktivní stopa: to, co sám sdílíš (příspěvky, fotky, komentáře)
Pasivní stopa: co sbírají systémy (IP adresa, cookies, poloha, vyhledávání)

Pravidlo: co jednou vložíš na internet, může tam zůstat navždy!
```

**Zamyšlení:**
*„Zaměstnavatel si za 5 let prohlédne váš Instagram. Co tam nesmí být?"*

---

### 43–45 min: SHRNUTÍ A REFLEXE

- *„Jaké jsou 3 pravidla silného hesla?"*
- *„Co uděláš, pokud dostaneš zprávu: 'Klikni zde nebo smažeme tvůj účet'?"*
- *„Kde je hranice mezi vtipem a kyberšikanou?"*
- Domácí úkol: Zkontroluj svůj nejdůležitější účet – má dvoufaktorové ověření?

---

## DIFERENCIACE

| Úroveň | Aktivita |
|---|---|
| **Základní** | Pravidla hesel, rozpoznání phishingu z pracovního listu |
| **Střední** | Analýza scénářů, diskuse o reakcích |
| **Rozšíření** | GDPR – jaká práva má uživatel? Právo být zapomenut. |

---

## NAVAZUJÍCÍ TÉMATA

- **7. ročník:** Digitální identita a stopa (DT) – hlubší pohled
- **9. ročník:** Kybernetická bezpečnost – hrozby, sítě, šifrování (DT)
- **Přesah:** Mediální gramotnost – fake news, ověřování zdrojů

---

## ZDROJE A LITERATURA

- RVP ZV 2021 – výstup **I-9-4-05** (bezpečná práce s hesly, rizika digitálních technologií)
- ŠVP 4. ZŠ Plzeň – DT, 6. ročník (bezpečná práce s hesly, autentizace)
- ŠVP Bolevecká ZŠ – DT, 7. ročník (hesla, dvoufaktorová autentizace, kyberšikana)
- e-bezpecí.cz – materiály pro žáky i učitele
- Linka bezpečí: https://www.linkabezpeci.cz/
- Howsecureismypassword.net – interaktivní tester hesel
