# hims-financial-analysis
Financial statements analysis &amp; 5y forecast model for Hims &amp; Hers Health (NYSE:HIMS). finance, valuation, dcf, excel, financial-modeling, hims.

# 📊 Hims & Hers Health — Financial Statements & Forecast Analysis

[![Ticker](https://img.shields.io/badge/NYSE-HIMS-1a1a2e?style=flat&logo=NYSE&logoColor=white)](https://finance.yahoo.com/quote/HIMS)
[![Sector](https://img.shields.io/badge/Sector-Healthcare%20%7C%20B2C%20Digital-0077b6?style=flat)](https://finance.yahoo.com/quote/HIMS)
[![Tipo](https://img.shields.io/badge/Análisis-Estados%20Financieros%20%2B%20Forecast%205Y-2d6a4f?style=flat)]()
[![Herramienta](https://img.shields.io/badge/Modelo-Microsoft%20Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)]()

> **Módulo:** Valoración de Empresas  
> **Autor:** Juan Carlos Salas Rojas  
> **Fecha del análisis histórico:** 14 de Mayo de 2025  
> **Fecha del forecast:** 18 de Mayo de 2025  
> **Institución:** Universidad de Manizales

---

## 📁 Archivos del Repositorio

| Archivo | Descripción |
|---|---|
| `HIMS_ANALYSIS_BY_JUAN_SALAS.pdf` | Análisis de estados financieros históricos 2023–2024 |
| `FORECAST_HIMS_ANALYSIS_BY_JUAN_SALAS.pdf` | Proyección financiera a 5 años (2025–2029) |
| `HIMS_ANALYSIS.xlsx` | Modelo financiero en Excel — elaboración propia |

> 📎 Los PDFs adjuntos contienen el desarrollo completo del análisis con tablas, indicadores y fuentes referenciadas.

---

## 📋 Índice

1. [Sobre este repositorio](#1-sobre-este-repositorio)
2. [Sobre la compañía — Hims & Hers Health, Inc.](#2-sobre-la-compañía--hims--hers-health-inc)
3. [Alcance y metodología](#3-alcance-y-metodología)
4. [Parte I — Análisis de Estados Financieros 2023–2024](#4-parte-i--análisis-de-estados-financieros-20232024)
   - 4.1 [Estado de Situación Financiera](#41-estado-de-situación-financiera)
   - 4.2 [Estado de Pérdidas y Ganancias](#42-estado-de-pérdidas-y-ganancias)
   - 4.3 [Estado de Flujos de Caja](#43-estado-de-flujos-de-caja)
   - 4.4 [Rentabilidad y Crecimiento](#44-rentabilidad-y-crecimiento)
5. [Parte II — Forecast Financial Statements 5Y (2025–2029)](#5-parte-ii--forecast-financial-statements-5y-20252029)
   - 5.1 [Etapa 1 — Proyección del Estado de Resultados](#51-etapa-1--proyección-del-estado-de-resultados)
   - 5.2 [Etapa 2 — Capital de Trabajo y Métricas Operativas](#52-etapa-2--capital-de-trabajo-y-métricas-operativas)
   - 5.3 [Etapa 3 — CAPEX y Flujo de Caja Libre (FCL)](#53-etapa-3--capex-y-flujo-de-caja-libre-fcl)
   - 5.4 [Etapa 4 — Estimación del WACC](#54-etapa-4--estimación-del-wacc)
   - 5.5 [Valoración por DCF y Múltiplos](#55-valoración-por-dcf-y-múltiplos)
6. [Conclusiones y Recomendaciones](#6-conclusiones-y-recomendaciones)
7. [Limitaciones del Modelo](#7-limitaciones-del-modelo)
8. [Contexto Macroeconómico](#8-contexto-macroeconómico)
9. [Fuentes y Herramientas](#9-fuentes-y-herramientas)
10. [Skills Demostradas](#10-skills-demostradas)
11. [Autor](#11-autor)

---

## 1. Sobre este Repositorio

Este repositorio contiene un análisis financiero integral de **Hims & Hers Health, Inc. (NYSE: HIMS)**, compuesto por dos entregables académicos desarrollados en el módulo de **Valoración de Empresas**:

- Un análisis descriptivo y diagnóstico de los estados financieros correspondientes a los períodos **2023 y 2024**.
- Una proyección financiera a **5 años (2025–2029)** construida desde cero en Excel, incluyendo forecast de P&G, capital de trabajo, CAPEX, FCL, WACC y valoración por DCF.

El trabajo fue elaborado íntegramente por el autor, con modelado financiero propio en Excel y referenciando fuentes primarias como el reporte **10-K** de la compañía, la base de datos de **Aswath Damodaran (NYU)**, **Gurufocus**, **Datos Macro** y datos de mercado del **S&P 500**.

---

## 2. Sobre la Compañía — Hims & Hers Health, Inc.

**Hims & Hers** es una compañía de salud y bienestar fundada en **2017**, que opera bajo un modelo de negocio **B2C digital y personalizado**. Su propuesta de valor consiste en tratar condiciones de salud específicas —como caída de cabello, pérdida de peso, mal aliento, entre otros— adaptando los tratamientos a la fisiología individual de cada cliente, tanto para hombres (`hims.com`) como para mujeres (`forhers.com`).

Desde la perspectiva de inversión, la compañía presenta validez de mercado, métricas de crecimiento sólidas y un potencial de expansión significativo, razones por las cuales fue seleccionada como objeto de estudio.

---

## 3. Alcance y Metodología

| Dimensión | Detalle |
|---|---|
| **Período histórico analizado** | Fiscal Year 2023 y Fiscal Year 2024 |
| **Horizonte de proyección** | 5 años (2025–2029) |
| **Estados financieros cubiertos** | Balance General, P&G, Cash Flow Statement |
| **Métricas calculadas** | Razones de liquidez, endeudamiento, cobertura, rotación, rentabilidad, FCL, WACC, DCF, múltiplos |
| **Herramienta de modelado** | Microsoft Excel (elaboración propia) |
| **Fuentes primarias** | Reporte 10-K HIMS, Damodaran NYU, Gurufocus, Datos Macro, S&P 500 |

---

## 4. Parte I — Análisis de Estados Financieros 2023–2024

> 📎 Documento completo disponible en: `HIMS_ANALYSIS_BY_JUAN_SALAS.pdf`

### 4.1 Estado de Situación Financiera

**Estructura de Deuda y Apalancamiento**

La compañía inició el período con una **razón de endeudamiento del 22%**, incrementándola a **33% (0.48)** en 2024, soportada por un aumento de las **obligaciones financieras del 13.14%**. Este apalancamiento se explica por:

- Aumento de los **pasivos totales en un 138%** y los **pasivos corrientes en un 150%** frente al año anterior.
- El ítem de **ingresos diferidos** fue el de mayor crecimiento: **+874%**, reflejo de que un gran número de clientes paga por adelantado sus suscripciones.
- Pese al aumento de deuda, la compañía cuenta con capacidad para cubrirla: la **cobertura de intereses aumentó en promedio un 78.76%** frente al período anterior (estimada bajo los 3 métodos estándar).
- La **razón corriente** se situó en **1.79** y la **prueba ácida en 1.5**, disminuyendo un **51.6%** y **60.5%** respectivamente.

**Gestión de Inventario y Capital de Trabajo**

- Los **inventarios aumentaron un 187%** en 2024, respondiendo al compromiso de entrega de los ingresos diferidos.
- La **rotación de inventario** pasó de **150 a 185 días** (disminuyendo un 16% en frecuencia, de 2.32 a 1.95 veces al año).
- Las **cuentas por pagar (CxP)** aumentaron un **112%**, rotando **2.1 veces al año** (cada 171 días en 2024).
- Las **cuentas por cobrar (CxC)** aumentaron un **44%** en 2024, con una rotación de **47 veces al año (cada 7.6 días)**, siendo un **16% más eficientes** en cobro respecto a 2023.

**Otros movimientos relevantes del Balance**

- El **efectivo aumentó un 128%**, favorecido por el mayor endeudamiento y los ingresos anticipados.
- Se liquidó el **36% de las inversiones a corto plazo**.
- Desaparecieron dos partidas de deuda: un **Earn-out pagadero a corto plazo** y **Otros pasivos a largo plazo**.

---

### 4.2 Estado de Pérdidas y Ganancias

- El **KTNO aumentó un 148%** frente a un crecimiento de ventas del **69%**, señal de posible **destrucción de valor** operativo.
- El **margen bruto se redujo 3 puntos porcentuales**, situándose en **79%**, dado que el **COGS creció un 93%**, por encima del crecimiento de ingresos.
- El aprovechamiento de las **pérdidas fiscales del 2023** permitió un aumento del **beneficio por impuestos diferidos del 2.651%**.
- La **utilidad neta del ejercicio fue del 9%** en 2024, con un crecimiento del **438%** frente a 2023.
- El **EBITDA aumentó un 496%** y el **EPS (Earnings per Share) llegó a $0.58 USD por acción** (+627% frente al año anterior).

---

### 4.3 Estado de Flujos de Caja

El Cash Flow Statement de 2024 revela la cara más dinámica del año: una compañía que generó caja de forma operativa con fuerza, pero que simultáneamente la comprometió de forma agresiva en decisiones de inversión y financiamiento.

**Flujo Operativo — principales movimientos:**

| Concepto | Variación YoY | Impacto en Caja |
|---|---|---|
| Ingresos diferidos | +979% | +$67M |
| Ejercicio de opciones sobre acciones | +1.048% | +$26M |
| Aumento de cuentas por pagar | +497% | +$43M |
| Reversión beneficio por impuestos diferidos | +474.123% | Salida significativa |
| Aumento de inventario | +4.513% | -$40M |

El crecimiento de los **ingresos diferidos (+$67M)** fue el principal motor de caja operativa del período: los clientes están pagando por adelantado, lo que no solo genera liquidez inmediata sino que también actúa como indicador de fidelización y confianza en el modelo de suscripción. En la misma dirección, el **ejercicio de opciones sobre acciones generó +$26M**, lo que refleja la importancia de tener equipos financieros activos en la gestión del equity. El aumento de **CxP en +$43M** también contribuyó positivamente, aunque su crecimiento desproporcionado frente a las ventas merece seguimiento en períodos futuros.

En sentido contrario, el **aumento de inventario representó una salida de -$40M**, directamente relacionado con el compromiso de entrega de los ingresos diferidos ya cobrados. Este movimiento, si bien operativamente justificado, es el reflejo más claro de la tensión entre crecimiento de ventas y eficiencia de capital de trabajo.

**Flujo de Financiamiento — decisión más relevante:**

La **recompra de acciones por $83M USD** (+4.054% frente a 2023) es la salida de efectivo más significativa del período. Si bien envía una señal positiva al mercado sobre la confianza de la dirección en el valor de la acción, su magnitud en un año donde aún se consolidan los márgenes de rentabilidad genera tensión sobre la liquidez disponible y cuestiona su priorización frente a inversiones en eficiencia operativa.

**Ciclo de Caja:**

- El **ciclo de caja se situó en 21 días**, aumentando un **452%** frente al período anterior.
- Este aumento indica que la compañía tarda considerablemente más tiempo en convertir su inversión en inventario en efectivo recuperado, una señal de alerta que debe leerse en conjunto con el crecimiento del inventario y la desaceleración en su rotación.

---

### 4.4 Rentabilidad y Crecimiento

- El **ROE (Return on Equity) mejoró un 135%** frente al período anterior, alcanzando el **26%**.
- La **tasa interna de crecimiento sostenible** se sitúa en **17.81% YoY**, incrementándose en un **433.78%** gracias a los resultados del 2024.

---

## 5. Parte II — Forecast Financial Statements 5Y (2025–2029)

> 📎 Documento completo disponible en: `FORECAST_HIMS_ANALYSIS_BY_JUAN_SALAS.pdf`

### 5.1 Etapa 1 — Proyección del Estado de Resultados

La proyección de ingresos se construyó con tasas de crecimiento decrecientes a partir del año 1, para dotar de mayor credibilidad a las estimaciones:

| Año | Tasa de Crecimiento | Ventas Proyectadas |
|---|---|---|
| Año 1 (2025) | 26.40% | $1,168,128 |
| Año 2 (2026) | 20.89% | $1,221,409 |
| Año 3 (2027) | 16.52% | $1,267,135 |
| Año 4 (2028) | 13.07% | $1,305,811 |
| Año 5 (2029) | 10.34% | $1,338,122 |

- **Utilidad bruta proyectada:** 80.72%, manteniéndose estable durante el horizonte.
- **CAGR de ventas, COGS y gastos operativos:** 2.75% durante los 5 períodos.
- Los **gastos operativos representan en promedio el 80% de los ingresos**, lo que presiona significativamente la rentabilidad.
- **Utilidad Operativa proyectada:** apenas el **0.72%** sobre ingresos.
- **EBITDA proyectado:** **0.72%**, dado que no se incluyeron estimaciones de depreciación en el modelo.

---

### 5.2 Etapa 2 — Capital de Trabajo y Métricas Operativas

Todos los ítems de capital de trabajo se proyectaron con el mismo **CAGR del 2.75% YoY**:

| Concepto | Año 1 | Año 5 |
|---|---|---|
| CxC | $24,646 | $28,233 |
| Inventario | $115,516 | $132,326 |
| CxP | $107,042 | $122,620 |
| KTNO | $33,120 | $37,939 |
| NOPAT | $5,467 | $6,262 |
| Impuestos | $2,944 | $3,372 |

**Observaciones clave:**

- **Inventario:** Aunque crece con el CAGR proyectado del 2.75%, lo ideal sería que su crecimiento sea en menor medida al de las ventas, incrementando la rotación y evitando inventario inmovilizado.
- **CxC y CxP:** Su crecimiento es positivo en el contexto de mayor volumen de ventas.
- **KTNO:** Su mejora está condicionada a una gestión de inventarios más eficiente.
- **NOPAT:** Representa únicamente el **0.47% de los ingresos**, evidenciando la baja utilidad operativa derivada de los elevados gastos operativos.
- **Impuestos proyectados:** Se estiman en el **0.25% sobre ventas**.

---

### 5.3 Etapa 3 — CAPEX y Flujo de Caja Libre (FCL)

La estrategia de CAPEX busca soportar el crecimiento sostenido de Hims & Hers:

| Concepto | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 |
|---|---|---|---|---|---|
| CAPEX ($) | — | $54,312 | $25,971 | $23,942 | $21,418 |
| % del CAPEX sobre ingresos | — | 17% | 8% | 8% | 7% |
| Capacidad productiva utilizada | 33% | 50% | 59% | 66% | 73% |
| FCL ($) | ($27,653) | ($83,226) | ($55,968) | ($54,854) | ($53,095) |

- La **capacidad productiva pasa del 33% al 73%** en 5 años, un crecimiento promedio del **10.08% YoY**.
- Este paso del 33% al 73% implica un **requerimiento de capital de aproximadamente $125 millones de dólares** al cabo de la proyección.
- Los **FCL son consistentemente negativos**, con un deterioro promedio del **13.94% YoY**, lo cual constituye un **indicador de destrucción de valor**, agravado por el aumento del KTNO por encima del crecimiento de ventas.

> **Nota metodológica:** Los flujos de caja negativos responden en parte a que el período 2023–2024 (base del análisis) no permite capturar completamente la tendencia de largo plazo de los FCL, dado que 2023 fue un año en rojo y 2024 un año de fuerte crecimiento puntual.

---

### 5.4 Etapa 4 — Estimación del WACC

El WACC fue estimado desde sus componentes fundamentales, contrastado con la referencia de **Gurufocus (20.48%)**:

| Componente | Valor | Fuente |
|---|---|---|
| **Kd** (costo de deuda) | 6.53% | Reporte 10-K de HIMS |
| **Ke** (costo de capital propio) | 12.30% | CAPM (ver detalle abajo) |
| Deuda / Activo | 32.62% | Elaboración propia |
| Patrimonio / Activo | 67.38% | Elaboración propia |
| Tasa impositiva | 25.00% | Supuesto fiscal |
| **WACC estimado** | **9.88%** | Elaboración propia |
| WACC industria (referencia) | 8.24% | Gurufocus |
| WACC mercado global (referencia) | 8.35% | Gurufocus |

**Detalle del cálculo del Ke (CAPM):**

| Variable | Valor | Fuente |
|---|---|---|
| Tasa libre de riesgo (10Y US Treasury) | 4.45% | Mercado |
| Beta sectorial | 0.94 | Base de datos NYU — Damodaran |
| Prima de riesgo país (EMBI US) | 1.86% | Datos Macro |
| Rendimiento esperado del mercado E_r(m) | 10.82% | S&P 500 últimos 10 años anualizado (cierre 16/05) |

**Resultado:** El WACC propio de **9.88%** se sitúa un **16.62% por encima del WACC de la industria** y un **15.51% por encima del WACC del mercado global**, reflejando el perfil de riesgo diferencial de HIMS.

---

### 5.5 Valoración por DCF y Múltiplos

**Flujos de Caja Descontados:**

| Período | FCL Descontado |
|---|---|
| Año 1 | ($25,166) |
| Año 2 | ($68,929) |
| Año 3 | ($42,184) |
| Año 4 | ($37,626) |
| Año 5 | ($33,144) |
| **Suma FCL descontados** | **($207,048)** |

**Valoración:**

| Métrica | Valor |
|---|---|
| Valor Continuidad (VC) | ($48,319) |
| **Enterprise Value (EV)** | **($255,367)** |
| Pasivo Financiero | $11,345 |
| Caja | $220,584 |
| **Valor Patrimonial (VP)** | **($46,128)** |

**Múltiplos de Valoración:**

| Múltiplo | Resultado | Interpretación |
|---|---|---|
| EV / EBITDA | -30.36x | Negativo por EV negativo |
| EV / Libros | -$0.54 | Negativo por EV negativo |
| **PEG** | **-0.17** | Cercano a 0; señales de subvaloración relativa |

> El **PEG de -0.17**, al estar próximo a 0 y considerando que valores superiores a 1.2 indican sobrevaluación (tesis de Peter Lynch), sugiere indicios de que la acción podría estar **algo infravalorada** en el contexto actual, a pesar de los múltiplos negativos.

---

## 6. Conclusiones y Recomendaciones

El análisis en su conjunto permite una lectura desde **cuatro perspectivas complementarias**:

**1. Perspectiva de proyección — Bear Case**
Los resultados proyectados responden a un escenario conservador (*bear case*), dado que la base histórica usada (2023–2024) incluye un año de pérdidas y uno de crecimiento extraordinario puntual. Se recomienda **esperar 1–2 años adicionales** para contar con una base más robusta que permita proyecciones con mayor fiabilidad.

**2. Perspectiva de eficiencia operativa — Gastos Operativos**
Los gastos operativos representan en promedio el **80% de los ingresos**, siendo el marketing el rubro más representativo. Si bien este gasto es estructural al modelo de negocio, la pregunta relevante no es si invertir en marketing, sino **¿cuán efectivo dejó de ser en 2024 mientras se invirtió tal cantidad?** Se recomienda mejorar el **retorno sobre la inversión en marketing (ROI)**, de modo que la misma inversión genere mayor crecimiento en ventas, mejore la eficiencia de retorno y se vea reflejada en los ingresos anuales.

**3. Perspectiva de gestión de activos — Inventario**
El aumento del inventario debe ser **proporcionalmente menor al crecimiento de ventas**, evitando inmovilización de capital. Una gestión más eficiente del inventario tendría un impacto directo y positivo sobre el KTNO y el FCL.

**4. Perspectiva fiscal — Beneficio Tributario**
Los resultados positivos de 2024 estuvieron respaldados en parte por un **beneficio fiscal extraordinario**, producto del aprovechamiento de las pérdidas de 2023. La tributación estándar de la compañía es del **21% fijo + ~4% variable**. Se recomienda monitorear la **vigencia de estos beneficios fiscales** en los próximos períodos para no sobreestimar la rentabilidad futura.

**5. Perspectiva financiera — Endeudamiento y Liquidez**
Con un WACC propio ligeramente superior al de su industria, la compañía debe mantener **niveles de endeudamiento saludables** para preservar liquidez y solvencia. El reciente levantamiento de **$1 billón de dólares** (incluyendo $870M en una **nota convertible al 0% de interés**) es una señal positiva para su estructura de capital en el corto y mediano plazo.

---

> **Proyección hipotética:** De aplicarse los ajustes señalados —eficiencia en marketing, gestión de inventarios, consolidación del crecimiento y expansión continua **innovando con IA**— 2025 debería ser el año en que HIMS se convierta en **una acción cotizando en 3 dígitos**.

---

## 7. Limitaciones del Modelo

Todo modelo financiero implica supuestos. Reconocerlos no debilita el análisis, lo hace más riguroso. Las principales limitaciones de este trabajo son:

**1. Base histórica de solo 2 períodos**
El forecast se construyó sobre los estados financieros de 2023 y 2024 únicamente. Dos períodos son insuficientes para capturar ciclos completos de negocio: 2023 fue un año en rojo y 2024 un año de crecimiento extraordinario, lo que dificulta establecer una tendencia estructural confiable. Se requieren al menos 3–5 años de historia para reducir el sesgo de proyección.

**2. CAGR único aplicado a múltiples variables**
Se utilizó un CAGR del 2.75% de manera uniforme para ventas, COGS, gastos operativos, CxC, CxP e inventario. En la realidad, cada uno de estos rubros tiene dinámicas propias. Esta simplificación, si bien metodológicamente válida a nivel académico, puede subestimar o sobreestimar la variabilidad individual de cada ítem.

**3. Ausencia de estimaciones de depreciación**
Al no contar con datos suficientes para proyectar la depreciación, el EBITDA proyectado equivale a la Utilidad Operativa (0.72%). En un contexto donde se está aumentando el CAPEX de forma significativa, la depreciación futura podría impactar materialmente los resultados reportados.

**4. Supuesto fiscal simplificado**
La tasa impositiva se fijó en 25% de forma uniforme, sin modelar la extinción del beneficio fiscal extraordinario aprovechado en 2024 (producto de las pérdidas de 2023). Este beneficio fue un factor determinante en los resultados positivos del último año y su desaparición podría presionar los márgenes netos de forma considerable en períodos futuros.

**5. FCL negativos como señal — no como sentencia**
Los flujos de caja libre negativos proyectados no deben interpretarse de forma aislada como destrucción de valor irreversible. Son en parte consecuencia de una etapa de inversión agresiva (CAPEX) y de una base histórica que no refleja aún la madurez operativa de la compañía. Su lectura correcta es en conjunto con el crecimiento de ventas, la expansión de capacidad productiva y el horizonte estratégico de largo plazo.

---

## 8. Contexto Macroeconómico

El análisis incorpora variables del entorno macroeconómico que condicionan tanto el desempeño de la compañía como el atractivo de la inversión:

- **Alianzas estratégicas:** HIMS ha firmado acuerdos con **Novo Nordisk** y tiene perspectivas de alianza con **Eli Lilly**, lo que le permitirá seguir posicionándose como la compañía con productos de alta calidad a mejor precio frente a sus pares.
- **Ventaja competitiva en precio:** Las políticas MAGA orientadas a la reducción forzada de precios de medicamentos afectan especialmente a distribuidores en canales físicos, lo que representa una **ventaja comparativa para HIMS**, con distribución 100% digital.
- **Levantamiento de capital:** Este 2025 la compañía tiene acceso a **$1 billón de dólares**, de los cuales **$870M corresponden a una nota convertible al 0% de interés**, lo que le da un margen de maniobra considerable para ejecutar su plan de crecimiento sin comprometer su costo de deuda.
- **Riesgos macroeconómicos a monitorear:**
  - Posible recesión derivada del downgrade crediticio de EE.UU. por parte de Moody's.
  - Baja en la confianza del consumidor y récord de impago en deudas de tarjetas de crédito.
  - Costo de vida de un hogar en máximos históricos, inflación sostenida e inacción de la FED.
  - Reanudación de aranceles tras la pausa de 90 días.

Todo ese estrés macroeconómico tiene una ironía implícita: la ansiedad financiera, el sedentarismo, el insomnio, la caída de cabello o la impotencia que puede generar una recesión son exactamente las condiciones que Hims & Hers trata. Al final del día, si el mercado colapsa, la demanda de sus productos podría no hacerlo. **Win-win.**

---

## 9. Fuentes y Herramientas

| Fuente / Herramienta | Uso |
|---|---|
| **Reporte 10-K — Hims & Hers Health** | Datos financieros históricos y Kd |
| **Aswath Damodaran — NYU Database** | Beta sectorial y prima de riesgo del sector salud |
| **Gurufocus** | Referencia de WACC industria y mercado |
| **Datos Macro** | Prima de riesgo país (EMBI US vs. Alemania) |
| **S&P 500** | Rendimiento esperado del mercado (10 años anualizado) |
| **Microsoft Excel** | Modelado financiero completo (elaboración propia) |

---

## 10. Skills Demostradas

Este trabajo evidencia competencias aplicadas en las siguientes áreas:

- `Análisis de estados financieros` — Balance General, P&G y Cash Flow
- `Valoración de empresas` — DCF, WACC, múltiplos (EV/EBITDA, EV/Libros, PEG)
- `Modelado financiero en Excel` — Proyecciones, CAGR, CAPEX, KTNO, NOPAT, FCL
- `Análisis de ratios` — Liquidez, endeudamiento, cobertura, rotación, rentabilidad
- `Lectura e interpretación de reportes 10-K`
- `Uso de fuentes de datos financieros` — Damodaran, Gurufocus, Datos Macro
- `Redacción técnica financiera` en español e inglés
- `Pensamiento crítico aplicado` — Identificación de señales de creación y destrucción de valor

---

## 11. Autor

**Juan Carlos Salas Rojas**  
Estudiante de Finanzas y Negocios Internacionales, de la Universidad de Manizales 
Bogotá, Colombia · 2025

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/(tu-perfil))
[![Email](https://img.shields.io/badge/Email-Contacto-red?style=flat&logo=gmail)](mailto:(tu-correo@email.com))

---

*Elaboración propia. Todos los modelos financieros fueron construidos en Excel por el autor. Las proyecciones son estimaciones académicas y no constituyen asesoría de inversión.*
