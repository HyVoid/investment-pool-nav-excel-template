[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Investeringspool Excel-sjabloon, winstverdelingscalculator & fondseenheidsverrekening NAV-spreadsheet

<img width="1079" height="790" alt="Investeringspool Excel-sjabloon en fondseenheids-NAV-dashboard met live aandeelprijs, partnerbezitspercentages en uitkoopsaldi" src="https://github.com/user-attachments/assets/38949e33-2c8f-4f28-b36a-a3edd5c3ed4a" />

<div align="center">

![License](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-Microsoft%20Excel%20365%20%7C%202021%2B-217346)
![Engine](https://img.shields.io/badge/formulas-100%25%20Native%20%7C%20Zero%20Macros-informational)
![Privacy](https://img.shields.io/badge/privacy-100%25%20Local%20Offline-critical)
![Guarantee](https://img.shields.io/badge/guarantee-30--Day%20Money--Back-success)

**Verdeel gedeelde investeringswinsten eerlijk—zelfs wanneer partners op verschillende data geld storten of opnemen.**

Een plug-and-play Microsoft Excel-sjabloon voor het volgen van een beleggingspool, een calculator voor het verdelen van winsten van de gedeelde portefeuille en een Excel-werkboek met geautomatiseerde eenheidsverrekening en intrinsieke waarde (NAV). Gebouwd voor vrienden- en familiefondsen, beleggingsclubs, vastgoedsyndicaten en handelsgroepen die institutionele nauwkeurigheid willen met een **eenmalige aankoop**, **100% offline gegevensprivacy** en **geen maandelijkse SaaS-kosten**.

[**Koop het volledige Excel-werkboek (eenmalige aankoop · 30 dagen garantie) →**](https://www.theseusworkshop.com/l/FundUnitizationDashboad?utm_source=github&utm_medium=github_readme&utm_campaign=core_paid&utm_content=readme_hero_cta)

[Probeer de gratis interactieve browsersimulator](https://hyvoid.github.io/investment-pool-nav-excel-template/) · [Bekijk de spreadsheet in Google Sheets](https://docs.google.com/spreadsheets/d/1AxRMltjSOJdG32hhfZTYx5cGpA0_ny-G/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)

</div>

---

## Waarom dit werkboek gebruiken? (institutionele fondswiskunde in een Excel-routine van 1 minuut)

Als u geld samenbrengt met vrienden, familie, clubleden of medebeleggers, heeft u geen cloudfondsplatform van $5,000 per jaar nodig—u heeft alleen een transparant, geschilbestendig antwoord nodig op één vraag zodra iemand geld toevoegt of opneemt: **"Hoeveel is het aandeel van elke partner vandaag precies waard?"**

Het **werkboek voor eenheidsverrekening en NAV-boekhouding** verandert de prijsstelling van beleggingsfondsaandelen in een vaste, herhaalbare Microsoft Excel-werkflow. Plak eenvoudig uw stortings-, opname- en brokersaldoregels—en de spreadsheet berekent automatisch de **intrinsieke waarde (NAV) per eenheid**, vergrendelt de winsten van vroege beleggers, voorkomt onbillijke verdunning en werkt de exacte uitkoopwaarde van iedereen bij met **geen formule-slepen**.

* **Plug-and-play copy-paste-werkflow:** gebouwd met moderne native Excel dynamische matrixformules—plak nieuwe rijen en zie aandeelprijzen, eenheidsaantallen en bezitspercentages automatisch bijwerken.
* **100% lokale offline privacy (geen macros):** gevoelige partnernamen, saldi en transactiegeschiedenis blijven strikt op uw eigen computer—nooit geüpload naar externe cloudservers.
* **Eenmalige aankoop versus terugkerende SaaS:** betaal eenmalig en hergebruik het voor onbeperkt veel pools en jaren, met een **30 dagen geld-terug-garantie zonder vragen**.

---

## Probeer het voordat u koopt (gratis live demo & spreadsheetvoorbeeld)

Controleer de wiskunde en bekijk de opbouw van het werkboek zonder risico voordat u het volledige offline `.xlsx`-bestand koopt:

* **Gratis interactieve web simulator:** test gespreide stortingen, marktwinsten/-verliezen en gedeeltelijke uitkopen van leden direct in uw browser: [**Start de interactieve beleggingspool- en NAV-calculator**](https://hyvoid.github.io/investment-pool-nav-excel-template/) *(Spiegel: [Webdemo voor cashflowbeheer](https://hyvoid.github.io/Fund-Unitization-NAV-Excel-tool-for-cashflow-management/))*
* **Alleen-lezen spreadsheetvoorbeeld:** verken de tabbladen, de structuur en de opbouw van de cap table: [**Bekijk het spreadsheetvoorbeeld in Google Sheets**](https://docs.google.com/spreadsheets/d/1AxRMltjSOJdG32hhfZTYx5cGpA0_ny-G/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)

> **Compatibiliteitsnotitie:** het Google Sheets-voorbeeld is alleen voor visuele inspectie en kan `#NAME?`-waarschuwingen tonen door Excel-specifieke dynamische matrixformules (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`). Het downloadbare `.xlsx`-werkboek is ontworpen voor **Microsoft Excel Desktop (Microsoft 365 / Excel 2021+, Windows & Mac)**, waar alle formules automatisch en zonder macros werken.

---

## Het probleem: waarom zelfgemaakte percentagespreadsheets u stilzwijgend geld kosten

Wanneer organisatoren voor het eerst geld samenbrengen voor aandelen, crypto, vastgoed of private deals, volgen ze het bezit meestal met een eenvoudig percentage van het gestorte geld (`Your Cash / Total Cash`). Zodra de portefeuille stijgt of daalt en iemand midden in het jaar geld toevoegt of opneemt, breken vlakke percentages—wat stille financiële overdrachten tussen partners veroorzaakt.

**De gebroken DIY-percentageswerkflow (hoog risico op geschil en audit):**

```text
New partner deposits cash mid-year after the portfolio already grew +30%
-> Organizer manually rewrites ownership % formulas in Excel
-> Early investors' prior profits accidentally get diluted by the late deposit
-> Cell references break (#REF! / #VALUE!) when dragging formulas down
-> Partner dispute erupts when someone asks to cash out
```

**De geautomatiseerde NAV-eenheidsverrekening-werkflow (copy-paste-duidelijkheid in 1 minuut):**

```text
Paste deposit, withdrawal, and current portfolio balance into the ledger
-> Pre-built formulas automatically calculate today's Share Price (NAV per Unit)
-> Early investors' gains stay 100% locked inside the higher share price
-> New deposits buy units at today's live price—exact buyout balances update instantly
```

### Drie verborgen valkuilen in handmatige pool-spreadsheets

1. **Valkuil 1: vroege winsten weggeven bij late stortingen (10%–40% verlies)**
   Stel dat u **$100,000** investeert en de pool groeit naar **$130,000** (+$30,000 winst). Vervolgens doet een vriend mee met **$65,000**, waardoor de totale waarde **$195,000** bedraagt. Bij een vlakke percentagesverdeling (`$65,000 / $195,000 = 33.33%`) geeft u bij een verdeling naar gestort geld stilzwijgend tot **$10,000** van uw winst vóór toetreding weg aan de late deelnemer.
2. **Valkuil 2: de verliessubsidie-boete bij marktdalingen**
   Stel dat een pool van $100,000 met 20% daalt naar **$80,000**, en een nieuwe partner voegt **$40,000** toe om de daling te kopen (totale waarde **$120,000**). Delen door het totale historische geld (`$40,000 / $140,000 = 28.57%`) waardeert het account van de nieuwe partner op slechts **$34,285** (`28.57% x $120,000`)—een **onmiddellijk verlies van $5,715 op dag 1**, puur veroorzaakt door slechte spreadsheetwiskunde.
3. **Valkuil 3: kwetsbare `XIRR`-hacks en dure belastingtijd-opruimingen**
   De `XIRR`-functie van Excel geeft alleen een geannualiseerd percentage rendement—ze kan de **exacte dollaruitkering bij liquidatie van elke partner vandaag** niet berekenen of afstemmen op uw brokersaldo. Het reconstrueren van gebroken maandtabbladen rond de belastingtijd kost doorgaans **$2,500+ aan externe CPA-opruimingskosten**, terwijl cloudfondssoftware **$3,000–$15,000/jaar** kost en het privévermogen van partners aan externe servers blootstelt.

---

## Hoe "beleggingsfonds-eenheidsverrekening" werkt (uitgelegd in gewone taal)

Deze sjabloon past exact de **Unitized Net Asset Value (NAV)**-methode toe die Vanguard ETF's, Fidelity-beleggingsfondsen en gereguleerde particuliere fondsen gebruiken (in lijn met [FASB ASC 946](https://www.fasb.org), [IOSCO Valuation Principles](https://www.iosco.org) en [CFA Institute Pooled Vehicle Standards](https://www.cfainstitute.org))—geautomatiseerd zodat u nooit handmatig hoeft te rekenen:

```text
1. Share Price (NAV)   = Total Pool Market Value / Total Units Already Issued
2. New Units Issued    = New Cash Deposited / Current Share Price (NAV)
3. Partner Cash Value  = Partner's Units Held * Current Share Price (NAV)
4. True Ownership %    = Partner's Units Held / Total Pool Units
```

### Voorbeeld: zie hoe eerlijke verdelingen en uitkopen automatisch worden berekend

| Gebeurtenis die u in Excel plakt | Totale poolwaarde | Totaal eenheden | Automatische aandeelprijs (NAV) | Wat het werkboek automatisch registreert |
| --- | --- | --- | --- | --- |
| **1. Belegger A start de pool met $100,000** | $100,000 | 100,000 | **$1.000** | Geeft **100,000 eenheden** uit aan belegger A tegen $1.000 (100% bezit) |
| **2. Portefeuille groeit +30% op de markt** | $130,000 | 100,000 | **$1.300** | Eenheden blijven 100,000; aandeelprijs stijgt naar **$1.300** (belegger A = **$130,000**) |
| **3. Belegger B doet mee met $65,000** | $195,000 | 150,000 | **$1.300** | Belegger B koopt **50,000 eenheden** tegen $1.300 (33,33% aandeel; belegger A houdt **$130,000** intact) |
| **4. Markt daalt -15% de volgende maand** | $165,750 | 150,000 | **$1.105** | Aandeelprijs daalt naar **$1.105** (A = **$110,500**; B = **$55,250**—precies -15% elk) |
| **5. Belegger A cash 50,000 eenheden uit** | $110,250 | 100,000 | **$1.105** | Belegger A neemt **$55,250 contant** op (`50,000 * $1.105`); de resterende pool wordt herbalanceerd naar 50/50 |

---

## Voor wie dit Basis-editie-werkboek is gebouwd

Ontworpen als een schone Excel-toolkit met kernfuncties voor operators die betrouwbare eenheidsboekhouding willen zonder te betalen voor opgeblazen enterprise-fondssuites:

| Uw rol | Hoe deze sjabloon uw wekelijkse en maandelijkse werkflow oplost |
| --- | --- |
| **Organisatoren van vrienden- en familiepools** *(gedeelde aandelen-/ETF-/crypto-accounts)* | Breng kapitaal samen met familie of vrienden zonder ongemakkelijke geldgesprekken. Plak stortingen en brokersaldi om in 1 minuut glasheldere saldo-updates te delen. |
| **Penningmeesters van beleggingsclubs** *(clubboekhouding & ledenregister)* | Volg ongelijke maandelijkse bijdragen, overgeslagen stortingen, aanvullingen en volledige of gedeeltelijke uitkopen van leden zonder enige formule-sleping. |
| **Leiders van kleine syndicaten en SPV's** *(doorlopende closings & cap table)* | Neem partners in een later stadium op over meerdere afsluitdata, terwijl vroege investeerders automatisch worden beschermd tegen waardeverdunning. |
| **Co-investering- en JV-partners** *(tracker voor gedeelde kapitaalrekening)* | Volg ongelijke kapitaalinjecties en gedeeltelijke winstonttrekkingen tussen zakenpartners in een privé, offline en CPA-klaar register. |
| **Handelsgroepen & opkomende managers** *(offline schaduw-NAV-register)* | Volg marginbijdragen en mark-to-market-opnames naast overzichten van Interactive Brokers, Schwab of beurzen—en vermijd $10,000+/jaar aan fondsbeheer-SaaS. |

---

## Vergelijking: DIY-spreadsheets vs. cloudfonds-SaaS vs. dit lokale Excel-werkboek

| Beslissingsfactor | DIY-percentage- / `XIRR`-sheet | Cloudfondsbeheer-SaaS | Eenheidsverrekening-Excel-werkboek (deze tool) |
| --- | --- | --- | --- |
| **Formuleonderhoud** | Handmatige kolomwijzigingen & cel-slepen (hoog `#REF!`-risico) | Starre webformulieren & langdurige onboarding | **Vaste copy-paste-werkflow**; dynamische formules werken automatisch bij |
| **Eerlijkheid winstverdeling** | Vlak percentage verdunt vroege investeerders bij late stortingen | Institutionele NAV-eenheidsverrekening | **Institutionele NAV-eenheidsverrekening** (100% anti-verdunning) |
| **Prijsmodel** | "Gratis" vooraf, maar duur door winstlekken en CPA-correcties | **$3,000 – $15,000+ / jaar** terugkerend | **Lage eenmalige aankoop** + **30 dagen geld-terug-garantie** |
| **Gegevensprivacy** | Lokaal, maar kwetsbaar en moeilijk te auditen | Vermogen van partners opgeslagen in externe clouds | **100% lokaal offline in Excel**; gegevens verlaten nooit uw computer |
| **Uitkoopberekeningen** | Urenlang reconstrueren van historische tabbladen | Vast achter een maandabonnement | **Directe mark-to-market-uitkoopwaarde** op het live dashboard |

---

## Opgeloste pijnpunten in één oogopslag

| Veelvoorkomend hoofdpijnpunt bij poolboekhouding | Ingebouwde Excel-werkboekoplossing |
| --- | --- |
| **Onbillijke winstverdunning bij late stortingen** | **Geautomatiseerde eenheidsuitgifte:** zet nieuw geld om in eenheden tegen de live NAV van die dag—vergrendelt eerdere winsten automatisch. |
| **Formules die breken bij toevoegen van rijen** | **Dynamische matrices zonder slepen:** plak nieuwe transactierijen; totalen, aandeelprijzen en cap tables van partners breiden zich automatisch uit. |
| **Gissen naar eerlijke uitkoopuitkeringen voor leden** | **Directe terugkoopprijs:** voer een opnamebedrag in dollars of een aantal eenheden in om de exacte uitkering en het bijgewerkte bezitspercentage te berekenen. |
| **Zorgen over cloudprivacy & SaaS-vermoeidheid** | **100% offline `.xlsx`-architectuur:** draait lokaal op uw harde schijf zonder clouduploads en zonder terugkerende rekeningen. |
| **Stressige CPA- en belastingtijd-overdrachten** | **Chronologisch auditspoor:** schoon logboek van elke waarderingsdatum, storting en opname met ingebouwde afstemcontroles. |

---

## Snelstart: voer uw beleggingspool-analyse uit in 5 stappen

Zelfs als u nog nooit fondsboekhouding heeft gedaan, vergrendelt het werkboek de volledige werkflow in vijf eenvoudige stappen:

1. **Test de logica online (optioneel)**
   Probeer voorbeeldstortingen en uitkopen in de [gratis interactieve web simulator](https://hyvoid.github.io/investment-pool-nav-excel-template/) om eenheidsverrekening van NAV in actie te zien.
2. **Voer poolinstellingen en partnernamen in**
   Open het gedownloade `.xlsx`-bestand in Microsoft Excel, voeg uw partnernamen toe, kies uw valuta en stel uw start-eenheidsprijs in (bijv. `$1.00`).
3. **Kopieer en plak stortingen (geen formule-slepen)**
   Plak voor elke storting de datum, de partnernaam, het bedrag in dollars en de totale marktwaarde van de pool direct vóór de storting. Het blad geeft automatisch exacte eenheden uit tegen de live NAV van die dag.
4. **Plak periodieke portefeuillesaldi om live P&L te volgen**
   Telkens wanneer u uw brokers- of banksaldo controleert (wekelijks, maandelijks of vóór een geldoverboeking), voert u de totale rekeningwaarde in. Het saldo in dollars, de netto P&L en het bezitspercentage van elke partner werken zich direct bij.

   <img width="1198" height="790" alt="Geautomatiseerd beleggingspool-logboek met chronologische stortingen, marktwaarderingen en updates van partnerbezit" src="https://github.com/user-attachments/assets/c94542ca-18ff-4b0b-ae54-1c5eb4c1defb" />

5. **Verwerk gedeeltelijke opnames of volledige uitkopen in seconden**
   Leg een opnameregel vast wanneer een lid zijn aandeel te gelde maakt. Het werkboek prijst de teruggekochte eenheden automatisch tegen de NAV van vandaag en herbalanceert de percentages van de overige partners.

---

## Koop het volledige Excel-werkboek (eenmalige aankoop · 30 dagen garantie)

Stop met het debuggen van kwetsbare percentagespreadsheets of te veel betalen voor terugkerende cloudsoftware. Vergrendel uw gedeelde kapitaalboekhouding vandaag nog in een schoon, permanent offline Excel-systeem:

* **Directe copy-paste-automatisering:** geen macros, geen formule-slepen, binnen 1 minuut klaar voor gebruik.
* **100% lokale privacy & levenslang hergebruik:** sla op op uw eigen machine en hergebruik het voor onbeperkt veel pools met één enkele betaling.
* **Risicovrije 30 dagen terugbetalinggarantie:** probeer het werkboek 30 dagen met de echte cijfers van uw pool—als het u niet uren hoofdpijn met boekhouding bespaart, vraag dan moeiteloos een volledige terugbetaling aan.

👉 [**Koop het volledige Excel-werkboek voor eenheidsverrekening van fondsen en NAV van beleggingspools →**](https://www.theseusworkshop.com/l/FundUnitizationDashboad?utm_source=github&utm_medium=github_readme&utm_campaign=core_paid&utm_content=readme_bottom_cta)

> **Nieuw bij Theseus Workshop en wilt u ons Excel-vakmanschap eerst gratis testen?** Pak onze gratis / Pay-What-You-Want [**16-Week Rolling Cash Flow Forecast Excel Template**](https://github.com/HyVoid/rolling-cashflow-forecast) om onze macrovrije ontwerpstijl volledig risicovrij te ervaren.

---

## Technische reikwijdte & grenzen van de Basis-editie

We bouwen eerlijke, gerichte tools zodat u precies weet wat deze **Basis-editie** omvat—en waar maatwerk op ondernemingsniveau begint:

* **Excel-versievereiste:** ontworpen voor **Microsoft Excel Desktop (Microsoft 365 of Excel 2021+, Windows & macOS)** met native dynamische matrixformules (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`) en **geen VBA-macro's**. *(Niet compatibel met Excel 2016/2019, Google Sheets of Apple Numbers voor directe formule-uitvoering.)*
* **Kernboekhoudkundige reikwijdte:** gebouwd voor schone, tijdsgewogen NAV-eenheidsverrekening bij inschrijvingen, terugkopen en mark-to-market P&L. Complexe institutionele fee-watervallen (GP/LP carried interest, drempelrendementen, high-water marks), illiquide side-pocket-schema's en multi-valuta FX-hedging zijn bewust uitgesloten van deze basis-editie om de werkflow snel en beginner-vriendelijk te houden.
* **Aanbevolen poolomvang:** out-of-the-box geoptimaliseerd voor **3 tot 20 actieve deelnemers** die wekelijks of maandelijks cashflows en waarderingen registreren.
* **Handmatige offline waarderingsinvoer:** marktwaarden van de portefeuille worden direct vóór stortingen/opnames handmatig geplakt om uw account 100% offline te houden zonder enige afhankelijkheid van broker-API's.
* **Operationele tool (geen fiscaal of juridisch advies):** levert een auditklaar eenhedenlogboek en cashflow-log; raadpleeg een erkende CPA of belastingadviseur voor formele fiscale aangiften van partnerships (bijv. IRS Schedule K-1 of IRC Section 704(b)).

---

## Vragen, functieverzoeken & ondersteuning

Hulp nodig bij het aanpassen van dit werkboek aan uw pool, of wilt u een geavanceerde functie (zoals beheersvergoedingen of watervallen van carried interest) aanvragen voor een toekomstige Pro-editie?

* **Vragen & gebruikhulp:** [Stel een vraag in communitydiscussies](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
* **Functie- & Pro-editie-verzoeken:** [Dien een scenarioverzoek in](https://github.com/HyVoid/investment-pool-nav-excel-template/issues/new?template=feature-pro-request.yml) of [deel een idee in discussies](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
* **Technische bug melden:** [Open het bugmeldingsformulier](https://github.com/HyVoid/investment-pool-nav-excel-template/issues/new?template=bug-report.yml)
* **Productupdates:** [Volg release- en verbeteringsnotities](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacyherinnering: publiceer nooit echte beleggersnamen, bankgegevens, brokeroverzichten, belastingdocumenten of live portefeuillegegevens in openbare GitHub-issues of discussies. Gebruik alleen fictieve partner-ID's en synthetische bedragen. Controleer bij browserdemo's de implementatiedetails voordat u echte gegevens invoert—bij twijfel, test met synthetische cijfers.*

---

## Ontdek meer kant-en-klare business decision-toolkits

Dit werkboek maakt deel uit van de **Theseus Workshop Business Decision Toolbox**—een suite van plug-and-play Microsoft Excel-modellen voor operators, beleggers en slanke teams.

### Gratis starten (lead magnet — Pay What You Want)

* [**rolling-cashflow-forecast**](https://github.com/HyVoid/rolling-cashflow-forecast) *(gratis / Pay What You Want)* — *Hebben we over 6–12 weken nog genoeg geld op de bank?* Rolled cashflow-prognose van 16 weken met de directe methode, open PO-tracking en waarschuwingen voor geldtekort.

### Vastgoed, leningen & gedeeld kapitaal

* [**family-loan-tracker-excel**](https://github.com/HyVoid/family-loan-tracker-excel) — *Hoeveel is vandaag werkelijk verschuldigd na jaren van overboekingen en opgelopen rente?* Stem langlopende geldoverboekingen en rente-aangroei af tot een helder huidig saldo.
* [**Multifamily-Value-Add-Acquisition-Model**](https://github.com/HyVoid/Multifamily-Value-Add-Acquisition-Model) — *Levert deze vastgoedacquisitie na renovatie en operationele aannames nog steeds eigen vermogen op?* Evalueer rendementen van meergezinswoningen onder renovatie-financiering en exploitatiesscenario's.
* [**Real-Estate-Valuation-all-in-one-calculator**](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator) — *Wat is een pand waard volgens verschillende waarderingsmethoden?* Bereken de waarde van een pand met meerdere methoden inclusief belasting- en CapEx-modellering.
* [**real-estate-development-feasibility-excel**](https://github.com/HyVoid/real-estate-development-feasibility-excel) — *Bij welke maximale aankoopprijs van grond wordt dit ontwikkelingsproject bankabel?* Screen grondvergelijkingen, schat bouwkosten en bereken winst-op-kost-drempels.
* [**RTL_Loan_Sizer_Pricer**](https://github.com/HyVoid/RTL_Loan_Sizer_Pricer) — *Welke financieringsstructuur is haalbaar onder verschillende lener- en zekerheidsscenario's?* Vergelijk leenscenario's met risico-aangepaste financieringsaannames.

### Basis financiën, budgettering & multi-entiteit-operaties

* [**Personal-Business-Dual-Track-Budget-Manager**](https://github.com/HyVoid/Personal-Business-Dual-Track-Budget-Manager) — *Waar worden privé- en zakelijk geld vermengd of verkeerd toegewezen?* Scheid privé- en zakelijke cashflows in onafhankelijk gevolgde budgetsporen.
* [**3-statement-financial-model-excel**](https://github.com/HyVoid/3-statement-financial-model-excel) — *Hoe zien onze jaarrekeningen eruit onder verschillende exploitatie- en financieringsscenario's?* Koppel omzet, kosten, werkkapitaal en schulden in een geïntegreerd 3-statement-model.
* [**multi-entity-expense-allocation**](https://github.com/HyVoid/multi-entity-expense-allocation) — *Worden gedeelde kosten eerlijk over entiteiten verdeeld?* Verdeel leveranciersfacturen over rechtspersonen en operationele activa met configureerbare toewijzingsregels.
* [**assisted-living-cost-allocation-excel**](https://github.com/HyVoid/assisted-living-cost-allocation-excel) — *Hoeveel van de gerapporteerde marge van elk gebouw is echt en hoeveel komt door kostentoewijzing van het hoofdkantoor?* Verdeel gedeelde kosten over operationele eenheden en stem af op de totalen van het bedrijf.
* [**saas-finance-mrr-burn-rate-excel**](https://github.com/HyVoid/saas-finance-mrr-burn-rate-excel) — *Kunnen we deze week aanwervingen, marketing en leveranciersverplichtingen nakomen zonder geld tekort te komen?* Volg wekelijkse burn, MRR/ARR-waterval-afwijkingen, retentie en loonkosten.
* [**startup-financial-model-excel**](https://github.com/HyVoid/startup-financial-model-excel) — *Loopt ons groeiplan geld tekort voordat de monetarisatie van cohorten inhaalt?* Voorspel meerjarige cashburn, runway, unit economics en verwatering door fundraising.

### Voorraad, groothandel & wereldhandel

* [**b2b-pricing-landed-cost-excel-model**](https://github.com/HyVoid/b2b-pricing-landed-cost-excel-model) — *Welke groothandelsprijzen en klantsegmenten behouden werkelijk marge als vracht, rechten, betaalvoorwaarden en valuta volledig worden doorberekend?* Bereken landed costs op SKU-niveau en prijswatervallen van de nettomarge.
* [**landed-cost-calculator-retail-deduction-excel**](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel) — *Wat is de werkelijke nettomarge per SKU na verrekening van de feitelijke landed costs en detailhandel-aftrekken?* Stem geschatte PO-landed-costs af op werkelijke vracht, rechten, valuta en aftrekken van retailers.
* [**Multi-Currency-Trade-Financial-Analyzer**](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer) — *Welke handelsstromen zijn na valuta-effecten werkelijk winstgevend?* Meet de winstgevendheid van multi-valuta-handel over grensoverschrijdende operaties.
* [**freight-forwarder-job-costing-excel**](https://github.com/HyVoid/freight-forwarder-job-costing-excel) — *Welke vrachtboekingen zijn na alle kosten, vergoedingen en valuta-omrekeningen werkelijk winstgevend?* Stem omzet, COGS, bankkosten en containerkosten af over transacties met gemengde valuta.
* [**cross-entity-logistics-console**](https://github.com/HyVoid/cross-entity-logistics-console) — *Welke containers en klanten zijn over douane- en vlootoperaties heen werkelijk winstgevend?* Consolideer douane-afhandeling en vlootuitvoering in één winstgevendheidsbeeld.

### E-commerce & detailhandelsoperaties

* [**shopify-cash-flow-forecast-excel-toolkit**](https://github.com/HyVoid/shopify-cash-flow-forecast-excel-toolkit) — *Welke operationele verplichtingen veroorzaken de komende twaalf weken een geldprobleem?* Koppel Shopify-verkopen, banktransacties, advertentie-uitgaven en voorraadaankopen in één kader.
* [**shopify-pnl-reconciliation-excel**](https://github.com/HyVoid/shopify-pnl-reconciliation-excel) — *Is elke Shopify-winkel werkelijk winstgevend na afstemming van echte SKU-kosten, gedeelde kosten en bankkosten?* Maak van exports van meerdere winkels en bankafschriften een betrouwbare maandelijkse P&L.
* [**ecommerce-profit-calculator-excel**](https://github.com/HyVoid/ecommerce-profit-calculator-excel) — *Welke bestellingen zijn na alle verborgen kosten werkelijk winstgevend en waar lekt geld weg?* Stem uitbetalingen, verzending, betaalvergoedingen en marktplaatscommissies over kanalen af.
* [**amazon-wbr-sqp-analytics-template**](https://github.com/HyVoid/amazon-wbr-sqp-analytics-template) — *Wat is er deze periode werkelijk veranderd en welke producten of zoekwoorden hebben dat veroorzaakt?* Verander Amazon Seller Central SQP- en Sellerboard-exports in managementoverzichten.
* [**Revenue-Management-Decision-Engine**](https://github.com/HyVoid/Revenue-Management-Decision-Engine) — *Is er genoeg betekenisvolle informatie veranderd om een prijsaanpassing te rechtvaardigen?* Beheer prijsaanbevelingen met guardrails die onnodige omzetvolatiliteit voorkomen.

### Productie, job costing & dienstverlening

* [**food-manufacturing-cost-calculator-excel**](https://github.com/HyVoid/food-manufacturing-cost-calculator-excel) — *Welke producten zijn werkelijk winstgevend nadat alle productiekosten zijn toegedeeld?* Verdeel fabrieksarbeid, nutsvoorzieningen, overhead en materialen over elke SKU.
* [**custom-label-pricing-calculator**](https://github.com/HyVoid/custom-label-pricing-calculator) — *Wat moeten we rekenen voor een bestelling van aangepaste labels per kwantiteitsniveau?* Modelleer kosten per vierkante inch van het substraat, instelkosten en kwantiteitskortingen.
* [**construction-job-costing-excel-template**](https://github.com/HyVoid/construction-job-costing-excel-template) — *Welke aannemersprojecten en klanten zijn na alle projectkosten werkelijk winstgevend?* Koppel lead-schatting, projectuitvoering en werkelijke kostenregistratie in één werkboek.
* [**uk-residential-costing-software**](https://github.com/HyVoid/uk-residential-costing-software) — *Haalt dit bouwproject zijn doelmarge zodra bouwplaatslogistiek, afval en wijzigingen in vakmannentarieven zijn meegenomen?* Scheid fysieke hoeveelheden van volatiele tarieven van vakmensen en laat opslagen doorwerken in offertes.
* [**Flora-Pastry-Coffee-Shop-Operating-Control-System**](https://github.com/HyVoid/Flora-Pastry-Coffee-Shop-Operating-Control-System) — *Is de winkel werkelijk winstgevend na alle kosten van ingrediënten, arbeid en exploitatie?* Koppel receptkosten, verkoop, voorraadverbruik en operationele uitgaven.
* [**travel-agency-accounting-excel-template**](https://github.com/HyVoid/travel-agency-accounting-excel-template) — *Welke reisboekingen leveren werkelijk nettowinst en positieve cashflow op?* Volg projectkosten per boeking, brutomarges, AR/AP-afwikkeling en multi-valuta-cashflow.

---

## Over Theseus Workshop

**Pure nut. Geen franje.** Bij **Theseus Workshop** ontwikkelen we plug-and-play Microsoft Excel-beslissings-toolkits voor oprichters, kleine fondsen en hands-on operators die institutionele helderheid willen zonder enterprise-SaaS-abonnementen.

Elk werkboek gebruikt **100% transparante native Excel-formules** (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`) met **geen VBA-macro's en geen cloudprivacyrisico's**—zodat u uw cijfers lokaal kunt plakken en in enkele minuten zelfverzekerde beslissingen kunt nemen.

🏢 **[Ontdek de volledige Theseus Workshop-collectie →](https://www.theseusworkshop.com)**

---

## Licentie

Gedistribueerd onder de [MIT Open Source License](https://opensource.org/licenses/MIT).
