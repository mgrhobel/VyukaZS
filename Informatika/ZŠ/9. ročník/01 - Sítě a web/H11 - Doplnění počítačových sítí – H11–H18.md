# Alternativní příprava – počítačové sítě a web (9. ročník)

> Jde o samostatnou alternativu k původní přípravě `H40 - Počítačové sítě – principy a web – H40–H41.md`, nikoli o dalších osm hodin. Použij ji místo původní varianty pro H11–H18; H se v tematickém plánu započítají pouze jednou. Původní informace a vazby na konkrétní ŠVP zůstávají beze změny v původním souboru. Před použitím ověř soulad s konkrétním školním ŠVP a dostupným nástrojem.

- **Hodiny:** H11–H18 · **Dotace:** 8 × 45 minut
- **Pomůcky:** papírové síťové karty a připravené diagramy; žádné příkazy ani skutečné adresy zařízení
**RVP vazba:** I-9-4-03, I-9-4-04, I-9-4-05

## Pozorovatelný cíl
Žák vysvětlí cestu požadavku od klienta k serveru, rozliší adresu, název domény a URL, porovná HTTP/HTTPS, zvolí vhodné připojení a navrhne bezpečný postup při třech modelových závadách.

Všechny adresy jsou fiktivní příklady určené pro dokumentaci. Žák nikdy nezjišťuje, nezapisuje ani nesdílí IP adresu vlastního zařízení. Výstupy ukládej do učitelem připravené lokální složky `Informatika_9`; není-li připravená, použij papírové portfolio.

## Společná struktura každé hodiny
**5 min motivace → 7 min demo → 20 min aktivita → 8 min ověření → 5 min reflexe a uložení = 45 min.**

Výstup ukládej do složky `Informatika_9` pod názvem `H11_klient_server.txt`, `H12_ip.txt`, `H13_dns.txt`, `H14_url.txt`, `H15_https.txt`, `H16_cloud.txt`, `H17_pripojeni.txt` nebo `H18_zavady.txt`; není-li lokální složka připravena, použij papírové portfolio. V každé hodině žák krátce představí spolužákovi jedno rozhodnutí nebo ověřený výsledek.

| Hodina | Zadání a konkrétní ověření |
|---|---|
| H11 – Klient, server a switch | Rozlož 5 karet: 2 klienti, switch, server a tiskárna. Vysvětli trasu požadavku klient → switch → server; druhý klient nesmí být zaměněn za server. |
| H12 – IP adresa | Přiřaď zařízení ve fiktivním schématu adresám `192.0.2.10` a `192.0.2.11`. Vysvětli, že adresa identifikuje zařízení v síti a že nejde o vlastní adresu žáka. |
| H13 – DNS | Použij připravený záznam `ukazka.invalid → 192.0.2.10`. Seřaď kroky: zadání názvu, dotaz DNS, získání adresy, spojení se serverem. |
| H14 – URL, hypertextový odkaz a vyhledávání | Rozlož `https://ukazka.invalid/kniha?strana=2` na schéma, doménu, cestu a parametr; rozliš napsanou URL od hypertextového odkazu. Z 3 vytištěných modelových výsledků vyhledávání vyber ten, jehož zdroj odpovídá otázce, a zdůvodni volbu. Sestav 5 kroků požadavku klient–server; žádný web se neotevírá. |
| H15 – HTTP a HTTPS | Porovnej 2 modelové přenosy. Uveď, že HTTPS šifruje spojení, samo ale nedokazuje pravdivost obsahu ani důvěryhodnost autora. |
| H16 – Cloud | Roztřiď 3 fiktivní příklady na lokální, vzdálené a synchronizované uložení. U každého uveď výhodu, riziko a offline alternativu; nepřihlašuj se ke službě. |
| H17 – Volba připojení | Pro 3 situace (počítač–tiskárna, telefon–sluchátka, učebna–internet) vyber kabelové nebo bezdrátové připojení a zdůvodni jednu výhodu i omezení. |
| H18 – Typické závady | U 4 karet (bez zvuku, nenačtená stránka, odpojená tiskárna, pomalé připojení) seřaď bezpečné kroky od jednoduché kontroly po požádání správce o pomoc. |

### Ukázka pro H18
U nenačtené stránky nejdřív ověř, zda funguje jiná připravená stránka, zda je zařízení připojeno a zda je správně zapsaný název. Neprováděj změny nastavení ani příkazy na školním zařízení.

## SVP diferenciace
- Předvyplněné karty, menší počet prvků (3 místo 5) a vyřešený vzor H11.
- Každý úkol lze dokončit ústně, přemístěním karet nebo krátkou odpovědí; poskytni více času.

## Rozšíření
H14: vysvětli, proč samotné `https://` nepotvrzuje, že je obsah pravdivý. H18: roztřiď, které závady může bezpečně zkontrolovat uživatel a kdy musí požádat správce.

## Reflexe
Na konci každé hodiny žák napíše jednu větu „Dnes jsem ověřil/a, že…“; učitel kontroluje, zda se neobjevuje záměna názvu domény, IP adresy a URL.

## DÚ
Nakresli na papír trasu požadavku od klienta přes switch k serveru a doplň fiktivní adresy `192.0.2.10` a `192.0.2.11`. Vysvětli, co by v této trase udělal DNS; nepoužívej vlastní zařízení ani síťové údaje.
