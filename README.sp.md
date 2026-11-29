[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Plantilla de Excel para pools de inversión, calculadora de reparto de beneficios y hoja de cálculo de contabilización por unidades y NAV de fondos

<img width="1079" height="790" alt="Investment Pool Excel Template and Fund Unitization NAV Dashboard showing live share price, partner ownership percentages, and buyout balances" src="https://github.com/user-attachments/assets/38949e33-2c8f-4f28-b36a-a3edd5c3ed4a" />

<div align="center">

![License](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-Microsoft%20Excel%20365%20%7C%202021%2B-217346)
![Engine](https://img.shields.io/badge/formulas-100%25%20Native%20%7C%20Zero%20Macros-informational)
![Privacy](https://img.shields.io/badge/privacy-100%25%20Local%20Offline-critical)
![Guarantee](https://img.shields.io/badge/guarantee-30--Day%20Money--Back-success)

**Reparta las ganancias de la inversión compartida de forma justa, incluso cuando los socios depositan o retiran efectivo en fechas distintas.**

Un rastreador de pools de inversión de Microsoft Excel listo para usar, una calculadora de reparto de beneficios de cartera compartida y un libro de contabilización por unidades del valor de activo neto (NAV) automatizado. Diseñado para fondos de amigos y familiares, clubes de inversión, sindicatos inmobiliarios y grupos de negociación que buscan precisión institucional con una **compra única**, **privacidad de datos 100% sin conexión** y **cero cuotas mensuales de SaaS**.

[**Obtenga el libro de Excel completo (compra única · garantía de 30 días) →**](https://www.theseusworkshop.com/l/FundUnitizationDashboad?utm_source=github&utm_medium=github_readme&utm_campaign=core_paid&utm_content=readme_hero_cta)

[Pruebe el simulador interactivo gratuito en el navegador](https://hyvoid.github.io/investment-pool-nav-excel-template/) · [Vista previa de la hoja de cálculo en Google Sheets](https://docs.google.com/spreadsheets/d/1AxRMltjSOJdG32hhfZTYx5cGpA0_ny-G/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)

</div>

---

## ¿Por qué usar este libro? (matemática de fondos institucional en una rutina de Excel de 1 minuto)

Si reúne dinero con amigos, familiares, miembros de un club o coinversores, no necesita una plataforma de fondos en la nube de $5,000/año: solo necesita una respuesta transparente y a prueba de disputas a una pregunta cada vez que alguien añade o retira efectivo: **"¿Cuánto vale exactamente hoy la participación de cada socio?"**

El **libro de contabilización por unidades y NAV de fondos** convierte la fijación de precios de participaciones de fondos mutuos en un flujo de trabajo fijo y repetible de Microsoft Excel. Simplemente pegue sus filas de depósitos, retiros y saldos de bróker, y la hoja de cálculo calcula automáticamente el **valor de activo neto (NAV) por unidad**, fija las ganancias de los inversores tempranos, evita la dilución injusta y actualiza el valor exacto de liquidación de todos con **cero arrastre de fórmulas**.

* **Flujo de copiar y pegar listo para usar:** construido con fórmulas dinámicas nativas modernas de Excel; pegue nuevas filas y vea cómo se actualizan automáticamente los precios de participación, el recuento de unidades y los porcentajes de propiedad.
* **Privacidad local 100% sin conexión (cero macros):** los nombres, saldos y el historial de transacciones de los socios permanecen estrictamente en su propio ordenador y nunca se suben a servidores de nube de terceros.
* **Compra única frente a SaaS recurrente:** pague una sola vez y reutilice el libro en pools y años ilimitados, respaldado por una **garantía de devolución de 30 días sin preguntas**.

---

## Pruebe antes de comprar (demo en vivo gratuita y vista previa de la hoja de cálculo)

Verifique los cálculos e inspeccione la estructura del libro sin ningún riesgo antes de comprar el archivo `.xlsx` completo sin conexión:

* **Simulador web interactivo gratuito:** pruebe depósitos escalonados, ganancias/pérdidas de mercado y liquidaciones parciales de miembros directamente en su navegador: [**Lanzar la calculadora interactiva de pool de inversión y NAV**](https://hyvoid.github.io/investment-pool-nav-excel-template/) *(Espejo: [Demo web de gestión de flujos de caja](https://hyvoid.github.io/Fund-Unitization-NAV-Excel-tool-for-cashflow-management/))*
* **Vista previa de solo lectura:** explore las pestañas, la estructura y la tabla de capitalización: [**Ver la vista previa de la hoja de cálculo en Google Sheets**](https://docs.google.com/spreadsheets/d/1AxRMltjSOJdG32hhfZTYx5cGpA0_ny-G/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)

> **Nota de compatibilidad:** la vista previa de Google Sheets es solo para inspección visual y puede mostrar advertencias `#NAME?` debido a las fórmulas de matrices dinámicas específicas de Excel (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`). El libro `.xlsx` descargable está diseñado para **Microsoft Excel de escritorio (Microsoft 365 / Excel 2021+, Windows y Mac)**, donde todas las fórmulas se ejecutan automáticamente con cero macros.

---

## El problema: por qué las hojas de cálculo porcentuales caseras le cuestan dinero sin que se dé cuenta

Cuando los organizadores reúnen dinero por primera vez para acciones, cripto, bienes raíces u operaciones privadas, suelen rastrear la propiedad con un simple porcentaje según el efectivo aportado (`Su efectivo / efectivo total`). En el momento en que la cartera sube o baja y alguien añade o retira dinero a mitad de año, los porcentajes fijos se rompen y crean transferencias financieras silenciosas entre socios.

**El flujo de trabajo porcentual casero roto (alto riesgo de disputas y auditoría):**

```text
New partner deposits cash mid-year after the portfolio already grew +30%
-> Organizer manually rewrites ownership % formulas in Excel
-> Early investors' prior profits accidentally get diluted by the late deposit
-> Cell references break (#REF! / #VALUE!) when dragging formulas down
-> Partner dispute erupts when someone asks to cash out
```

**El flujo automatizado de contabilización NAV por unidades (claridad de copiar y pegar en 1 minuto):**

```text
Paste deposit, withdrawal, and current portfolio balance into the ledger
-> Pre-built formulas automatically calculate today's Share Price (NAV per Unit)
-> Early investors' gains stay 100% locked inside the higher share price
-> New deposits buy units at today's live price—exact buyout balances update instantly
```

### Tres trampas ocultas en las hojas de cálculo manuales de pools

1. **Trampa 1: regalar las ganancias tempranas en depósitos tardíos (fuga del 10%–40%)**
   Suponga que invierte **$100,000** y hace crecer el pool hasta **$130,000** (+$30,000 de beneficio). Entonces se une un amigo con **$65,000**, llevando el valor total a **$195,000**. Con un reparto por porcentaje fijo (`$65,000 / $195,000 = 33.33%`), si reparte los beneficios según la proporción de efectivo aportado, **entrega silenciosamente hasta $10,000 de su beneficio previo a la entrada al entrante tardío**.
2. **Trampa 2: la penalización por subvención de pérdidas durante las caídas del mercado**
   Suponga que un pool de $100,000 cae un 20% hasta **$80,000** y un nuevo socio aporta **$40,000** para comprar en el mínimo (valor total **$120,000**). Dividir entre el efectivo histórico total (`$40,000 / $140,000 = 28.57%`) valora la cuenta del nuevo socio en solo **$34,285** (`28.57% x $120,000`): una **pérdida de $5,715 el primer día** causada puramente por una matemática deficiente en la hoja de cálculo.
3. **Trampa 3: trucos frágiles con `XIRR` y costosas limpiezas en temporada fiscal**
   La función `XIRR` de Excel solo devuelve una rentabilidad porcentual anualizada; no puede calcular el **pago exacto de liquidación en dólares de cada socio hoy** ni conciliarlo con su saldo de bróker. Reconstruir pestañas mensuales rotas en época fiscal suele costar **$2,500+ en honorarios externos de limpieza de CPA**, mientras que el software de fondos en la nube cuesta **$3,000–$15,000/año** y expone el patrimonio neto privado de los socios a servidores de terceros.

---

## Cómo funciona la «contabilización por unidades de fondos mutuos» (explicado en lenguaje sencillo)

Esta plantilla aplica el método exacto de **valor de activo neto por unidad (NAV)** que usan los ETF de Vanguard, los fondos mutuos de Fidelity y los fondos privados regulados (alineado con [FASB ASC 946](https://www.fasb.org), los [Principios de Valoración de IOSCO](https://www.iosco.org) y las [Normas de Vehículos de Inversión Colectiva del CFA Institute](https://www.cfainstitute.org)), automatizado para que nunca tenga que hacer los cálculos a mano:

```text
1. Share Price (NAV)   = Total Pool Market Value / Total Units Already Issued
2. New Units Issued    = New Cash Deposited / Current Share Price (NAV)
3. Partner Cash Value  = Partner's Units Held * Current Share Price (NAV)
4. True Ownership %    = Partner's Units Held / Total Pool Units
```

### Ejemplo práctico: vea cómo se calculan automáticamente los repartos justos y las liquidaciones

| Evento que pega en Excel | Valor total del pool | Unidades totales | Precio de participación automático (NAV) | Lo que el libro registra automáticamente |
| --- | --- | --- | --- | --- |
| **1. El inversor A inicia el pool con $100,000** | $100,000 | 100,000 | **$1.000** | Emite **100,000 unidades** al inversor A a $1.000 (propiedad del 100%) |
| **2. La cartera crece +30% en el mercado** | $130,000 | 100,000 | **$1.300** | Las unidades se mantienen en 100,000; el precio de participación sube a **$1.300** (inversor A = **$130,000**) |
| **3. El inversor B se une con $65,000** | $195,000 | 150,000 | **$1.300** | El inversor B compra **50,000 unidades** a $1.300 (participación del 33.33%; el inversor A conserva **$130,000** intactos) |
| **4. El mercado cae -15% el mes siguiente** | $165,750 | 150,000 | **$1.105** | El precio de participación baja a **$1.105** (A = **$110,500**; B = **$55,250**: exactamente -15% cada uno) |
| **5. El inversor A liquida 50,000 unidades** | $110,250 | 100,000 | **$1.105** | El inversor A retira **$55,250 en efectivo** (`50,000 * $1.105`); el pool restante se reequilibra a 50/50 |

---

## Para quién está diseñado este libro de la edición básica

Diseñado como un kit de herramientas Excel limpio y de funciones esenciales para operadores que buscan una contabilidad por unidades fiable sin pagar por suites de fondos empresariales infladas:

| Su rol | Cómo esta plantilla resuelve su flujo de trabajo semanal y mensual |
| --- | --- |
| **Organizadores de pools de amigos y familiares** *(cuentas compartidas de acciones / ETF / cripto)* | Reúna capital con familiares o amigos sin conversaciones incómodas sobre dinero. Pegue depósitos y saldos de bróker para compartir actualizaciones de saldo totalmente claras en 1 minuto. |
| **Tesoreros de clubes de inversión** *(contabilidad del club y libro mayor de miembros)* | Rastree cuotas mensuales desiguales, aportaciones omitidas, recargas y liquidaciones totales o parciales de miembros con cero arrastre de fórmulas. |
| **Líderes de pequeños sindicatos y SPV** *(cierres continuos y tabla de capitalización)* | Incorpore socios en etapas avanzadas a lo largo de múltiples fechas de cierre, protegiendo automáticamente a los primeros patrocinadores de la dilución de valoración. |
| **Socios de coinversión y empresas conjuntas** *(rastreador de cuentas de capital compartidas)* | Rastree aportaciones de capital desiguales y retiradas parciales de beneficios entre socios comerciales en un libro mayor privado, sin conexión y listo para CPA. |
| **Grupos de negociación y gestores emergentes** *(libro mayor NAV sombra sin conexión)* | Rastree aportaciones de margen y retiros a valor de mercado junto con los estados de cuenta de Interactive Brokers, Schwab o exchanges, evitando SaaS de administración de fondos de $10,000+/año. |

---

## Comparación: hojas de cálculo caseras frente a SaaS de fondos en la nube frente a este libro de Excel local

| Factor de decisión | Hoja porcentual / `XIRR` casera | SaaS de administración de fondos en la nube | Libro de Excel de contabilización por unidades de fondos (esta herramienta) |
| --- | --- | --- | --- |
| **Mantenimiento de fórmulas** | Edición manual de columnas y arrastre de celdas (alto riesgo de `#REF!`) | Formularios web rígidos y larga incorporación | **Flujo fijo de copiar y pegar**; las fórmulas dinámicas se actualizan solas |
| **Equidad en el reparto de beneficios** | El % fijo diluye a los inversores tempranos en depósitos tardíos | Contabilización NAV institucional por unidades | **Contabilización NAV institucional por unidades** (100% antidilución) |
| **Modelo de precios** | "Gratis" al inicio, costoso en fuga de beneficios y correcciones de CPA | **$3,000 – $15,000+ / año** recurrente | **Baja compra única** + **garantía de devolución de 30 días** |
| **Privacidad de datos** | Local, pero frágil y difícil de auditar | Patrimonio neto de los socios almacenado en nubes de terceros | **Excel 100% local sin conexión**; los datos nunca salen de su ordenador |
| **Cálculos de liquidación** | Horas de reconstrucción de pestañas históricas | Bloqueado tras una suscripción mensual | **Valor de liquidación instantáneo a valor de mercado** en el panel en vivo |

---

## Puntos de dolor resueltos de un vistazo

| Dolor habitual de la contabilidad de pools | Solución integrada en el libro de Excel |
| --- | --- |
| **Dilución injusta de beneficios en depósitos tardíos** | **Emisión automatizada de unidades:** convierte el efectivo nuevo en unidades al NAV en vivo de ese día, fijando automáticamente las ganancias previas. |
| **Fórmulas que se rompen al añadir filas** | **Matrices dinámicas sin arrastre:** pegue nuevas filas de transacciones; los totales, precios de participación y tablas de capitalización de socios se expanden automáticamente. |
| **Adivinar pagos justos de liquidación de miembros** | **Precio de reembolso instantáneo:** introduzca un importe en dólares o un número de unidades a retirar para calcular el pago exacto y el % de propiedad actualizado. |
| **Preocupaciones por la privacidad en la nube y fatiga de SaaS** | **Arquitectura `.xlsx` 100% sin conexión:** se ejecuta localmente en su disco duro con cero subidas a la nube y cero facturas recurrentes. |
| **Entregas estresantes a CPA y temporadas fiscales** | **Pista de auditoría cronológica:** registro limpio de cada fecha de valoración, depósito y retiro con comprobaciones de conciliación integradas. |

---

## Inicio rápido: ejecute el análisis de su pool de inversión en 5 pasos

Incluso si nunca ha hecho contabilidad de fondos, el libro fija todo el flujo de trabajo en cinco pasos sencillos:

1. **Pruebe la lógica en línea (opcional)**
   Pruebe depósitos y liquidaciones de ejemplo en el [simulador web interactivo gratuito](https://hyvoid.github.io/investment-pool-nav-excel-template/) para ver la contabilización NAV por unidades en acción.
2. **Introduzca la configuración del pool y los nombres de los socios**
   Abra el archivo `.xlsx` descargado en Microsoft Excel, añada los nombres de sus socios, elija su moneda y fije el precio inicial de la unidad (p. ej., `$1.00`).
3. **Copie y pegue los depósitos (cero arrastre de fórmulas)**
   Pegue cada fecha de depósito, nombre del socio, importe en dólares y el valor de mercado total del pool justo antes del depósito. La hoja emite automáticamente las unidades exactas al NAV en vivo de ese día.
4. **Pegue saldos periódicos de la cartera para rastrear el P&L en vivo**
   Siempre que revise su saldo de bróker o bancario (semanal, mensualmente o antes de una transferencia de efectivo), introduzca el valor total de la cuenta. El saldo en dólares, el P&L neto y el % de propiedad de cada socio se actualizan al instante.

   <img width="1198" height="790" alt="Automated Investment Pool Ledger showing chronological deposits, market valuations, and partner ownership updates" src="https://github.com/user-attachments/assets/c94542ca-18ff-4b0b-ae54-1c5eb4c1defb" />

5. **Procese retiros parciales o liquidaciones totales en segundos**
   Registre una fila de retiro cuando un miembro liquida su inversión. El libro valora automáticamente las unidades reembolsadas al NAV de hoy y reequilibra los porcentajes de los socios restantes.

---

## Obtenga el libro de Excel completo (compra única · garantía de 30 días)

Deje de depurar frágiles hojas de cálculo porcentuales o de pagar de más por software en la nube recurrente. Fije hoy la contabilidad de su capital compartido en un sistema Excel limpio y permanente sin conexión:

* **Automatización instantánea de copiar y pegar:** cero macros, cero arrastre de fórmulas, listo para usar en 1 minuto.
* **Privacidad 100% local y reutilización de por vida:** guárdelo en su propio ordenador y reutilícelo en pools ilimitados con un único pago.
* **Garantía de reembolso de 30 días sin riesgo:** pruebe el libro con los datos reales de su pool durante 30 días; si no le ahorra horas de dolores de cabeza contables, solicite un reembolso completo sin complicaciones.

👉 [**Obtenga el libro de Excel completo de contabilización por unidades de fondos y NAV de pools de inversión →**](https://www.theseusworkshop.com/l/FundUnitizationDashboad?utm_source=github&utm_medium=github_readme&utm_campaign=core_paid&utm_content=readme_bottom_cta)

> **¿Es nuevo en Theseus Workshop y quiere probar primero nuestra artesanía Excel de forma gratuita?** Obtenga nuestra [**plantilla de Excel de pronóstico de flujo de caja móvil de 16 semanas**](https://github.com/HyVoid/rolling-cashflow-forecast), gratuita / pago libre, para experimentar sin ningún riesgo nuestro estilo de diseño sin macros.

---

## Alcance técnico y límites de la edición básica

Creamos herramientas honestas y enfocadas para que sepa exactamente qué cubre esta **edición básica** y dónde comienza la personalización empresarial:

* **Requisito de versión de Excel:** diseñado para **Microsoft Excel de escritorio (Microsoft 365 o Excel 2021+, Windows y macOS)** con fórmulas nativas de matrices dinámicas (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`) y **cero macros VBA**. *(No compatible con Excel 2016/2019, Google Sheets ni Apple Numbers para la ejecución de fórmulas en vivo.)*
* **Alcance contable básico:** diseñado para una contabilización NAV por unidades limpia y ponderada en el tiempo en suscripciones, reembolsos y P&L a valor de mercado. Las cascadas complejas de comisiones institucionales (carried interest GP/LP, tasas mínimas, high-water marks), los calendarios ilíquidos de side-pocket y la cobertura FX multidivisa quedan deliberadamente fuera de esta edición base para mantener el flujo rápido y accesible para principiantes.
* **Escala recomendada del pool:** optimizado listo para usar para **de 3 a 20 participantes activos** que registran flujos de caja y valoraciones semanales o mensuales.
* **Entrada manual de valoraciones sin conexión:** los valores de mercado de la cartera se pegan manualmente justo antes de los depósitos/retiros para mantener su cuenta 100% sin conexión y sin dependencias de API de bróker.
* **Herramienta operativa (no asesoramiento fiscal/legal):** ofrece un libro mayor de unidades y un registro de flujos de caja listos para auditoría; consulte a un CPA colegiado o asesor fiscal para las presentaciones fiscales formales de la sociedad (p. ej., IRS Schedule K-1 o IRC Section 704(b)).

---

## Preguntas, solicitudes de funciones y soporte

¿Necesita ayuda para adaptar este libro a su pool o quiere solicitar una función avanzada (como comisiones de gestión o cascadas de carried interest) para una futura edición Pro?

* **Preguntas y ayuda de uso:** [Pregunte en los debates de la comunidad](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
* **Solicitudes de funciones y de la edición Pro:** [envíe una solicitud de escenario](https://github.com/HyVoid/investment-pool-nav-excel-template/issues/new?template=feature-pro-request.yml) o [comparta una idea en los debates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
* **Informar de un error técnico:** [abrir el formulario de informe de errores](https://github.com/HyVoid/investment-pool-nav-excel-template/issues/new?template=bug-report.yml)
* **Actualizaciones del producto:** [seguir las notas de lanzamiento y mejoras](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Recordatorio de privacidad: nunca publique nombres reales de inversores, datos bancarios, estados de cuenta de bróker, documentos fiscales ni datos de cartera en vivo en issues o debates públicos de GitHub. Use únicamente identificadores ficticios de socios e importes sintéticos. Para las demos en el navegador, compruebe los detalles de implementación antes de introducir datos reales; en caso de duda, pruebe con cifras sintéticas.*

---

## Explore más kits de herramientas de decisión empresarial listos para usar

Este libro forma parte del **Theseus Workshop Business Decision Toolbox**, una suite de modelos de Microsoft Excel listos para usar, creada para operadores, inversores y equipos ajustados.

### Empiece gratis (imán de captación — pago libre)

* [**rolling-cashflow-forecast**](https://github.com/HyVoid/rolling-cashflow-forecast) *(gratis / pago libre)* — *¿Tendremos suficiente efectivo en el banco dentro de 6–12 semanas?* Pronóstico de flujo de caja móvil de 16 semanas por el método directo, con seguimiento de pedidos pendientes y alertas de déficit de efectivo.

### Bienes raíces, préstamos y capital compartido

* [**family-loan-tracker-excel**](https://github.com/HyVoid/family-loan-tracker-excel) — *¿Cuánto se debe realmente hoy tras años de transferencias e intereses acumulados?* Concilie las transferencias de fondos a largo plazo y la acumulación de intereses en un saldo actual claro.
* [**Multifamily-Value-Add-Acquisition-Model**](https://github.com/HyVoid/Multifamily-Value-Add-Acquisition-Model) — *¿Esta adquisición inmobiliaria sigue creando valor patrimonial tras la renovación y los supuestos operativos?* Evalúe los retornos multifamiliares con financiación de renovación y escenarios operativos.
* [**Real-Estate-Valuation-all-in-one-calculator**](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator) — *¿Cuánto vale una propiedad según distintos métodos de valoración?* Calcule el valor de la propiedad con múltiples métodos, incluyendo impuestos y modelado de CapEx.
* [**real-estate-development-feasibility-excel**](https://github.com/HyVoid/real-estate-development-feasibility-excel) — *¿A qué precio máximo de adquisición del terreno este proyecto de desarrollo se vuelve financiable?* Filtre comparables de terrenos, estime costes de construcción y calcule umbrales de beneficio sobre coste.
* [**RTL_Loan_Sizer_Pricer**](https://github.com/HyVoid/RTL_Loan_Sizer_Pricer) — *¿Qué estructura de financiación es sostenible en distintos escenarios de prestatario y garantía?* Compare escenarios de préstamo con supuestos de financiación ajustados por riesgo.

### Finanzas básicas, presupuestos y operaciones multientidad

* [**Personal-Business-Dual-Track-Budget-Manager**](https://github.com/HyVoid/Personal-Business-Dual-Track-Budget-Manager) — *¿Dónde se mezcla o se malasigna el efectivo personal y el empresarial?* Separe los flujos de caja personal y empresarial en vías presupuestarias rastreadas de forma independiente.
* [**3-statement-financial-model-excel**](https://github.com/HyVoid/3-statement-financial-model-excel) — *¿Cómo serán nuestros estados financieros en distintos escenarios operativos y de financiación?* Vinculen ingresos, gastos, capital de trabajo y deuda en un modelo integrado de tres estados.
* [**multi-entity-expense-allocation**](https://github.com/HyVoid/multi-entity-expense-allocation) — *¿Se reparten los costes compartidos de forma justa entre entidades?* Distribuya las facturas de proveedores entre entidades legales y activos operativos con reglas de asignación configurables.
* [**assisted-living-cost-allocation-excel**](https://github.com/HyVoid/assisted-living-cost-allocation-excel) — *¿Cuánto del margen informado de cada edificio es real frente a cuánto proviene de la asignación corporativa de costes?* Asigne gastos compartidos entre unidades operativas, conciliando con los totales de la empresa.
* [**saas-finance-mrr-burn-rate-excel**](https://github.com/HyVoid/saas-finance-mrr-burn-rate-excel) — *¿Podemos afrontar las contrataciones, el marketing y los compromisos con proveedores de esta semana sin quedarnos sin efectivo?* Rastree el ritmo semanal de quema, la varianza de la cascada MRR/ARR, la retención y la nómina.
* [**startup-financial-model-excel**](https://github.com/HyVoid/startup-financial-model-excel) — *¿Se quedará sin efectivo nuestro plan de crecimiento antes de que la monetización por cohortes alcance el ritmo?* Pronostique la quema de efectivo plurianual, el runway, la economía unitaria y la dilución por captación de fondos.

### Inventario, venta al por mayor y comercio global

* [**b2b-pricing-landed-cost-excel-model**](https://github.com/HyVoid/b2b-pricing-landed-cost-excel-model) — *¿Qué precios mayoristas y segmentos de clientes preservan realmente el margen cuando se contabilizan por completo flete, aranceles, plazos de pago y FX?* Calcule costes de importación (landed cost) por SKU y cascadas de precios de margen neto.
* [**landed-cost-calculator-retail-deduction-excel**](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel) — *¿Cuál es el margen neto real de cada SKU al contabilizar los costes de importación reales y las deducciones de los minoristas?* Concilie los costes de importación estimados en el pedido con el flete, los aranceles, el FX y las deducciones reales de los minoristas.
* [**Multi-Currency-Trade-Financial-Analyzer**](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer) — *¿Qué flujos comerciales son realmente rentables tras los efectos cambiarios?* Mida la rentabilidad del comercio multidivisa en operaciones transfronterizas.
* [**freight-forwarder-job-costing-excel**](https://github.com/HyVoid/freight-forwarder-job-costing-excel) — *¿Qué reservas de flete son realmente rentables tras todos los costes, comisiones y conversiones de moneda?* Concilie ingresos, COGS, comisiones bancarias y costes de contenedores en transacciones de moneda mixta.
* [**cross-entity-logistics-console**](https://github.com/HyVoid/cross-entity-logistics-console) — *¿Qué contenedores y clientes son realmente rentables en las operaciones de aduanas y flota?* Consolide los datos de despacho aduanero y ejecución de flota en una única vista de rentabilidad.

### Comercio electrónico y operaciones minoristas

* [**shopify-cash-flow-forecast-excel-toolkit**](https://github.com/HyVoid/shopify-cash-flow-forecast-excel-toolkit) — *¿Qué compromisos operativos crearán un problema de efectivo en las próximas doce semanas?* Conecte las ventas de Shopify, las transacciones bancarias, el gasto publicitario y la compra de inventario en un solo marco.
* [**shopify-pnl-reconciliation-excel**](https://github.com/HyVoid/shopify-pnl-reconciliation-excel) — *¿Es cada tienda Shopify realmente rentable al conciliar los costes reales por SKU, los gastos compartidos y los cargos bancarios?* Convierta las exportaciones de múltiples tiendas y los extractos bancarios en un P&L mensual confiable.
* [**ecommerce-profit-calculator-excel**](https://github.com/HyVoid/ecommerce-profit-calculator-excel) — *¿Qué pedidos son realmente rentables tras todos los costes ocultos y dónde se fuga el dinero?* Concilie pagos, envíos, comisiones de pago y comisiones de marketplace entre canales.
* [**amazon-wbr-sqp-analytics-template**](https://github.com/HyVoid/amazon-wbr-sqp-analytics-template) — *¿Qué cambió realmente en el negocio en este período y qué productos o palabras clave lo impulsaron?* Transforme las exportaciones SQP de Amazon Seller Central y de Sellerboard en informes ejecutivos.
* [**Revenue-Management-Decision-Engine**](https://github.com/HyVoid/Revenue-Management-Decision-Engine) — *¿Ha cambiado suficiente información relevante para justificar un ajuste de precios?* Gobierne las recomendaciones de precios con barreras de seguridad que eviten una volatilidad innecesaria de los ingresos.

### Manufactura, costeo por trabajo y operaciones de servicio

* [**food-manufacturing-cost-calculator-excel**](https://github.com/HyVoid/food-manufacturing-cost-calculator-excel) — *¿Qué productos son realmente rentables tras asignar todos los costes de fabricación?* Asigne mano de obra de fábrica, servicios, gastos generales y materiales a cada SKU.
* [**custom-label-pricing-calculator**](https://github.com/HyVoid/custom-label-pricing-calculator) — *¿Cuánto deberíamos cobrar por un pedido de etiquetas personalizadas en cada nivel de cantidad?* Modele costes de sustrato por pulgada cuadrada, cargos de configuración y descuentos por nivel de cantidad.
* [**construction-job-costing-excel-template**](https://github.com/HyVoid/construction-job-costing-excel-template) — *¿Qué proyectos y clientes de contratistas son realmente rentables tras todos los costes de obra?* Conecte la estimación de clientes potenciales, la ejecución de obra y el seguimiento de costes reales en un solo libro.
* [**uk-residential-costing-software**](https://github.com/HyVoid/uk-residential-costing-software) — *¿Alcanzará este proyecto de construcción su margen objetivo al incluir la logística de obra, el desperdicio y los cambios en las tarifas de oficios?* Separe las cantidades físicas de las tarifas volátiles de oficios y aplique márgenes en cascada en las cotizaciones a clientes.
* [**Flora-Pastry-Coffee-Shop-Operating-Control-System**](https://github.com/HyVoid/Flora-Pastry-Coffee-Shop-Operating-Control-System) — *¿Es la tienda realmente rentable tras todos los costes de ingredientes, mano de obra y operación?* Conecte el costeo de recetas, las ventas, el consumo de inventario y los gastos operativos.
* [**travel-agency-accounting-excel-template**](https://github.com/HyVoid/travel-agency-accounting-excel-template) — *¿Qué reservas de tours generan realmente beneficio neto y flujo de caja positivo?* Rastree costes por reserva, márgenes brutos, liquidación de AR/AP y flujo de caja multidivisa.

---

## Sobre Theseus Workshop

**Utilidad pura. Cero relleno.** En **Theseus Workshop** diseñamos kits de herramientas de decisión de Microsoft Excel listos para usar para fundadores, fondos pequeños y operadores prácticos que buscan claridad de nivel institucional sin suscripciones SaaS empresariales.

Cada libro usa **fórmulas nativas de Excel 100% transparentes** (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`) con **cero macros VBA y cero riesgos de privacidad en la nube**, para que pueda pegar sus cifras localmente y tomar decisiones con confianza en minutos.

🏢 **[Explore toda la colección de Theseus Workshop →](https://www.theseusworkshop.com)**

---

## Licencia

Distribuido bajo la [licencia de código abierto MIT](https://opensource.org/licenses/MIT).
