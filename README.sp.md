[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Plantilla de Excel para pools de inversión, calculadora de reparto de beneficios y hoja de cálculo de contabilización por unidades y NAV de fondos

<img width="1079" height="790" alt="Plantilla de Excel para pool de inversión y panel NAV de fondos con precio de la unidad en vivo, porcentajes de propiedad de los socios y saldos de recompra" src="https://github.com/user-attachments/assets/38949e33-2c8f-4f28-b36a-a3edd5c3ed4a" />

<div align="center">

![License](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-Microsoft%20Excel%20365%20%7C%202021%2B-217346)
![Engine](https://img.shields.io/badge/formulas-100%25%20Native%20%7C%20Zero%20Macros-informational)
![Privacy](https://img.shields.io/badge/privacy-100%25%20Local%20Offline-critical)
![Guarantee](https://img.shields.io/badge/guarantee-30--Day%20Money--Back-success)

**Reparte equitativamente las ganancias de una inversión compartida—incluso cuando los socios depositan o retiran efectivo en fechas distintas.**

Un libro de Excel de Microsoft listo para usar para seguir un fondo de inversión, una calculadora para repartir las ganancias de la cartera compartida y un libro de Excel automatizado para la contabilización por unidades y el cálculo del valor neto de los activos (NAV). Diseñado para fondos de amigos y familiares, clubes de inversión, sindicatos inmobiliarios y grupos de trading que buscan precisión institucional con una **compra única**, **privacidad de datos 100 % sin conexión** y **cero cuotas mensuales de SaaS**.

[**Obtener el libro completo de Excel (compra única · garantía de 30 días) →**](https://www.theseusworkshop.com/l/FundUnitizationDashboad?utm_source=github&utm_medium=github_readme&utm_campaign=core_paid&utm_content=readme_hero_cta)

[Probar el simulador interactivo gratuito en el navegador](https://hyvoid.github.io/investment-pool-nav-excel-template/) · [Ver la hoja de cálculo en Google Sheets](https://docs.google.com/spreadsheets/d/1AxRMltjSOJdG32hhfZTYx5cGpA0_ny-G/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)

</div>

---

## ¿Por qué usar este libro? (matemáticas de fondos institucionales en una rutina de Excel de 1 minuto)

Si reúnes dinero con amigos, familiares, miembros de un club o coinversores, no necesitas una plataforma de fondos en la nube de $5,000 al año—solo necesitas una respuesta transparente e incontestable a una pregunta cada vez que alguien añade o retira efectivo: **"¿Cuánto vale exactamente hoy la participación de cada socio?"**

El **libro de contabilidad por unidades y valor neto de los activos (NAV)** convierte la fijación de precios de las participaciones de fondos mutuos en un flujo de trabajo fijo y repetible de Microsoft Excel. Simplemente pega tus filas de depósitos, retiradas y saldos de corretaje—y la hoja calcula automáticamente el **valor neto de los activos (NAV) por unidad**, bloquea las ganancias de los primeros inversores, evita la dilución injusta y actualiza el valor exacto de recompra de todos con **cero arrastre de fórmulas**.

* **Flujo de trabajo copiar y pegar listo para usar:** creado con fórmulas dinámicas nativas modernas de Excel—pega nuevas filas y observa cómo se actualizan automáticamente los precios de las participaciones, el número de unidades y los porcentajes de propiedad.
* **Privacidad local sin conexión 100 % (cero macros):** los nombres de los socios, los saldos y el historial de transacciones sensibles permanecen estrictamente en tu propio ordenador—nunca se suben a servidores en la nube de terceros.
* **Compra única frente a SaaS recurrente:** paga una vez y reutilízalo en un número ilimitado de fondos y años, respaldado por una **garantía de reembolso de 30 días sin preguntas**.

---

## Pruébalo antes de comprarlo (demo en vivo gratuita y vista previa de la hoja)

Verifica los cálculos e inspecciona la estructura del libro sin riesgos antes de comprar el archivo `.xlsx` completo sin conexión:

* **Simulador web interactivo gratuito:** prueba depósitos escalonados, ganancias/pérdidas de mercado y recompras parciales de miembros directamente en tu navegador: [**Iniciar la calculadora interactiva de fondo de inversión y NAV**](https://hyvoid.github.io/investment-pool-nav-excel-template/) *(Espejo: [Demo web de gestión de flujo de caja](https://hyvoid.github.io/Fund-Unitization-NAV-Excel-tool-for-cashflow-management/))*
* **Vista previa de la hoja de cálculo de solo lectura:** explora las pestañas, la estructura y el diseño de la tabla de capitalización: [**Ver la vista previa de la hoja en Google Sheets**](https://docs.google.com/spreadsheets/d/1AxRMltjSOJdG32hhfZTYx5cGpA0_ny-G/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)

> **Nota de compatibilidad:** la vista previa de Google Sheets es solo para inspección visual y puede mostrar advertencias `#NAME?` debido a las fórmulas de matriz dinámica específicas de Excel (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`). El libro `.xlsx` descargable está diseñado para **Microsoft Excel Desktop (Microsoft 365 / Excel 2021+, Windows y Mac)**, donde todas las fórmulas se ejecutan automáticamente sin macros.

---

## El problema: por qué las hojas de porcentajes caseras te cuestan dinero en silencio

Cuando los organizadores reúnen dinero por primera vez para acciones, cripto, inmuebles u operaciones privadas, suelen seguir la propiedad con un simple porcentaje del efectivo aportado (`Your Cash / Total Cash`). En cuanto la cartera sube o baja y alguien añade o retira dinero a mitad de año, los porcentajes fijos se rompen—creando transferencias financieras silenciosas entre los socios.

**El flujo de trabajo casero de porcentajes roto (alto riesgo de disputa y auditoría):**

```text
New partner deposits cash mid-year after the portfolio already grew +30%
-> Organizer manually rewrites ownership % formulas in Excel
-> Early investors' prior profits accidentally get diluted by the late deposit
-> Cell references break (#REF! / #VALUE!) when dragging formulas down
-> Partner dispute erupts when someone asks to cash out
```

**El flujo de trabajo automatizado de contabilización por unidades y NAV (claridad de copiar y pegar en 1 minuto):**

```text
Paste deposit, withdrawal, and current portfolio balance into the ledger
-> Pre-built formulas automatically calculate today's Share Price (NAV per Unit)
-> Early investors' gains stay 100% locked inside the higher share price
-> New deposits buy units at today's live price—exact buyout balances update instantly
```

### Tres trampas ocultas en las hojas manuales de fondos

1. **Trampa 1: regalar las ganancias iniciales en depósitos tardíos (fuga de 10%–40%)**
   Supón que inviertes **$100,000** y haces crecer el fondo hasta **$130,000** (+$30,000 de ganancia). Después se une un amigo con **$65,000**, elevando el valor total a **$195,000**. Con un reparto de porcentaje fijo (`$65,000 / $195,000 = 33.33%`), si repartes las ganancias según el efectivo aportado, **estás entregando silenciosamente hasta $10,000 de tu ganancia previa al ingreso al nuevo participante**.
2. **Trampa 2: la penalización de subsidio de pérdidas durante las caídas del mercado**
   Supón que un fondo de $100,000 cae un 20 % hasta **$80,000**, y un nuevo socio aporta **$40,000** para comprar en la bajada (valor total **$120,000**). Dividir por el efectivo histórico total (`$40,000 / $140,000 = 28.57%`) valora la cuenta del nuevo socio en solo **$34,285** (`28.57% x $120,000`)—una **pérdida inmediata de $5,715 en el día 1** causada puramente por un cálculo erróneo en la hoja.
3. **Trampa 3: trucos frágiles de `XIRR` y costosas limpiezas en época fiscal**
   La función `XIRR` de Excel solo devuelve un rendimiento porcentual anualizado—no puede calcular el **pago exacto en dólares de la liquidación de cada socio hoy** ni conciliarlo con tu saldo de corretaje. Reconstruir pestañas mensuales dañadas en época fiscal suele costar **$2,500+ en honorarios de limpieza de un CPA externo**, mientras que el software de fondos en la nube cuesta **$3,000–$15,000/año** y expone el patrimonio privado de los socios a servidores de terceros.

---

## Cómo funciona la «contabilización por unidades de un fondo mutuo» (explicado en lenguaje sencillo)

Esta plantilla aplica exactamente el método **Unitized Net Asset Value (NAV)** que usan los ETF de Vanguard, los fondos mutuos de Fidelity y los fondos privados regulados (en línea con [FASB ASC 946](https://www.fasb.org), [los Principios de Valoración de IOSCO](https://www.iosco.org) y [las Normas de Vehículos Agrupados del CFA Institute](https://www.cfainstitute.org))—automatizado para que nunca hagas los cálculos a mano:

```text
1. Share Price (NAV)   = Total Pool Market Value / Total Units Already Issued
2. New Units Issued    = New Cash Deposited / Current Share Price (NAV)
3. Partner Cash Value  = Partner's Units Held * Current Share Price (NAV)
4. True Ownership %    = Partner's Units Held / Total Pool Units
```

### Ejemplo práctico: observa cómo se calculan automáticamente los repartos justos y las recompras

| Evento que pegas en Excel | Valor total del fondo | Unidades totales | Precio automático de la unidad (NAV) | Lo que el libro registra automáticamente |
| --- | --- | --- | --- | --- |
| **1. El inversor A inicia el fondo con $100,000** | $100,000 | 100,000 | **$1.000** | Emite **100,000 unidades** al inversor A a $1.000 (propiedad del 100 %) |
| **2. La cartera crece +30 % en el mercado** | $130,000 | 100,000 | **$1.300** | Las unidades siguen en 100,000; el precio de la unidad sube a **$1.300** (inversor A = **$130,000**) |
| **3. El inversor B se une con $65,000** | $195,000 | 150,000 | **$1.300** | El inversor B compra **50,000 unidades** a $1.300 (participación del 33,33 %; el inversor A conserva **$130,000** intactos) |
| **4. El mercado cae -15 % el mes siguiente** | $165,750 | 150,000 | **$1.105** | El precio de la unidad baja a **$1.105** (A = **$110,500**; B = **$55,250**—exactamente -15 % cada uno) |
| **5. El inversor A retira 50,000 unidades en efectivo** | $110,250 | 100,000 | **$1.105** | El inversor A retira **$55,250 en efectivo** (`50,000 * $1.105`); el fondo restante se reequilibra al 50/50 |

---

## Para quién está diseñado este libro de la Edición Básica

Diseñado como un kit de herramientas Excel limpio y de funciones esenciales para operadores que quieren una contabilidad por unidades fiable sin pagar por suites de fondos empresariales infladas:

| Tu rol | Cómo esta plantilla resuelve tu flujo de trabajo semanal y mensual |
| --- | --- |
| **Organizadores de fondos entre amigos y familiares** *(cuentas compartidas de acciones / ETF / cripto)* | Reúne capital con familiares o amigos sin conversaciones incómodas sobre dinero. Pega depósitos y saldos de corretaje para compartir actualizaciones de saldo perfectamente claras en 1 minuto. |
| **Tesoreros de clubes de inversión** *(contabilidad del club y registro de socios)* | Controla cuotas mensuales dispares, aportaciones omitidas, complementos y recompras totales o parciales de socios sin ningún arrastre de fórmulas. |
| **Líderes de pequeños sindicatos y SPV** *(cierres sucesivos y tabla de capitalización)* | Incorpora socios en etapas tardías a lo largo de varias fechas de cierre protegiendo automáticamente a los primeros inversores de la dilución de valoración. |
| **Socios de coinversión y JV** *(rastreador de cuenta de capital compartida)* | Controla aportaciones de capital desiguales y retiradas parciales de beneficios entre socios comerciales en un registro privado, sin conexión y listo para el CPA. |
| **Grupos de trading y gestores emergentes** *(registro NAV fantasma sin conexión)* | Controla aportaciones de margen y retiradas a valor de mercado junto a los extractos de Interactive Brokers, Schwab o las bolsas—evitando $10,000+/año de SaaS de administración de fondos. |

---

## Comparación: hojas caseras vs. SaaS de fondos en la nube vs. este libro local de Excel

| Factor de decisión | Hoja de porcentajes / `XIRR` casera | SaaS de administración de fondos en la nube | Libro de Excel de contabilización por unidades del fondo (esta herramienta) |
| --- | --- | --- | --- |
| **Mantenimiento de fórmulas** | Ediciones manuales de columnas y arrastre de celdas (alto riesgo de `#REF!`) | Formularios web rígidos y largo proceso de incorporación | **Flujo de trabajo fijo de copiar y pegar**; las fórmulas dinámicas se actualizan solas |
| **Equidad en el reparto de beneficios** | El porcentaje fijo diluye a los primeros inversores en depósitos tardíos | Contabilización por unidades NAV institucional | **Contabilización por unidades NAV institucional** (anti-dilución del 100 %) |
| **Modelo de precios** | "Gratis" por adelantado, pero costoso en fugas de beneficios y arreglos de CPA | **$3,000 – $15,000+ / año** recurrente | **Baja compra única** + **garantía de reembolso de 30 días** |
| **Privacidad de datos** | Local, pero frágil y difícil de auditar | El patrimonio de los socios almacenado en nubes de terceros | **Excel local sin conexión al 100 %**; los datos nunca salen de tu ordenador |
| **Cálculos de recompra** | Horas de reconstrucción de pestañas históricas | Bloqueado tras una suscripción mensual | **Valor de recompra instantáneo a valor de mercado** en el panel en vivo |

---

## Problemas resueltos de un vistazo

| Dolor de cabeza habitual en la contabilidad de fondos | Solución integrada en el libro de Excel |
| --- | --- |
| **Dilución injusta de beneficios en depósitos tardíos** | **Emisión automática de unidades:** convierte el nuevo efectivo en unidades al NAV en vivo de ese día—bloqueando automáticamente las ganancias anteriores. |
| **Fórmulas que se rompen al añadir filas** | **Matrices dinámicas sin arrastre:** pega nuevas filas de transacciones; los totales, los precios de las participaciones y las tablas de capitalización de los socios se expanden automáticamente. |
| **Adivinar los pagos justos de recompra de los miembros** | **Precio de reembolso instantáneo:** introduce un importe de retirada en dólares o un número de unidades para calcular el pago exacto y el porcentaje de propiedad actualizado. |
| **Preocupaciones por la privacidad en la nube y fatiga de SaaS** | **Arquitectura `.xlsx` sin conexión al 100 %:** funciona localmente en tu disco duro sin subidas a la nube ni facturas recurrentes. |
| **Entregas estresantes al CPA y en época fiscal** | **Pista de auditoría cronológica:** registro limpio de cada fecha de valoración, depósito y retirada con comprobaciones de conciliación integradas. |

---

## Inicio rápido: ejecuta el análisis de tu fondo en 5 pasos

Incluso si nunca has hecho contabilidad de fondos, el libro fija todo el flujo de trabajo en cinco pasos sencillos:

1. **Prueba la lógica en línea (opcional)**
   Prueba depósitos y recompras de ejemplo en el [simulador web interactivo gratuito](https://hyvoid.github.io/investment-pool-nav-excel-template/) para ver la contabilización por unidades NAV en acción.
2. **Introduce la configuración del fondo y los nombres de los socios**
   Abre el archivo `.xlsx` descargado en Microsoft Excel, añade los nombres de tus socios, elige tu moneda y establece tu precio inicial de la unidad (p. ej., `$1.00`).
3. **Copia y pega los depósitos (cero arrastre de fórmulas)**
   Pega para cada depósito la fecha, el nombre del socio, el importe en dólares y el valor de mercado total del fondo justo antes del depósito. La hoja emite automáticamente las unidades exactas al NAV en vivo de ese día.
4. **Pega los saldos periódicos de la cartera para seguir el P&L en vivo**
   Siempre que compruebes tu saldo de corretaje o bancario (semanal, mensual o antes de una transferencia de efectivo), introduce el valor total de la cuenta. El saldo en dólares, el P&L neto y el porcentaje de propiedad de cada socio se actualizan al instante.

   <img width="1198" height="790" alt="Registro automatizado de un fondo de inversión que muestra depósitos cronológicos, valoraciones de mercado y actualizaciones de propiedad de los socios" src="https://github.com/user-attachments/assets/c94542ca-18ff-4b0b-ae54-1c5eb4c1defb" />

5. **Procesa retiradas parciales o recompras completas en segundos**
   Registra una fila de retirada cuando un socio liquida su participación. El libro valora automáticamente las unidades reembolsadas al NAV de hoy y reequilibra los porcentajes de los socios restantes.

---

## Obtén el libro completo de Excel (compra única · garantía de 30 días)

Deja de depurar hojas de porcentajes frágiles o de pagar en exceso por software en la nube recurrente. Fija la contabilidad de tu capital compartido en un sistema Excel limpio, permanente y sin conexión hoy mismo:

* **Automatización instantánea de copiar y pegar:** cero macros, cero arrastre de fórmulas, listo para usar en 1 minuto.
* **Privacidad local 100 % y reutilización de por vida:** guarda en tu propia máquina y reutilízalo en un número ilimitado de fondos con un único pago.
* **Garantía de reembolso sin riesgo de 30 días:** prueba el libro con las cifras reales de tu fondo durante 30 días—si no te ahorra horas de dolores de cabeza contables, solicita un reembolso completo sin complicaciones.

👉 [**Obtén el libro completo de Excel de contabilización por unidades de fondos y NAV de fondos de inversión →**](https://www.theseusworkshop.com/l/FundUnitizationDashboad?utm_source=github&utm_medium=github_readme&utm_campaign=core_paid&utm_content=readme_bottom_cta)

> **¿Eres nuevo en Theseus Workshop y quieres probar primero nuestra artesanía en Excel gratis?** Consigue nuestra [**plantilla de Excel de previsión de flujo de caja rodante de 16 semanas**](https://github.com/HyVoid/rolling-cashflow-forecast) gratuita / Pay-What-You-Want para experimentar nuestro estilo de diseño sin macros con total seguridad.

---

## Alcance técnico y límites de la Edición Básica

Creamos herramientas honestas y enfocadas para que sepas exactamente qué cubre esta **Edición Básica**—y dónde comienza la personalización empresarial:

* **Requisito de versión de Excel:** diseñado para **Microsoft Excel Desktop (Microsoft 365 o Excel 2021+, Windows y macOS)** con fórmulas de matriz dinámica nativas (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`) y **cero macros VBA**. *(No compatible con Excel 2016/2019, Google Sheets ni Apple Numbers para la ejecución de fórmulas en vivo.)*
* **Alcance contable básico:** creado para una contabilización por unidades NAV limpia y ponderada en el tiempo en suscripciones, reembolsos y P&L a valor de mercado. Las cascadas de comisiones institucionales complejas (carried interest GP/LP, tasas de obstáculo, marcas de agua altas), los calendarios ilíquidos de side-pocket y la cobertura de divisas multimoneda se excluyen deliberadamente de esta edición básica para mantener el flujo rápido y accesible para principiantes.
* **Tamaño recomendado del fondo:** optimizado por defecto para **3 a 20 participantes activos** que registran flujos de caja y valoraciones semanal o mensualmente.
* **Entrada manual de valoración sin conexión:** los valores de mercado de la cartera se pegan manualmente justo antes de los depósitos/retiradas para mantener tu cuenta al 100 % sin conexión y sin dependencias de API de corretaje.
* **Herramienta operativa (no asesoramiento fiscal ni legal):** proporciona un registro de unidades y un registro de flujo de caja listos para auditoría; consulta a un CPA autorizado o asesor fiscal para las declaraciones fiscales formales de sociedades (p. ej., IRS Schedule K-1 o IRC Section 704(b)).

---

## Preguntas, solicitudes de funciones y soporte

¿Necesitas ayuda para adaptar este libro a tu fondo o quieres solicitar una función avanzada (como comisiones de gestión o cascadas de carried interest) para una futura edición Pro?

* **Preguntas y ayuda de uso:** [Pregunta en las discusiones de la comunidad](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
* **Solicitudes de funciones y de la edición Pro:** [Envía una solicitud de escenario](https://github.com/HyVoid/investment-pool-nav-excel-template/issues/new?template=feature-pro-request.yml) o [comparte una idea en las discusiones](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
* **Informar de un error técnico:** [Abre el formulario de informe de errores](https://github.com/HyVoid/investment-pool-nav-excel-template/issues/new?template=bug-report.yml)
* **Actualizaciones del producto:** [Sigue las notas de lanzamiento y mejoras](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Recordatorio de privacidad: nunca publiques nombres reales de inversores, datos bancarios, extractos de corretaje, documentos fiscales ni datos de cartera en vivo en issues o discusiones públicas de GitHub. Usa solo IDs de socios ficticios e importes sintéticos. Para las demos en el navegador, revisa los detalles de implementación antes de introducir datos reales—en caso de duda, prueba con cifras sintéticas.*

---

## Explora más kits de decisión empresarial listos para usar

Este libro forma parte de la **Theseus Workshop Business Decision Toolbox**—un conjunto de modelos de Microsoft Excel listos para usar creados para operadores, inversores y equipos reducidos.

### Empieza gratis (imán de captación — Pay What You Want)

* [**rolling-cashflow-forecast**](https://github.com/HyVoid/rolling-cashflow-forecast) *(gratis / Pay What You Want)* — *¿Tendremos suficiente efectivo en el banco dentro de 6–12 semanas?* Previsión de flujo de caja rodante de 16 semanas con el método directo, seguimiento de pedidos abiertos y alertas de déficit de caja.

### Inmuebles, préstamos y capital compartido

* [**family-loan-tracker-excel**](https://github.com/HyVoid/family-loan-tracker-excel) — *¿Cuánto se debe realmente hoy tras años de transferencias e intereses acumulados?* Concilia las transferencias de fondos a largo plazo y la acumulación de intereses en un saldo actual claro.
* [**Multifamily-Value-Add-Acquisition-Model**](https://github.com/HyVoid/Multifamily-Value-Add-Acquisition-Model) — *¿Esta adquisición inmobiliaria sigue creando valor después de la renovación y los supuestos operativos?* Evalúa los rendimientos de viviendas múltiples con financiación de la renovación y escenarios operativos.
* [**Real-Estate-Valuation-all-in-one-calculator**](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator) — *¿Cuánto vale una propiedad según distintos métodos de valoración?* Calcula el valor de la propiedad con varios métodos incluyendo modelado fiscal y de CapEx.
* [**real-estate-development-feasibility-excel**](https://github.com/HyVoid/real-estate-development-feasibility-excel) — *¿A qué precio máximo de adquisición del terreno este proyecto de desarrollo se vuelve financiable?* Filtra comparables de terrenos, estima costes de construcción y calcula umbrales de beneficio sobre coste.
* [**RTL_Loan_Sizer_Pricer**](https://github.com/HyVoid/RTL_Loan_Sizer_Pricer) — *¿Qué estructura de financiación es sostenible bajo distintos escenarios de prestatario y garantía?* Compara escenarios de préstamo usando supuestos de financiación ajustados al riesgo.

### Finanzas básicas, presupuestación y operaciones multientidad

* [**Personal-Business-Dual-Track-Budget-Manager**](https://github.com/HyVoid/Personal-Business-Dual-Track-Budget-Manager) — *¿Dónde se mezclan o se asignan mal el efectivo personal y el empresarial?* Separa los flujos de caja personales y empresariales en vías de presupuesto rastreadas de forma independiente.
* [**3-statement-financial-model-excel**](https://github.com/HyVoid/3-statement-financial-model-excel) — *¿Cómo serán nuestros estados financieros bajo distintos escenarios operativos y de financiación?* Vincula ingresos, gastos, capital circulante y deuda en un modelo integrado de tres estados.
* [**multi-entity-expense-allocation**](https://github.com/HyVoid/multi-entity-expense-allocation) — *¿Se distribuyen los costes compartidos equitativamente entre las entidades?* Distribuye las facturas de proveedores entre entidades jurídicas y activos operativos mediante reglas de asignación configurables.
* [**assisted-living-cost-allocation-excel**](https://github.com/HyVoid/assisted-living-cost-allocation-excel) — *¿Cuánto del margen declarado de cada edificio es real y cuánto procede de la asignación de costes de la empresa?* Asigna los gastos compartidos entre unidades operativas conciliándolos con los totales de la empresa.
* [**saas-finance-mrr-burn-rate-excel**](https://github.com/HyVoid/saas-finance-mrr-burn-rate-excel) — *¿Podemos afrontar las contrataciones, el marketing y los compromisos con proveedores de esta semana sin quedarnos sin efectivo?* Controla el ritmo semanal de consumo, la desviación de la cascada MRR/ARR, la retención y la nómina.
* [**startup-financial-model-excel**](https://github.com/HyVoid/startup-financial-model-excel) — *¿Se quedará nuestro plan de crecimiento sin efectivo antes de que la monetización de las cohortes alcance el ritmo?* Pronostica el consumo de caja a varios años, la autonomía, la economía unitaria y la dilución por la captación de fondos.

### Inventario, venta al por mayor y comercio global

* [**b2b-pricing-landed-cost-excel-model**](https://github.com/HyVoid/b2b-pricing-landed-cost-excel-model) — *¿Qué precios mayoristas y segmentos de clientes preservan realmente el margen una vez que flete, aranceles, condiciones de pago y divisas se calculan por completo?* Calcula costes de llegada por SKU y cascadas de precios de margen neto.
* [**landed-cost-calculator-retail-deduction-excel**](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel) — *¿Cuál es el verdadero margen neto de cada SKU una vez contabilizados los costes de llegada reales y las deducciones de minoristas?* Concilia los costes de llegada estimados en el pedido con el flete, los aranceles, las divisas y las deducciones reales de los minoristas.
* [**Multi-Currency-Trade-Financial-Analyzer**](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer) — *¿Qué flujos comerciales son realmente rentables tras los efectos de las divisas?* Mide la rentabilidad del comercio multimoneda en operaciones transfronterizas.
* [**freight-forwarder-job-costing-excel**](https://github.com/HyVoid/freight-forwarder-job-costing-excel) — *¿Qué reservas de flete son realmente rentables tras todos los costes, tasas y conversiones de divisa?* Concilia ingresos, COGS, comisiones bancarias y costes de contenedores en transacciones con divisas mixtas.
* [**cross-entity-logistics-console**](https://github.com/HyVoid/cross-entity-logistics-console) — *¿Qué contenedores y clientes son realmente rentables en operaciones de aduanas y flota?* Consolida los datos de despacho de aduanas y ejecución de flota en una única vista de rentabilidad.

### Comercio electrónico y operaciones minoristas

* [**shopify-cash-flow-forecast-excel-toolkit**](https://github.com/HyVoid/shopify-cash-flow-forecast-excel-toolkit) — *¿Qué compromisos operativos crearán un problema de caja en las próximas doce semanas?* Conecta las ventas de Shopify, las transacciones bancarias, el gasto en publicidad y la compra de inventario en un único marco.
* [**shopify-pnl-reconciliation-excel**](https://github.com/HyVoid/shopify-pnl-reconciliation-excel) — *¿Es cada tienda Shopify realmente rentable una vez conciliados los costes reales por SKU, los gastos compartidos y los cargos bancarios?* Convierte las exportaciones de varias tiendas y los extractos bancarios en un P&L mensual fiable.
* [**ecommerce-profit-calculator-excel**](https://github.com/HyVoid/ecommerce-profit-calculator-excel) — *¿Qué pedidos son realmente rentables tras todos los costes ocultos y dónde se pierde dinero?* Concilia pagos, envíos, comisiones de pago y comisiones de marketplaces en todos los canales.
* [**amazon-wbr-sqp-analytics-template**](https://github.com/HyVoid/amazon-wbr-sqp-analytics-template) — *¿Qué cambió realmente en el negocio durante este periodo y qué productos o palabras clave lo impulsaron?* Transforma las exportaciones SQP de Amazon Seller Central y Sellerboard en revisiones ejecutivas.
* [**Revenue-Management-Decision-Engine**](https://github.com/HyVoid/Revenue-Management-Decision-Engine) — *¿Ha cambiado suficiente información relevante para justificar un ajuste de precios?* Gestiona las recomendaciones de precios mediante barreras de protección que evitan una volatilidad innecesaria de los ingresos.

### Fabricación, cálculo de costes de trabajos y operaciones de servicios

* [**food-manufacturing-cost-calculator-excel**](https://github.com/HyVoid/food-manufacturing-cost-calculator-excel) — *¿Qué productos son realmente rentables después de asignar todos los costes de fabricación?* Asigna la mano de obra de fábrica, los servicios, los gastos generales y los materiales a cada SKU.
* [**custom-label-pricing-calculator**](https://github.com/HyVoid/custom-label-pricing-calculator) — *¿Qué deberíamos cobrar por un pedido de etiquetas personalizadas en cada nivel de cantidad?* Modela los costes por pulgada cuadrada del sustrato, los cargos de configuración y los tramos de descuento por cantidad.
* [**construction-job-costing-excel-template**](https://github.com/HyVoid/construction-job-costing-excel-template) — *¿Qué proyectos y clientes de contratistas son realmente rentables tras todos los costes del trabajo?* Conecta la estimación de clientes, la ejecución de trabajos y el seguimiento de costes reales en un solo libro.
* [**uk-residential-costing-software**](https://github.com/HyVoid/uk-residential-costing-software) — *¿Alcanzará este proyecto de construcción su margen objetivo una vez incluidos la logística de obra, el desperdicio y los cambios en las tarifas de los oficios?* Separa las cantidades físicas de las tarifas volátiles de los oficios y aplica los recargos en cascada a los presupuestos de los clientes.
* [**Flora-Pastry-Coffee-Shop-Operating-Control-System**](https://github.com/HyVoid/Flora-Pastry-Coffee-Shop-Operating-Control-System) — *¿Es la tienda verdaderamente rentable tras todos los costes de ingredientes, mano de obra y explotación?* Conecta el coste de recetas, las ventas, el consumo de inventario y los gastos operativos.
* [**travel-agency-accounting-excel-template**](https://github.com/HyVoid/travel-agency-accounting-excel-template) — *¿Qué reservas de viajes generan realmente beneficio neto y flujo de caja positivo?* Controla los costes por reserva, los márgenes brutos, la liquidación de cuentas por cobrar y pagar y el flujo de caja multimoneda.

---

## Acerca de Theseus Workshop

**Utilidad pura. Cero relleno.** En **Theseus Workshop** diseñamos kits de decisión de Microsoft Excel listos para usar para fundadores, fondos pequeños y operadores prácticos que quieren claridad de nivel institucional sin suscripciones SaaS empresariales.

Cada libro utiliza **fórmulas nativas de Excel totalmente transparentes al 100 %** (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`) con **cero macros VBA y cero riesgos de privacidad en la nube**—para que pegues tus cifras localmente y tomes decisiones con confianza en minutos.

🏢 **[Explora toda la colección de Theseus Workshop →](https://www.theseusworkshop.com)**

---

## Licencia

Distribuido bajo la [Licencia de Código Abierto MIT](https://opensource.org/licenses/MIT).
