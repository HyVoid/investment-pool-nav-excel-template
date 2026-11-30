[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Modèle Excel de pool d'investissement, calculateur de répartition des profits et tableur de comptabilisation par unités et de NAV de fonds

<img width="1079" height="790" alt="Modèle Excel de pool d'investissement et tableau de bord NAV de fonds affichant le prix de l'unité en direct, les pourcentages de propriété des partenaires et les soldes de rachat" src="https://github.com/user-attachments/assets/38949e33-2c8f-4f28-b36a-a3edd5c3ed4a" />

<div align="center">

![License](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-Microsoft%20Excel%20365%20%7C%202021%2B-217346)
![Engine](https://img.shields.io/badge/formulas-100%25%20Native%20%7C%20Zero%20Macros-informational)
![Privacy](https://img.shields.io/badge/privacy-100%25%20Local%20Offline-critical)
![Guarantee](https://img.shields.io/badge/guarantee-30--Day%20Money--Back-success)

**Répartissez équitablement les profits d'un investissement partagé—même lorsque les partenaires déposent ou retirent de l'argent à des dates différentes.**

Un classeur Excel Microsoft prêt à l'emploi pour suivre un pool d'investissement, un calculateur de répartition des profits du portefeuille partagé et un classeur automatisé de comptabilisation par unités et de calcul de la valeur liquidative (NAV). Conçu pour les fonds familiaux et entre amis, les clubs d'investissement, les syndicats immobiliers et les groupes de trading qui souhaitent une précision institutionnelle avec **un achat unique**, **une confidentialité des données 100 % hors ligne** et **zéro frais SaaS mensuels**.

[**Obtenir le classeur Excel complet (achat unique · garantie 30 jours) →**](https://www.theseusworkshop.com/l/FundUnitizationDashboad?utm_source=github&utm_medium=github_readme&utm_campaign=core_paid&utm_content=readme_hero_cta)

[Essayer le simulateur interactif gratuit dans le navigateur](https://hyvoid.github.io/investment-pool-nav-excel-template/) · [Apercevoir la feuille de calcul dans Google Sheets](https://docs.google.com/spreadsheets/d/1AxRMltjSOJdG32hhfZTYx5cGpA0_ny-G/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)

</div>

---

## Pourquoi utiliser ce classeur ? (mathématiques de fonds institutionnelles en une routine Excel d'une minute)

Si vous mettez de l'argent en commun avec des amis, la famille, des membres d'un club ou des co-investisseurs, vous n'avez pas besoin d'une plateforme de fonds cloud à $5,000/an—il vous suffit d'une réponse transparente et incontestable à une seule question dès que quelqu'un ajoute ou retire de l'argent : **« Combien vaut exactement la part de chaque partenaire aujourd'hui ? »**

Le **classeur de comptabilité par unités et de valeur liquidative (NAV)** transforme la tarification des parts de fonds communs en un flux de travail Microsoft Excel fixe et reproductible. Collez simplement vos lignes de dépôt, de retrait et de solde de courtier—et le tableur calcule automatiquement la **valeur liquidative (NAV) par unité**, verrouille les profits des premiers investisseurs, empêche la dilution injuste et met à jour la valeur de rachat exacte de chacun avec **zéro glissement de formules**.

* **Flux de travail copier-coller prêt à l'emploi :** construit avec les formules dynamiques natives modernes d'Excel—collez de nouvelles lignes et regardez les prix des parts, les nombres d'unités et les pourcentages de propriété se mettre à jour automatiquement.
* **Confidentialité locale hors ligne 100 % (zéro macro) :** les noms des partenaires, les soldes et l'historique des transactions sensibles restent strictement sur votre propre ordinateur—jamais téléversés sur des serveurs cloud tiers.
* **Achat unique contre SaaS récurrent :** payez une fois et réutilisez pour un nombre illimité de pools et d'années, avec une **garantie de remboursement de 30 jours sans questions**.

---

## Essayez avant d'acheter (démo en direct gratuite et aperçu du tableur)

Vérifiez les calculs et inspectez la structure du classeur sans risque avant d'acheter le fichier `.xlsx` complet hors ligne :

* **Simulateur Web interactif gratuit :** testez les dépôts échelonnés, les gains/pertes de marché et les rachats partiels de membres directement dans votre navigateur : [**Lancer le calculateur interactif de pool d'investissement et de NAV**](https://hyvoid.github.io/investment-pool-nav-excel-template/) *(Miroir : [Démo Web de gestion des flux de trésorerie](https://hyvoid.github.io/Fund-Unitization-NAV-Excel-tool-for-cashflow-management/))*
* **Aperçu du tableur en lecture seule :** explorez les onglets, la structure et la disposition du tableau de cap table : [**Voir l'aperçu du tableur sur Google Sheets**](https://docs.google.com/spreadsheets/d/1AxRMltjSOJdG32hhfZTYx5cGpA0_ny-G/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)

> **Note de compatibilité :** l'aperçu Google Sheets est destiné à une inspection visuelle uniquement et peut afficher des avertissements `#NAME?` en raison des formules de tableau dynamique propres à Excel (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`). Le classeur `.xlsx` téléchargeable est conçu pour **Microsoft Excel Desktop (Microsoft 365 / Excel 2021+, Windows et Mac)** où toutes les formules s'exécutent automatiquement sans aucune macro.

---

## Le problème : pourquoi les tableurs de pourcentages « fait maison » vous coûtent silencieusement de l'argent

Lorsque les organisateurs mettent pour la première fois de l'argent en commun pour des actions, des cryptos, de l'immobilier ou des transactions privées, ils suivent généralement la propriété avec un simple pourcentage d'argent versé (`Your Cash / Total Cash`). Dès que le portefeuille monte ou baisse et que quelqu'un ajoute ou retire de l'argent en cours d'année, les pourcentages plats se brisent—créant des transferts financiers silencieux entre les partenaires.

**Le flux de travail défectueux des pourcentages DIY (risque élevé de litige et d'audit) :**

```text
New partner deposits cash mid-year after the portfolio already grew +30%
-> Organizer manually rewrites ownership % formulas in Excel
-> Early investors' prior profits accidentally get diluted by the late deposit
-> Cell references break (#REF! / #VALUE!) when dragging formulas down
-> Partner dispute erupts when someone asks to cash out
```

**Le flux de travail automatisé de comptabilisation par unités et de NAV (clarté du copier-coller en 1 minute) :**

```text
Paste deposit, withdrawal, and current portfolio balance into the ledger
-> Pre-built formulas automatically calculate today's Share Price (NAV per Unit)
-> Early investors' gains stay 100% locked inside the higher share price
-> New deposits buy units at today's live price—exact buyout balances update instantly
```

### Trois pièges cachés dans les tableurs de pool manuels

1. **Piège 1 : céder les profits précoces lors de dépôts tardifs (fuite de 10%–40%)**
   Supposons que vous investissiez **$100,000** et fassiez passer le pool à **$130,000** (+$30,000 de profit). Un ami rejoint ensuite avec **$65,000**, portant la valeur totale à **$195,000**. Avec une répartition à pourcentage plat (`$65,000 / $195,000 = 33.33%`), si vous répartissez les profits selon l'argent versé, **vous cédez silencieusement jusqu'à $10,000 de votre profit antérieur à l'entrée au nouveau venu**.
2. **Piège 2 : la pénalité de subvention des pertes lors des replis du marché**
   Supposons qu'un pool de $100,000 baisse de 20 % à **$80,000**, et qu'un nouveau partenaire ajoute **$40,000** pour acheter à la baisse (valeur totale **$120,000**). La division par l'argent historique total (`$40,000 / $140,000 = 28.57%`) valorise le compte du nouveau partenaire à seulement **$34,285** (`28.57% x $120,000`)—une **perte immédiate de $5,715 au jour 1** causée purement par un mauvais calcul dans le tableur.
3. **Piège 3 : astuces `XIRR` fragiles et nettoyages coûteux à la période fiscale**
   La fonction `XIRR` d'Excel ne renvoie qu'un pourcentage de rendement annualisé—elle ne peut pas calculer le **montant exact en dollars du paiement de liquidation de chaque partenaire aujourd'hui** ni le rapprocher de votre solde de courtier. Reconstruire des onglets mensuels endommagés à la période fiscale coûte régulièrement **$2,500+ de frais de nettoyage par un CPA externe**, tandis que les logiciels de fonds cloud coûtent **$3,000–$15,000/an** et exposent le patrimoine privé des partenaires à des serveurs tiers.

---

## Comment fonctionne la « comptabilisation par unités d'un fonds commun » (explication en langage simple)

Ce modèle applique exactement la méthode **Unitized Net Asset Value (NAV)** utilisée par les ETF Vanguard, les fonds communs Fidelity et les fonds privés réglementés (conforme aux [FASB ASC 946](https://www.fasb.org), [principes de valorisation IOSCO](https://www.iosco.org) et [normes sur les véhicules groupés du CFA Institute](https://www.cfainstitute.org))—de manière automatisée pour que vous ne fassiez jamais les calculs à la main :

```text
1. Share Price (NAV)   = Total Pool Market Value / Total Units Already Issued
2. New Units Issued    = New Cash Deposited / Current Share Price (NAV)
3. Partner Cash Value  = Partner's Units Held * Current Share Price (NAV)
4. True Ownership %    = Partner's Units Held / Total Pool Units
```

### Exemple détaillé : voyez comment les répartitions équitables et les rachats se calculent automatiquement

| Événement que vous collez dans Excel | Valeur totale du pool | Unités totales | Prix de l'unité automatique (NAV) | Ce que le classeur enregistre automatiquement |
| --- | --- | --- | --- | --- |
| **1. L'investisseur A démarre le pool avec $100,000** | $100,000 | 100,000 | **$1.000** | Émet **100,000 unités** à l'investisseur A à $1.000 (propriété 100 %) |
| **2. Le portefeuille croît de +30 % sur le marché** | $130,000 | 100,000 | **$1.300** | Les unités restent à 100,000 ; le prix de l'unité monte à **$1.300** (investisseur A = **$130,000**) |
| **3. L'investisseur B rejoint avec $65,000** | $195,000 | 150,000 | **$1.300** | L'investisseur B achète **50,000 unités** à $1.300 (part de 33,33 % ; l'investisseur A conserve **$130,000** intact) |
| **4. Le marché baisse de -15 % le mois suivant** | $165,750 | 150,000 | **$1.105** | Le prix de l'unité passe à **$1.105** (A = **$110,500** ; B = **$55,250**—exactement -15 % chacun) |
| **5. L'investisseur A rachète 50,000 unités en espèces** | $110,250 | 100,000 | **$1.105** | L'investisseur A retire **$55,250 en espèces** (`50,000 * $1.105`) ; le pool restant se rééquilibre en 50/50 |

---

## Pour qui ce classeur Édition de Base est-il conçu

Conçu comme une boîte à outils Excel claire et fonctionnelle pour les opérateurs qui souhaitent une comptabilité par unités fiable sans payer pour des suites de fonds d'entreprise gonflées :

| Votre rôle | Comment ce modèle résout votre flux de travail hebdomadaire et mensuel |
| --- | --- |
| **Organisateurs de pools entre amis et en famille** *(comptes d'actions / ETF / crypto partagés)* | Mettez du capital en commun avec vos proches ou amis sans conversations d'argent gênantes. Collez les dépôts et les soldes de courtier pour partager des mises à jour de solde parfaitement claires en 1 minute. |
| **Trésoriers de clubs d'investissement** *(comptabilité du club et registre des membres)* | Suivez les cotisations mensuelles inégales, les versements manqués, les compléments et les rachats complets ou partiels de membres sans aucun glissement de formules. |
| **Responsables de petits syndicats et SPV** *(clôtures successives et cap table)* | Intégrez des partenaires arrivés tardivement sur plusieurs dates de clôture tout en protégeant automatiquement les premiers bailleurs de la dilution de valorisation. |
| **Partenaires de co-investissement et de JV** *(suivi de compte de capital partagé)* | Suivez les apports de capital inégaux et les prélèvements partiels de profits entre associés dans un registre privé, hors ligne et prêt pour le CPA. |
| **Groupes de trading et managers émergents** *(registre NAV fantôme hors ligne)* | Suivez les apports de marge et les retraits à la valeur de marché parallèlement aux relevés Interactive Brokers, Schwab ou des bourses—en évitant $10,000+/an de SaaS d'administration de fonds. |

---

## Comparaison : tableurs DIY vs. SaaS de fonds cloud vs. ce classeur Excel local

| Facteur de décision | Feuille de pourcentages / `XIRR` DIY | SaaS d'administration de fonds cloud | Classeur Excel de comptabilisation par unités du fonds (cet outil) |
| --- | --- | --- | --- |
| **Maintenance des formules** | Modifications manuelles des colonnes et glissement de cellules (risque élevé de `#REF!`) | Formulaires Web rigides et long onboarding | **Flux de travail copier-coller fixe** ; les formules dynamiques se mettent à jour automatiquement |
| **Équité du partage des profits** | Le pourcentage plat dilue les premiers investisseurs lors des dépôts tardifs | Comptabilisation par unités NAV institutionnelle | **Comptabilisation par unités NAV institutionnelle** (anti-dilution 100 %) |
| **Modèle de tarification** | « Gratuit » au départ, mais coûteux en fuites de profit et corrections CPA | **$3,000 – $15,000+ / an** récurrent | **Achat unique peu coûteux** + **garantie de remboursement 30 jours** |
| **Confidentialité des données** | Locale, mais fragile et difficile à auditer | Le patrimoine des partenaires stocké sur des clouds tiers | **Excel local hors ligne 100 %** ; les données ne quittent jamais votre ordinateur |
| **Calculs de rachat** | Des heures de reconstruction d'onglets historiques | Verrouillé derrière un abonnement mensuel | **Valeur de rachat instantanée à la valeur de marché** sur le tableau de bord en direct |

---

## Problèmes résolus en un coup d'œil

| Problème courant de comptabilité de pool | Solution intégrée au classeur Excel |
| --- | --- |
| **Dilution injuste des profits lors de dépôts tardifs** | **Émission d'unités automatisée :** convertit le nouveau capital en unités au NAV en direct du jour—verrouille automatiquement les gains antérieurs. |
| **Formules qui se brisent lors de l'ajout de lignes** | **Tableaux dynamiques sans glissement :** collez de nouvelles lignes de transaction ; les totaux, les prix des parts et les cap tables des partenaires s'étendent automatiquement. |
| **Deviner le montant équitable du rachat d'un membre** | **Tarification du remboursement instantanée :** saisissez un montant de retrait en dollars ou un nombre d'unités pour calculer le paiement exact et le pourcentage de propriété mis à jour. |
| **Soucis de confidentialité cloud et fatigue du SaaS** | **Architecture `.xlsx` hors ligne 100 % :** fonctionne localement sur votre disque dur, sans téléversement cloud ni factures récurrentes. |
| **Passations stressantes avec le CPA et la période fiscale** | **Piste d'audit chronologique :** journal propre de chaque date de valorisation, dépôt et retrait avec contrôles de rapprochement intégrés. |

---

## Démarrage rapide : analysez votre pool d'investissement en 5 étapes

Même si vous n'avez jamais fait de comptabilité de fonds, le classeur verrouille l'intégralité du flux de travail en cinq étapes simples :

1. **Tester la logique en ligne (facultatif)**
   Essayez des dépôts et des rachats d'exemple dans le [simulateur Web interactif gratuit](https://hyvoid.github.io/investment-pool-nav-excel-template/) pour voir la comptabilisation par unités NAV en action.
2. **Saisir la configuration du pool et les noms des partenaires**
   Ouvrez le fichier `.xlsx` téléchargé dans Microsoft Excel, ajoutez les noms de vos partenaires, choisissez votre devise et définissez votre prix de l'unité de départ (par ex. `$1.00`).
3. **Copier et coller les dépôts (zéro glissement de formules)**
   Collez pour chaque dépôt la date, le nom du partenaire, le montant en dollars et la valeur de marché totale du pool juste avant le dépôt. La feuille émet automatiquement les unités exactes au NAV en direct du jour.
4. **Coller les soldes périodiques du portefeuille pour suivre le P&L en direct**
   Chaque fois que vous vérifiez votre solde de courtier ou bancaire (chaque semaine, chaque mois ou avant un transfert d'espèces), saisissez la valeur totale du compte. Le solde en dollars, le P&L net et le pourcentage de propriété de chaque partenaire se mettent à jour immédiatement.

   <img width="1198" height="790" alt="Registre automatisé d'un pool d'investissement affichant les dépôts chronologiques, les valorisations de marché et les mises à jour de propriété des partenaires" src="https://github.com/user-attachments/assets/c94542ca-18ff-4b0b-ae54-1c5eb4c1defb" />

5. **Traiter les retraits partiels ou les rachats complets en quelques secondes**
   Enregistrez une ligne de retrait lorsqu'un membre rachète sa part. Le classeur valorise automatiquement les unités rachetées au NAV du jour et rééquilibre les pourcentages des partenaires restants.

---

## Obtenir le classeur Excel complet (achat unique · garantie 30 jours)

Cessez de déboguer des tableurs de pourcentages fragiles ou de payer trop cher pour un logiciel cloud récurrent. Verrouillez dès aujourd'hui la comptabilité de votre capital partagé dans un système Excel propre, permanent et hors ligne :

* **Automatisation copier-coller instantanée :** zéro macro, zéro glissement de formules, prêt à l'emploi en 1 minute.
* **Confidentialité locale 100 % et réutilisation à vie :** enregistrez sur votre propre machine et réutilisez pour un nombre illimité de pools avec un seul paiement unique.
* **Garantie de remboursement sans risque de 30 jours :** essayez le classeur avec les chiffres réels de votre pool pendant 30 jours—s'il ne vous épargne pas des heures de maux de tête comptables, demandez un remboursement intégral sans la moindre difficulté.

👉 [**Obtenir le classeur Excel complet de comptabilisation par unités du fonds et de NAV du pool d'investissement →**](https://www.theseusworkshop.com/l/FundUnitizationDashboad?utm_source=github&utm_medium=github_readme&utm_campaign=core_paid&utm_content=readme_bottom_cta)

> **Nouveau chez Theseus Workshop et vous voulez d'abord tester gratuitement notre savoir-faire Excel ?** Prenez notre [**modèle Excel de prévision de trésorerie glissante sur 16 semaines**](https://github.com/HyVoid/rolling-cashflow-forecast) gratuit / Pay-What-You-Want pour découvrir notre style de conception sans macros en toute sécurité.

---

## Périmètre technique et limites de l'Édition de Base

Nous créons des outils honnêtes et ciblés pour que vous sachiez exactement ce que couvre cette **Édition de Base**—et où commence la personnalisation d'entreprise :

* **Configuration Excel requise :** conçu pour **Microsoft Excel Desktop (Microsoft 365 ou Excel 2021+, Windows et macOS)** avec des formules de tableau dynamique natives (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`) et **zéro macro VBA**. *(Non compatible avec Excel 2016/2019, Google Sheets ou Apple Numbers pour l'exécution de formules en direct.)*
* **Périmètre comptable principal :** conçu pour une comptabilisation par unités NAV propre et pondérée dans le temps pour les souscriptions, les remboursements et le P&L à la valeur de marché. Les cascades de frais institutionnelles complexes (carried interest GP/LP, taux de rendement minimal, high-water marks), les calendriers illiquides de side-pocket et la couverture de change multidevise sont volontairement exclus de cette édition de base pour garder le flux de travail rapide et accessible aux débutants.
* **Taille de pool recommandée :** optimisé d'emblée pour **3 à 20 participants actifs** enregistrant des flux de trésorerie et des valorisations chaque semaine ou chaque mois.
* **Saisie manuelle de valorisation hors ligne :** les valeurs de marché du portefeuille sont collées manuellement juste avant les dépôts/retraits afin de garder votre compte à 100 % hors ligne et sans aucune dépendance aux API de courtier.
* **Outil opérationnel (et non un conseil fiscal ou juridique) :** fournit un registre d'unités et un journal de flux de trésorerie prêts pour l'audit ; consultez un CPA agréé ou un conseiller fiscal pour les déclarations fiscales formelles des partenariats (par ex. IRS Schedule K-1 ou IRC Section 704(b)).

---

## Questions, demandes de fonctionnalités et assistance

Besoin d'aide pour adapter ce classeur à votre pool, ou souhaitez-vous demander une fonctionnalité avancée (comme les frais de gestion ou les cascades de carried interest) pour une future édition Pro ?

* **Questions et aide à l'utilisation :** [Poser une question dans les discussions de la communauté](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
* **Demandes de fonctionnalités et d'édition Pro :** [Soumettre une demande de scénario](https://github.com/HyVoid/investment-pool-nav-excel-template/issues/new?template=feature-pro-request.yml) ou [partager une idée dans les discussions](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
* **Signaler un bug technique :** [Ouvrir le formulaire de signalement de bug](https://github.com/HyVoid/investment-pool-nav-excel-template/issues/new?template=bug-report.yml)
* **Mises à jour du produit :** [Suivre les notes de version et les améliorations](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Rappel de confidentialité : ne publiez jamais de vrais noms d'investisseurs, de coordonnées bancaires, de relevés de courtier, de documents fiscaux ou de données de portefeuille en direct dans les issues ou discussions publiques de GitHub. Utilisez uniquement des ID de partenaires fictifs et des montants synthétiques. Pour les démos dans le navigateur, vérifiez les détails d'implémentation avant de saisir des données réelles—en cas de doute, testez avec des chiffres synthétiques.*

---

## Découvrez d'autres boîtes à outils décisionnelles prêtes à l'emploi

Ce classeur fait partie de la **Theseus Workshop Business Decision Toolbox**—une suite de modèles Microsoft Excel prêts à l'emploi conçus pour les opérateurs, les investisseurs et les équipes allégées.

### Commencer gratuitement (aimant à prospects — Pay What You Want)

* [**rolling-cashflow-forecast**](https://github.com/HyVoid/rolling-cashflow-forecast) *(gratuit / Pay What You Want)* — *Aurons-nous assez d'espèces à la banque dans 6 à 12 semaines ?* Prévision de trésorerie glissante sur 16 semaines selon la méthode directe, avec suivi des bons de commande ouverts et alertes de manque de trésorerie.

### Immobilier, prêt et capital partagé

* [**family-loan-tracker-excel**](https://github.com/HyVoid/family-loan-tracker-excel) — *Combien est réellement dû aujourd'hui après des années de transferts et d'intérêts courus ?* Rapprochez les transferts de fonds à long terme et les intérêts courus en un solde actuel clair.
* [**Multifamily-Value-Add-Acquisition-Model**](https://github.com/HyVoid/Multifamily-Value-Add-Acquisition-Model) — *Cette acquisition immobilière crée-t-elle encore de la valeur après rénovation et hypothèses d'exploitation ?* Évaluez les rendements de l'immobilier collectif selon le financement de la rénovation et les scénarios d'exploitation.
* [**Real-Estate-Valuation-all-in-one-calculator**](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator) — *Combien vaut un bien selon différentes méthodes de valorisation ?* Calculez la valeur d'un bien selon plusieurs méthodes avec modélisation fiscale et des dépenses d'investissement.
* [**real-estate-development-feasibility-excel**](https://github.com/HyVoid/real-estate-development-feasibility-excel) — *À quel prix d'acquisition maximal du terrain ce projet de développement devient-il finançable ?* Filtrez les comparables de terrains, estimez les coûts de construction et calculez les seuils de profit sur coût.
* [**RTL_Loan_Sizer_Pricer**](https://github.com/HyVoid/RTL_Loan_Sizer_Pricer) — *Quelle structure de financement est soutenable selon différents scénarios d'emprunteur et de garantie ?* Comparez les scénarios de prêt avec des hypothèses de financement ajustées au risque.

### Finance de base, budgétisation et opérations multi-entités

* [**Personal-Business-Dual-Track-Budget-Manager**](https://github.com/HyVoid/Personal-Business-Dual-Track-Budget-Manager) — *Où l'argent personnel et professionnel est-il mélangé ou mal affecté ?* Séparez les flux de trésorerie personnels et professionnels en pistes budgétaires suivies indépendamment.
* [**3-statement-financial-model-excel**](https://github.com/HyVoid/3-statement-financial-model-excel) — *À quoi ressembleront nos états financiers selon différents scénarios d'exploitation et de financement ?* Reliez les produits, les charges, le fonds de roulement et la dette dans un modèle intégré à trois états.
* [**multi-entity-expense-allocation**](https://github.com/HyVoid/multi-entity-expense-allocation) — *Les coûts partagés sont-ils répartis équitablement entre les entités ?* Distribuez les factures des fournisseurs entre les entités juridiques et les actifs d'exploitation à l'aide de règles d'allocation configurables.
* [**assisted-living-cost-allocation-excel**](https://github.com/HyVoid/assisted-living-cost-allocation-excel) — *Quelle part de la marge déclarée de chaque bâtiment est réelle et quelle part provient de l'allocation des coûts de la société ?* Répartissez les dépenses partagées entre les unités d'exploitation tout en rapprochant les totaux de l'entreprise.
* [**saas-finance-mrr-burn-rate-excel**](https://github.com/HyVoid/saas-finance-mrr-burn-rate-excel) — *Pouvons-nous assumer les embauches, le marketing et les engagements fournisseurs de cette semaine sans manquer de trésorerie ?* Suivez le rythme de consommation hebdomadaire, l'écart de la cascade MRR/ARR, la rétention et la paie.
* [**startup-financial-model-excel**](https://github.com/HyVoid/startup-financial-model-excel) — *Notre plan de croissance manquera-t-il de trésorerie avant que la monétisation des cohortes ne suive ?* Prévoyez la consommation de trésorerie sur plusieurs années, la piste, l'économie unitaire et la dilution liée aux levées de fonds.

### Inventaire, grossiste et commerce international

* [**b2b-pricing-landed-cost-excel-model**](https://github.com/HyVoid/b2b-pricing-landed-cost-excel-model) — *Quels prix de gros et segments de clientèle préservent réellement la marge une fois le fret, les droits, les conditions de paiement et le change entièrement pris en compte ?* Calculez les coûts rendus au niveau SKU et les cascades de prix de la marge nette.
* [**landed-cost-calculator-retail-deduction-excel**](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel) — *Quelle est la vraie marge nette de chaque SKU une fois les coûts rendus réels et les déductions des détaillants pris en compte ?* Rapprochez les coûts rendus estimés du bon de commande du fret, des droits, du change et des déductions des détaillants réels.
* [**Multi-Currency-Trade-Financial-Analyzer**](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer) — *Quels flux commerciaux sont réellement rentables après les effets de change ?* Mesurez la rentabilité du commerce multidevise à travers les opérations transfrontalières.
* [**freight-forwarder-job-costing-excel**](https://github.com/HyVoid/freight-forwarder-job-costing-excel) — *Quelles expéditions sont réellement rentables après tous les coûts, frais et conversions de devises ?* Rapprochez les produits, le coût des marchandises vendues, les frais bancaires et les coûts de conteneur sur les transactions à devises mixtes.
* [**cross-entity-logistics-console**](https://github.com/HyVoid/cross-entity-logistics-console) — *Quels conteneurs et clients sont réellement rentables à travers les opérations douanières et de flotte ?* Consolidez les données de dédouanement et d'exécution de la flotte en une seule vue de rentabilité.

### Commerce électronique et opérations de vente au détail

* [**shopify-cash-flow-forecast-excel-toolkit**](https://github.com/HyVoid/shopify-cash-flow-forecast-excel-toolkit) — *Quels engagements opérationnels créeront un problème de trésorerie au cours des douze prochaines semaines ?* Reliez les ventes Shopify, les transactions bancaires, les dépenses publicitaires et les achats d'inventaire dans un même cadre.
* [**shopify-pnl-reconciliation-excel**](https://github.com/HyVoid/shopify-pnl-reconciliation-excel) — *Chaque boutique Shopify est-elle réellement rentable une fois les coûts réels par SKU, les dépenses partagées et les frais bancaires rapprochés ?* Transformez les exports multi-boutiques et les relevés bancaires en un compte de résultat mensuel fiable.
* [**ecommerce-profit-calculator-excel**](https://github.com/HyVoid/ecommerce-profit-calculator-excel) — *Quelles commandes sont réellement rentables après tous les coûts cachés et où l'argent fuit-il ?* Rapprochez les paiements, l'expédition, les frais de paiement et les commissions des places de marché sur tous les canaux.
* [**amazon-wbr-sqp-analytics-template**](https://github.com/HyVoid/amazon-wbr-sqp-analytics-template) — *Qu'a-t-il réellement changé dans l'activité durant cette période et quels produits ou mots-clés l'ont entraîné ?* Transformez les exports SQP d'Amazon Seller Central et de Sellerboard en revues de direction.
* [**Revenue-Management-Decision-Engine**](https://github.com/HyVoid/Revenue-Management-Decision-Engine) — *Assez d'informations pertinentes ont-elles changé pour justifier un ajustement des prix ?* Gouvernez les recommandations de prix grâce à des garde-fous qui empêchent une volatilité inutile des revenus.

### Fabrication, calcul du coût des travaux et opérations de services

* [**food-manufacturing-cost-calculator-excel**](https://github.com/HyVoid/food-manufacturing-cost-calculator-excel) — *Quels produits sont réellement rentables après l'allocation de tous les coûts de fabrication ?* Allouez la main-d'œuvre d'usine, les services publics, les frais généraux et les matériaux à chaque SKU.
* [**custom-label-pricing-calculator**](https://github.com/HyVoid/custom-label-pricing-calculator) — *Combien facturer pour une commande d'étiquettes personnalisées à chaque palier de quantité ?* Modélisez les coûts au pouce carré du support, les frais de configuration et les paliers de remise selon la quantité.
* [**construction-job-costing-excel-template**](https://github.com/HyVoid/construction-job-costing-excel-template) — *Quels projets et clients d'entrepreneurs sont réellement rentables après tous les coûts de travaux ?* Reliez l'estimation des prospects, l'exécution des travaux et le suivi des coûts réels dans un seul classeur.
* [**uk-residential-costing-software**](https://github.com/HyVoid/uk-residential-costing-software) — *Ce projet de construction atteindra-t-il sa marge cible une fois la logistique de chantier, le gaspillage et les changements de tarifs des corps de métier inclus ?* Séparez les quantités physiques des tarifs volatils des métiers et répercutez les majorations dans les devis clients.
* [**Flora-Pastry-Coffee-Shop-Operating-Control-System**](https://github.com/HyVoid/Flora-Pastry-Coffee-Shop-Operating-Control-System) — *Le commerce est-il réellement rentable après tous les coûts d'ingrédients, de main-d'œuvre et d'exploitation ?* Reliez le calcul des recettes, les ventes, la consommation d'inventaire et les dépenses d'exploitation.
* [**travel-agency-accounting-excel-template**](https://github.com/HyVoid/travel-agency-accounting-excel-template) — *Quelles réservations de voyages génèrent réellement un profit net et un flux de trésorerie positif ?* Suivez les coûts par réservation, les marges brutes, le règlement des créances et dettes et le flux de trésorerie multidevise.

---

## À propos de Theseus Workshop

**Utilité pure. Aucun remplissage.** Chez **Theseus Workshop**, nous concevons des boîtes à outils décisionnelles Microsoft Excel prêtes à l'emploi pour les fondateurs, les petits fonds et les opérateurs de terrain qui souhaitent une clarté de niveau institutionnel sans abonnements SaaS d'entreprise.

Chaque classeur utilise des **formules Excel natives entièrement transparentes à 100 %** (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`) avec **zéro macro VBA et zéro risque de confidentialité cloud**—vous pouvez donc coller vos chiffres localement et prendre des décisions sereines en quelques minutes.

🏢 **[Découvrir toute la collection Theseus Workshop →](https://www.theseusworkshop.com)**

---

## Licence

Distribué sous la [licence open source MIT](https://opensource.org/licenses/MIT).
