[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Modèle Excel de pool d'investissement, calculateur de répartition des profits et tableur de comptabilisation par unités et de NAV de fonds

<img width="1079" height="790" alt="Investment Pool Excel Template and Fund Unitization NAV Dashboard showing live share price, partner ownership percentages, and buyout balances" src="https://github.com/user-attachments/assets/38949e33-2c8f-4f28-b36a-a3edd5c3ed4a" />

<div align="center">

![License](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-Microsoft%20Excel%20365%20%7C%202021%2B-217346)
![Engine](https://img.shields.io/badge/formulas-100%25%20Native%20%7C%20Zero%20Macros-informational)
![Privacy](https://img.shields.io/badge/privacy-100%25%20Local%20Offline-critical)
![Guarantee](https://img.shields.io/badge/guarantee-30--Day%20Money--Back-success)

**Répartissez équitablement les profits d'investissement partagés — même lorsque les associés déposent ou retirent des fonds à des dates différentes.**

Un suivi de pool d'investissement Microsoft Excel prêt à l'emploi, un calculateur de répartition des profits de portefeuille partagé et un classeur automatisé de comptabilisation par unités de la valeur nette d'actif (NAV). Conçu pour les fonds entre amis et en famille, les clubs d'investissement, les syndicats immobiliers et les groupes de trading qui souhaitent une précision institutionnelle avec un **achat unique**, une **confidentialité des données 100 % hors ligne** et **zéro frais SaaS mensuels**.

[**Obtenez le classeur Excel complet (achat unique · garantie 30 jours) →**](https://www.theseusworkshop.com/l/FundUnitizationDashboad?utm_source=github&utm_medium=github_readme&utm_campaign=core_paid&utm_content=readme_hero_cta)

[Essayez le simulateur interactif gratuit dans le navigateur](https://hyvoid.github.io/investment-pool-nav-excel-template/) · [Aperçu du tableur dans Google Sheets](https://docs.google.com/spreadsheets/d/1AxRMltjSOJdG32hhfZTYx5cGpA0_ny-G/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)

</div>

---

## Pourquoi utiliser ce classeur ? (les maths de fonds institutionnelles en 1 minute dans Excel)

Si vous mettez de l'argent en commun avec des amis, la famille, des membres d'un club ou des co-investisseurs, vous n'avez pas besoin d'une plateforme de fonds cloud à $5,000/an — vous avez seulement besoin d'une réponse transparente et incontestable à une question, chaque fois que quelqu'un ajoute ou retire des liquidités : **« Combien vaut exactement la part de chaque associé aujourd'hui ? »**

Le **classeur de comptabilisation par unités et de comptabilité NAV de fonds** transforme la tarification des parts de fonds mutuels en un flux de travail Microsoft Excel fixe et répétable. Collez simplement vos lignes de dépôt, de retrait et de solde de courtage — et le tableur calcule automatiquement la **valeur nette d'actif (NAV) par unité**, verrouille les profits des premiers investisseurs, empêche la dilution injuste et met à jour la valeur de rachat exacte de chacun avec **zéro glissement de formule**.

* **Flux de travail copier-coller prêt à l'emploi :** construit avec les formules dynamiques natives modernes d'Excel — collez de nouvelles lignes et voyez les prix des parts, les nombres d'unités et les pourcentages de détention se mettre à jour automatiquement.
* **Confidentialité 100 % locale et hors ligne (zéro macro) :** les noms sensibles des associés, les soldes et l'historique des transactions restent strictement sur votre propre ordinateur — jamais téléversés vers des serveurs cloud tiers.
* **Achat unique contre SaaS récurrent :** payez une fois et réutilisez sur un nombre illimité de pools et d'années, avec une **garantie de remboursement de 30 jours sans conditions**.

---

## Essayez avant d'acheter (démo en direct gratuite et aperçu du tableur)

Vérifiez les calculs et inspectez la mise en page du classeur sans risque avant d'acheter le fichier `.xlsx` complet hors ligne :

* **Simulateur web interactif gratuit :** testez les dépôts échelonnés, les gains/pertes de marché et les rachats partiels de membres directement dans votre navigateur : [**Lancer le calculateur interactif de pool d'investissement et de NAV**](https://hyvoid.github.io/investment-pool-nav-excel-template/) *(Miroir : [démo web de gestion des flux de trésorerie](https://hyvoid.github.io/Fund-Unitization-NAV-Excel-tool-for-cashflow-management/))*
* **Aperçu du tableur en lecture seule :** explorez les onglets, la structure et la table de capitalisation : [**Voir l'aperçu du tableur sur Google Sheets**](https://docs.google.com/spreadsheets/d/1AxRMltjSOJdG32hhfZTYx5cGpA0_ny-G/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)

> **Note de compatibilité :** l'aperçu Google Sheets est destiné à une inspection visuelle uniquement et peut afficher des avertissements `#NAME?` en raison des formules de tableaux dynamiques propres à Excel (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`). Le classeur `.xlsx` téléchargeable est conçu pour **Microsoft Excel Desktop (Microsoft 365 / Excel 2021+, Windows et Mac)** où toutes les formules s'exécutent automatiquement sans aucune macro.

---

## Le problème : pourquoi les tableurs artisanaux à pourcentages vous coûtent silencieusement de l'argent

Lorsque les organisateurs mettent initialement de l'argent en commun pour des actions, de la crypto, de l'immobilier ou des transactions privées, ils suivent généralement la détention avec un simple pourcentage de trésorerie apportée (`Your Cash / Total Cash`). Dès que le portefeuille monte ou baisse et que quelqu'un ajoute ou retire de l'argent en cours d'année, les pourcentages plats s'effondrent — créant des transferts financiers silencieux entre associés.

**Le flux de travail défaillant du pourcentage artisanal (risque élevé de litige et d'audit) :**

```text
New partner deposits cash mid-year after the portfolio already grew +30%
-> Organizer manually rewrites ownership % formulas in Excel
-> Early investors' prior profits accidentally get diluted by the late deposit
-> Cell references break (#REF! / #VALUE!) when dragging formulas down
-> Partner dispute erupts when someone asks to cash out
```

**Le flux de travail automatisé de comptabilisation par unités NAV (clarté en 1 minute par copier-coller) :**

```text
Paste deposit, withdrawal, and current portfolio balance into the ledger
-> Pre-built formulas automatically calculate today's Share Price (NAV per Unit)
-> Early investors' gains stay 100% locked inside the higher share price
-> New deposits buy units at today's live price—exact buyout balances update instantly
```

### Trois pièges cachés dans les tableurs de pool manuels

1. **Piège 1 : offrir les profits précoces sur les dépôts tardifs (fuite de 10 % à 40 %)**
   Supposons que vous investissiez **$100,000** et que vous fassiez croître le pool à **$130,000** (+$30,000 de profit). Un ami rejoint ensuite avec **$65,000**, portant la valeur totale à **$195,000**. Avec une répartition à pourcentage plat (`$65,000 / $195,000 = 33.33%`), si vous répartissez les profits selon le ratio de trésorerie apportée, **vous cédez silencieusement jusqu'à $10,000 de votre profit antérieur à l'entrée au nouvel entrant**.
2. **Piège 2 : la pénalité de subvention des pertes lors des replis de marché**
   Supposons qu'un pool de $100,000 chute de 20 % à **$80,000**, et qu'un nouvel associé ajoute **$40,000** pour acheter au creux (valeur totale **$120,000**). La division par la trésorerie historique totale (`$40,000 / $140,000 = 28.57%`) évalue le compte du nouvel associé à seulement **$34,285** (`28.57% x $120,000`) — une **perte instantanée de $5,715 dès le jour 1** causée uniquement par un mauvais calcul de tableur.
3. **Piège 3 : bricolages fragiles avec `XIRR` et coûteuses corrections de saison fiscale**
   La fonction `XIRR` d'Excel ne renvoie qu'un rendement annualisé en pourcentage — elle ne peut pas calculer le **paiement de liquidation exact en dollars de chaque associé aujourd'hui** ni rapprocher votre solde de courtage. Reconstituer des onglets mensuels cassés à la saison fiscale coûte couramment **$2,500+ d'honoraires externes de CPA**, tandis que les logiciels de fonds cloud coûtent **$3,000–$15,000/an** et exposent la fortune privée des associés à des serveurs tiers.

---

## Comment fonctionne la « comptabilisation par unités à la manière des fonds mutuels » (explication en langage simple)

Ce modèle applique exactement la méthode de **valeur nette d'actif (NAV) par unités** utilisée par les ETF Vanguard, les fonds mutuels Fidelity et les fonds privés réglementés (conforme à [FASB ASC 946](https://www.fasb.org), aux [principes d'évaluation de l'IOSCO](https://www.iosco.org) et aux [normes des véhicules collectifs du CFA Institute](https://www.cfainstitute.org)) — automatisée pour que vous ne fassiez jamais le calcul à la main :

```text
1. Share Price (NAV)   = Total Pool Market Value / Total Units Already Issued
2. New Units Issued    = New Cash Deposited / Current Share Price (NAV)
3. Partner Cash Value  = Partner's Units Held * Current Share Price (NAV)
4. True Ownership %    = Partner's Units Held / Total Pool Units
```

### Exemple détaillé : voyez comment les partages équitables et les rachats se calculent automatiquement

| Événement que vous collez dans Excel | Valeur totale du pool | Total des unités | Prix de la part auto-calculé (NAV) | Ce que le classeur enregistre automatiquement |
| --- | --- | --- | --- | --- |
| **1. L'investisseur A démarre le pool avec $100,000** | $100,000 | 100,000 | **$1.000** | Émet **100,000 unités** à l'investisseur A à $1.000 (100 % de détention) |
| **2. Le portefeuille gagne +30 % sur le marché** | $130,000 | 100,000 | **$1.300** | Les unités restent à 100,000 ; le prix de la part monte à **$1.300** (investisseur A = **$130,000**) |
| **3. L'investisseur B rejoint avec $65,000** | $195,000 | 150,000 | **$1.300** | L'investisseur B achète **50,000 unités** à $1.300 (part de 33.33 % ; l'investisseur A conserve **$130,000** intacts) |
| **4. Le marché baisse de -15 % le mois suivant** | $165,750 | 150,000 | **$1.105** | Le prix de la part descend à **$1.105** (A = **$110,500** ; B = **$55,250** — exactement -15 % chacun) |
| **5. L'investisseur A rachète 50,000 unités** | $110,250 | 100,000 | **$1.105** | L'investisseur A retire **$55,250 en espèces** (`50,000 * $1.105`) ; le pool restant se rééquilibre à 50/50 |

---

## À qui s'adresse ce classeur Édition de base

Conçu comme une boîte à outils Excel simple et axée sur les fonctions essentielles, pour les opérateurs qui souhaitent une comptabilisation par unités fiable sans payer pour des suites de gestion de fonds enterprise gonflées :

| Votre rôle | Comment ce modèle simplifie votre flux de travail hebdomadaire et mensuel |
| --- | --- |
| **Organisateurs de pools entre amis et en famille** *(comptes partagés d'actions / ETF / crypto)* | Mettez en commun du capital avec des proches ou des amis sans conversations d'argent gênantes. Collez les dépôts et les soldes de courtage pour partager des mises à jour de solde parfaitement claires en 1 minute. |
| **Trésoriers de clubs d'investissement** *(comptabilité du club et registre des membres)* | Suivez les cotisations mensuelles inégales, les versements manqués, les compléments et les rachats complets ou partiels de membres sans aucun glissement de formule. |
| **Responsables de petits syndicats et SPV** *(clôtures successives et table de capitalisation)* | Intégrez des partenaires tardifs sur plusieurs dates de clôture tout en protégeant automatiquement les premiers bailleurs de la dilution de valorisation. |
| **Associés en co-investissement et en joint-venture** *(suivi de compte de capital partagé)* | Suivez les apports de capital inégaux et les prélèvements partiels de profits entre partenaires dans un registre privé, hors ligne et prêt pour le CPA. |
| **Groupes de trading et gérants émergents** *(registre NAV fantôme hors ligne)* | Suivez les apports sur marge et les retraits valorisés au marché en parallèle des relevés Interactive Brokers, Schwab ou des exchanges — en évitant les $10,000+/an de SaaS d'administration de fonds. |

---

## Comparaison : tableurs artisanaux contre SaaS de fonds cloud contre ce classeur Excel local

| Critère de décision | Tableur artisanal à pourcentages / `XIRR` | SaaS d'administration de fonds cloud | Classeur Excel de comptabilisation par unités de fonds (cet outil) |
| --- | --- | --- | --- |
| **Maintenance des formules** | Édition manuelle des colonnes et glissement de cellules (risque élevé `#REF!`) | Formulaires web rigides et longue prise en main | **Flux de travail copier-coller fixe** ; formules dynamiques à mise à jour automatique |
| **Équité du partage des profits** | Les % plats diluent les premiers investisseurs lors des dépôts tardifs | Comptabilisation par unités NAV institutionnelle | **Comptabilisation par unités NAV institutionnelle** (100 % d'anti-dilution) |
| **Modèle tarifaire** | « Gratuit » au départ, mais coûteux en fuites de profits et corrections CPA | **$3,000 – $15,000+ / an** récurrent | **Achat unique à prix réduit** + **garantie de remboursement de 30 jours** |
| **Confidentialité des données** | Local, mais fragile et difficile à auditer | Fortune des associés stockée sur des clouds tiers | **Excel 100 % local hors ligne** ; les données ne quittent jamais votre ordinateur |
| **Calculs de rachat** | Des heures de reconstitution d'onglets historiques | Verrouillé derrière un abonnement mensuel | **Valeur de rachat instantanée au prix du marché** sur le tableau de bord en direct |

---

## Les points de douleur résolus en un coup d'œil

| Problème courant de comptabilité de pool | Solution intégrée dans le classeur Excel |
| --- | --- |
| **Dilution injuste des profits sur les dépôts tardifs** | **Émission d'unités automatisée :** convertit les nouvelles liquidités en unités à la NAV en direct du jour — verrouille automatiquement les gains antérieurs. |
| **Formules qui cassent lors de l'ajout de lignes** | **Tableaux dynamiques sans glissement :** collez de nouvelles lignes de transaction ; les totaux, les prix des parts et les tables de capitalisation des associés s'étendent automatiquement. |
| **Deviner les paiements équitables de rachat de membres** | **Tarification de rachat instantanée :** saisissez un montant en dollars ou un nombre d'unités à retirer pour calculer le paiement exact et le % de détention mis à jour. |
| **Inquiétudes sur la confidentialité cloud et lassitude du SaaS** | **Architecture `.xlsx` 100 % hors ligne :** s'exécute localement sur votre disque dur, sans téléversement cloud ni factures récurrentes. |
| **Passations stressantes avec le CPA et la saison fiscale** | **Piste d'audit chronologique :** journal propre de chaque date de valorisation, dépôt et retrait, avec contrôles de rapprochement intégrés. |

---

## Démarrage rapide : analysez votre pool d'investissement en 5 étapes

Même si vous n'avez jamais fait de comptabilité de fonds auparavant, le classeur verrouille l'intégralité du flux de travail en cinq étapes simples :

1. **Testez la logique en ligne (facultatif)**
   Essayez des dépôts et des rachats d'exemple dans le [simulateur web interactif gratuit](https://hyvoid.github.io/investment-pool-nav-excel-template/) pour voir la comptabilisation par unités NAV en action.
2. **Saisissez la configuration du pool et les noms des associés**
   Ouvrez le fichier `.xlsx` téléchargé dans Microsoft Excel, ajoutez les noms de vos associés, choisissez votre devise et définissez votre prix de départ par unité (par ex. `$1.00`).
3. **Copiez-collez les dépôts (zéro glissement de formule)**
   Collez chaque date de dépôt, nom de l'associé, montant en dollars et valeur de marché totale du pool juste avant le dépôt. La feuille émet automatiquement les unités exactes à la NAV en direct du jour.
4. **Collez les soldes périodiques du portefeuille pour suivre le compte de résultat en direct**
   Chaque fois que vous consultez votre solde de courtage ou bancaire (chaque semaine, chaque mois ou avant un virement), saisissez la valeur totale du compte. Le solde en dollars de chaque associé, le compte de résultat net et le % de détention se mettent à jour immédiatement.

   <img width="1198" height="790" alt="Automated Investment Pool Ledger showing chronological deposits, market valuations, and partner ownership updates" src="https://github.com/user-attachments/assets/c94542ca-18ff-4b0b-ae54-1c5eb4c1defb" />

5. **Traitez les retraits partiels ou les rachats complets en quelques secondes**
   Enregistrez une ligne de retrait lorsqu'un membre sort. Le classeur valorise automatiquement les unités rachetées à la NAV du jour et rééquilibre les pourcentages des associés restants.

---

## Obtenez le classeur Excel complet (achat unique · garantie 30 jours)

Cessez de déboguer des tableurs à pourcentages fragiles ou de trop payer pour des logiciels cloud récurrents. Verrouillez dès aujourd'hui la comptabilité de votre capital partagé dans un système Excel local propre et permanent :

* **Automatisation instantanée par copier-coller :** zéro macro, zéro glissement de formule, prêt à l'emploi en 1 minute.
* **Confidentialité 100 % locale et réutilisation à vie :** enregistrez sur votre propre machine et réutilisez sur un nombre illimité de pools avec un seul paiement unique.
* **Garantie de remboursement sans risque de 30 jours :** essayez le classeur avec les chiffres réels de votre pool pendant 30 jours — s'il ne vous épargne pas des heures de maux de tête comptables, demandez un remboursement intégral sans aucune formalité.

👉 [**Obtenez le classeur Excel complet de comptabilisation par unités de fonds et de NAV de pool d'investissement →**](https://www.theseusworkshop.com/l/FundUnitizationDashboad?utm_source=github&utm_medium=github_readme&utm_campaign=core_paid&utm_content=readme_bottom_cta)

> **Vous découvrez Theseus Workshop et souhaitez d'abord tester gratuitement notre savoir-faire Excel ?** Procurez-vous notre [**modèle Excel de prévision de trésorerie glissante sur 16 semaines**](https://github.com/HyVoid/rolling-cashflow-forecast) gratuit / au prix de votre choix pour découvrir sans risque notre conception zéro macro.

---

## Périmètre technique et limites de l'Édition de base

Nous construisons des outils honnêtes et ciblés pour que vous sachiez exactement ce que couvre cette **Édition de base** — et où commence la personnalisation enterprise :

* **Version Excel requise :** conçu pour **Microsoft Excel Desktop (Microsoft 365 ou Excel 2021+, Windows et macOS)** avec des formules de tableaux dynamiques natives (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`) et **zéro macro VBA**. *(Non compatible avec Excel 2016/2019, Google Sheets ou Apple Numbers pour l'exécution des formules en direct.)*
* **Périmètre comptable principal :** conçu pour une comptabilisation par unités NAV pondérée dans le temps, propre, couvrant les souscriptions, les rachats et le compte de résultat valorisé au marché. Les cascades de frais institutionnelles complexes (carried interest GP/LP, taux seuils, high-water marks), les calendriers d'illiquidité en side pocket et la couverture de change multi-devises sont volontairement exclus de cette édition de base pour garder un flux de travail rapide et accessible aux débutants.
* **Taille de pool recommandée :** optimisé d'emblée pour **3 à 20 participants actifs** enregistrant des flux de trésorerie et des valorisations hebdomadaires ou mensuelles.
* **Saisie manuelle des valorisations hors ligne :** les valeurs de marché du portefeuille sont collées manuellement juste avant les dépôts/retraits pour garder votre compte 100 % hors ligne, sans aucune dépendance aux API de courtage.
* **Outil opérationnel (ni conseil fiscal ni juridique) :** fournit un registre d'unités et un journal des flux de trésorerie prêts pour l'audit ; consultez un CPA agréé ou un conseiller fiscal pour les déclarations fiscales formelles de partenariat (par ex. Schedule K-1 de l'IRS ou article 704(b) de l'IRC).

---

## Questions, demandes de fonctionnalités et assistance

Besoin d'aide pour adapter ce classeur à votre pool, ou souhaitez-vous demander une fonctionnalité avancée (telles que les frais de gestion ou les cascades de carried interest) pour une future Édition Pro ?

* **Questions et aide à l'utilisation :** [Poser une question dans les discussions communautaires](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
* **Demandes de fonctionnalités et d'Édition Pro :** [Soumettre une demande de scénario](https://github.com/HyVoid/investment-pool-nav-excel-template/issues/new?template=feature-pro-request.yml) ou [partager une idée dans les discussions](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
* **Signaler un bug technique :** [Ouvrir le formulaire de signalement de bug](https://github.com/HyVoid/investment-pool-nav-excel-template/issues/new?template=bug-report.yml)
* **Mises à jour du produit :** [Suivre les notes de version et les améliorations](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Rappel de confidentialité : ne publiez jamais les noms réels des investisseurs, les coordonnées bancaires, les relevés de courtage, les documents fiscaux ou les données de portefeuille en direct dans les issues ou discussions publiques de GitHub. Utilisez uniquement des identifiants de partenaires fictifs et des montants synthétiques. Pour les démos dans le navigateur, vérifiez les détails d'implémentation avant de saisir des données réelles — en cas de doute, testez avec des chiffres synthétiques.*

---

## Découvrez d'autres boîtes à outils décisionnelles prêtes à l'emploi

Ce classeur fait partie de la **boîte à outils décisionnelle Theseus Workshop** — une suite de modèles Microsoft Excel prêts à l'emploi conçus pour les opérateurs, les investisseurs et les équipes allégées.

### Commencez gratuitement (aimant à prospects — payez ce que vous voulez)

* [**rolling-cashflow-forecast**](https://github.com/HyVoid/rolling-cashflow-forecast) *(gratuit / payez ce que vous voulez)* — *Aurons-nous assez de trésorerie en banque dans 6–12 semaines ?* Prévision de trésorerie glissante sur 16 semaines selon la méthode directe, avec suivi des bons de commande ouverts et alertes de manque de liquidités.

### Immobilier, prêts et capital partagé

* [**family-loan-tracker-excel**](https://github.com/HyVoid/family-loan-tracker-excel) — *Que doit-on réellement aujourd'hui après des années de transferts et d'intérêts courus ?* Rapprochez les transferts de fonds à long terme et les intérêts courus pour obtenir un solde actuel clair.
* [**Multifamily-Value-Add-Acquisition-Model**](https://github.com/HyVoid/Multifamily-Value-Add-Acquisition-Model) — *Cette acquisition immobilière crée-t-elle encore de la valeur en fonds propres après les hypothèses de rénovation et d'exploitation ?* Évaluez les rendements de l'immobilier collectif selon le financement de la rénovation et les scénarios d'exploitation.
* [**Real-Estate-Valuation-all-in-one-calculator**](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator) — *Combien vaut un bien selon différentes méthodes d'évaluation ?* Calculez la valeur d'un bien avec plusieurs méthodes, en modélisant la fiscalité et les dépenses d'investissement (CapEx).
* [**real-estate-development-feasibility-excel**](https://github.com/HyVoid/real-estate-development-feasibility-excel) — *À quel prix maximum d'acquisition du terrain ce projet de développement devient-il finançable ?* Filtrez les comparables fonciers, estimez les coûts de construction et calculez les seuils de profit sur coût.
* [**RTL_Loan_Sizer_Pricer**](https://github.com/HyVoid/RTL_Loan_Sizer_Pricer) — *Quelle structure de financement est soutenable selon différents scénarios d'emprunteur et de garantie ?* Comparez les scénarios de prêt à l'aide d'hypothèses de financement ajustées du risque.

### Finance de base, budgétisation et opérations multi-entités

* [**Personal-Business-Dual-Track-Budget-Manager**](https://github.com/HyVoid/Personal-Business-Dual-Track-Budget-Manager) — *Où la trésorerie personnelle et professionnelle est-elle mélangée ou mal allouée ?* Séparez les flux de trésorerie personnels et professionnels en pistes budgétaires suivies indépendamment.
* [**3-statement-financial-model-excel**](https://github.com/HyVoid/3-statement-financial-model-excel) — *À quoi ressembleront nos états financiers selon différents scénarios d'exploitation et de financement ?* Reliez les produits, les charges, le fonds de roulement et la dette dans un modèle intégré à trois états financiers.
* [**multi-entity-expense-allocation**](https://github.com/HyVoid/multi-entity-expense-allocation) — *Les coûts partagés sont-ils répartis équitablement entre les entités ?* Répartissez les factures fournisseurs entre les entités juridiques et les actifs d'exploitation selon des règles d'allocation configurables.
* [**assisted-living-cost-allocation-excel**](https://github.com/HyVoid/assisted-living-cost-allocation-excel) — *Quelle part de la marge déclarée de chaque établissement est réelle plutôt que due à l'allocation des coûts du siège ?* Répartissez les dépenses partagées entre les unités d'exploitation tout en rapprochant les résultats des totaux de l'entreprise.
* [**saas-finance-mrr-burn-rate-excel**](https://github.com/HyVoid/saas-finance-mrr-burn-rate-excel) — *Pouvons-nous honorer les engagements de recrutement, de marketing et fournisseurs de cette semaine sans manquer de trésorerie ?* Suivez le rythme de consommation hebdomadaire, les écarts de cascade MRR/ARR et la masse salariale.
* [**startup-financial-model-excel**](https://github.com/HyVoid/startup-financial-model-excel) — *Notre plan de croissance manquera-t-il de trésorerie avant que la monétisation des cohortes ne rattrape ?* Prévoyez la consommation de trésorerie pluriannuelle, l'autonomie de financement (runway), l'économie unitaire et la dilution des levées de fonds.

### Stocks, commerce de gros et commerce international

* [**b2b-pricing-landed-cost-excel-model**](https://github.com/HyVoid/b2b-pricing-landed-cost-excel-model) — *Quels prix de gros et segments de clients préservent réellement la marge une fois le fret, les droits de douane, les conditions de paiement et le change entièrement coûtés ?* Calculez les coûts rendus par SKU et les cascades de prix à marge nette.
* [**landed-cost-calculator-retail-deduction-excel**](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel) — *Quelle est la véritable marge nette de chaque SKU une fois les coûts rendus réels et les déductions des distributeurs pris en compte ?* Rapprochez les coûts rendus estimés au bon de commande des frais réels de fret, de douane, de change et des déductions des distributeurs.
* [**Multi-Currency-Trade-Financial-Analyzer**](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer) — *Quels flux commerciaux sont réellement rentables après les effets de change ?* Mesurez la rentabilité multi-devises des opérations transfrontalières.
* [**freight-forwarder-job-costing-excel**](https://github.com/HyVoid/freight-forwarder-job-costing-excel) — *Quelles réservations de fret sont réellement rentables après tous les coûts, frais et conversions de devises ?* Rapprochez les produits, le COGS, les frais bancaires et les coûts de conteneur dans des transactions multi-devises.
* [**cross-entity-logistics-console**](https://github.com/HyVoid/cross-entity-logistics-console) — *Quels conteneurs et quels clients sont réellement rentables à travers les opérations douanières et de flotte ?* Consolidez les données de dédouanement et d'exécution de flotte en une vue unique de rentabilité.

### E-commerce et opérations de vente au détail

* [**shopify-cash-flow-forecast-excel-toolkit**](https://github.com/HyVoid/shopify-cash-flow-forecast-excel-toolkit) — *Quels engagements opérationnels créeront un problème de trésorerie dans les douze prochaines semaines ?* Reliez les ventes Shopify, les transactions bancaires, les dépenses publicitaires et les achats de stocks dans un cadre unique.
* [**shopify-pnl-reconciliation-excel**](https://github.com/HyVoid/shopify-pnl-reconciliation-excel) — *Chaque boutique Shopify est-elle réellement rentable une fois les coûts réels par SKU, les dépenses partagées et les frais bancaires rapprochés ?* Transformez les exports multi-boutiques et les relevés bancaires en un compte de résultat mensuel fiable.
* [**ecommerce-profit-calculator-excel**](https://github.com/HyVoid/ecommerce-profit-calculator-excel) — *Quelles commandes sont réellement rentables après tous les coûts cachés et où l'argent s'écoule-t-il ?* Rapprochez les versements, les frais d'expédition, les frais de paiement et les commissions des places de marché tous canaux confondus.
* [**amazon-wbr-sqp-analytics-template**](https://github.com/HyVoid/amazon-wbr-sqp-analytics-template) — *Qu'a réellement changé dans l'activité cette période et quels produits ou mots-clés en sont la cause ?* Transformez les exports SQP d'Amazon Seller Central et de Sellerboard en revues de direction.
* [**Revenue-Management-Decision-Engine**](https://github.com/HyVoid/Revenue-Management-Decision-Engine) — *Assez d'informations significatives ont-elles changé pour justifier un ajustement tarifaire ?* Encadrez les recommandations tarifaires par des garde-fous qui évitent une volatilité inutile des revenus.

### Fabrication, calcul du coût par chantier et opérations de service

* [**food-manufacturing-cost-calculator-excel**](https://github.com/HyVoid/food-manufacturing-cost-calculator-excel) — *Quels produits sont réellement rentables après l'allocation de tous les coûts de fabrication ?* Répartissez la main-d'œuvre d'usine, les services publics, les frais généraux et les matières sur chaque SKU.
* [**custom-label-pricing-calculator**](https://github.com/HyVoid/custom-label-pricing-calculator) — *Combien facturer une commande d'étiquettes personnalisées à chaque palier de quantité ?* Modélisez les coûts du substrat au pouce carré, les frais de préparation et les remises par palier de quantité.
* [**construction-job-costing-excel-template**](https://github.com/HyVoid/construction-job-costing-excel-template) — *Quels projets et quels clients d'entreprise sont réellement rentables après tous les coûts de chantier ?* Reliez l'estimation des affaires, l'exécution des chantiers et le suivi des coûts réels dans un seul classeur.
* [**uk-residential-costing-software**](https://github.com/HyVoid/uk-residential-costing-software) — *Ce projet de construction atteindra-t-il sa marge cible une fois la logistique de chantier, les pertes et les variations des taux des corps de métier incluses ?* Séparez les quantités physiques des taux volatils des corps de métier et répercutez les majorations dans les devis clients.
* [**Flora-Pastry-Coffee-Shop-Operating-Control-System**](https://github.com/HyVoid/Flora-Pastry-Coffee-Shop-Operating-Control-System) — *La boutique est-elle réellement rentable après tous les coûts d'ingrédients, de main-d'œuvre et d'exploitation ?* Reliez le coût des recettes, les ventes, la consommation des stocks et les charges d'exploitation.
* [**travel-agency-accounting-excel-template**](https://github.com/HyVoid/travel-agency-accounting-excel-template) — *Quelles réservations de voyages génèrent réellement un profit net et une trésorerie positive ?* Suivez les coûts par dossier, les marges brutes, le règlement clients/fournisseurs et la trésorerie multi-devises.

---

## À propos de Theseus Workshop

**Utilité pure. Zéro superflu.** Chez **Theseus Workshop**, nous concevons des boîtes à outils décisionnelles Microsoft Excel prêtes à l'emploi pour les fondateurs, les petits fonds et les opérateurs de terrain qui souhaitent une clarté de niveau institutionnel sans abonnements SaaS enterprise.

Chaque classeur utilise des **formules natives Excel 100 % transparentes** (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`) avec **zéro macro VBA et zéro risque de confidentialité cloud** — pour que vous puissiez coller vos chiffres localement et prendre des décisions en toute confiance en quelques minutes.

🏢 **[Découvrez toute la collection Theseus Workshop →](https://www.theseusworkshop.com)**

---

## Licence

Distribué sous la [licence open source MIT](https://opensource.org/licenses/MIT).
