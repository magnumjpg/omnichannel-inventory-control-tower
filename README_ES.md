# Torre de Control de Inventario Omnicanal

*Asignación multieslabón y des-censurado de demanda para un ciclo semanal de S&OP.*

[![CI](https://github.com/magnumjpg/omnichannel-inventory-control-tower/actions/workflows/tests.yml/badge.svg)](https://github.com/magnumjpg/omnichannel-inventory-control-tower/actions/workflows/tests.yml) ![Python](https://img.shields.io/badge/python-3.11+-1E3A5F?style=flat-square) [![License](https://img.shields.io/badge/license-MIT-64748B?style=flat-square)](LICENSE) [![Datos](https://img.shields.io/badge/datos-cat%C3%A1logo%20sint%C3%A9tico-4A5568?style=flat-square)](#4-contrato-de-datos-sintéticos)

**Español** · [English](README.md) · [Método](METHOD.md) · [Registro de decisiones](DECISIONS.md) · [Fuentes de diagramas](assets/diagrams/README.md)

**Un motor semanal de S&OP que decide cuál es la demanda real, dónde debe estar el stock y qué envía la fábrica, con cada restricción auditable.**

*Catálogo sintético de 160 SKU · snapshot 2026-10-25 · semilla 42 · USD · un ciclo oceánico semanal en 20' GP · 65 tests*

---

## De un vistazo

- **Pregunta:** ¿cuál es la demanda real cuando los quiebres de stock censuran las ventas, cuánto inventario debe estar en FBA frente al 3PL, qué debe enviar la fábrica y qué debe removerse antes del acantilado de inventario envejecido?
- **Datos:** un catálogo sintético determinista de 160 SKU hijos en seis familias de accesorios de viaje (`seed=42`), con la tarifa de Amazon de 2026 como input de política.
- **Método:** estimación de demanda consciente de la censura, stock de seguridad en dos eslabones con escudo de tarifas, reconciliación de MOQ por SKU y contenedor, y auditoría de payback de remociones; libro Excel de seis pestañas con 8.048 fórmulas vivas.
- **Resultado:** 11.450 unidades (147 cartones) pasan de 3PL a FBA; el PO de fábrica es de 38.750 unidades (461 cartones, 26,910 CBM); el 20' GP seleccionado carga 28,770 de 28,8 CBM (99,9%) con 41.850 unidades; la exposición a tarifas a 30 días en el peor caso es de 3.442 $.
- **Advertencia:** cada transacción y saldo es sintético; las tarifas son inputs de política que deben contrastarse con la tarifa vigente de Amazon; el libro requiere Excel 365 para `LET`, `XLOOKUP` y `CEILING.MATH`.

## Contenido

- [1. Línea base ejecutiva](#1-línea-base-ejecutiva)
- [2. Topología del sistema y flujo de datos](#2-topología-del-sistema-y-flujo-de-datos)
- [3. Inicio rápido](#3-inicio-rápido)
- [4. Contrato de datos sintéticos](#4-contrato-de-datos-sintéticos)
- [5. Resumen del motor de decisión](#5-resumen-del-motor-de-decisión)
- [6. Unit economics](#6-unit-economics-fba-sano-vs-fba-penalizado-vs-shopify-dtc)
- [7. Libro Excel de firma](#7-libro-excel-de-firma)
- [8. Estructura del repositorio](#8-estructura-del-repositorio)
- [9. Reproducibilidad y pruebas](#9-reproducibilidad-y-pruebas)
- [10. Supuestos y límites](#10-supuestos-y-límites)
- [11. Documentación](#11-documentación)
- [Licencia](#licencia)
- [Autor](#autor)

Este repositorio implementa un motor semanal de decisiones S&OP que responde cuatro preguntas operativas con aritmética auditable:

1. **¿Cuál es la demanda real?** Las ventas están censuradas por los quiebres de stock, por lo que las unidades observadas subestiman la demanda. Un estimador consciente de la censura reconstruye la velocidad latente y se puntúa sobre nueve cortes walk-forward.
2. **¿Cuánto inventario debe estar en FBA y cuánto en el 3PL?** El stock de seguridad estocástico se reparte entre dos eslabones, con un escudo de política que mantiene FBA por encima del umbral de 28 días de la tarifa de bajo inventario de Amazon.
3. **¿Qué debe enviar la fábrica esta semana?** Los MOQ por SKU, el piso agregado de 5.000 unidades, la granularidad de cartón y el tope de 135 días de DOS se concilian antes de llenar un contenedor 20' GP.
4. **¿Qué debe removerse o rebajarse antes del acantilado de inventario envejecido?** El payback de remoción se compara con el recargo mensual por antigüedad; solo se recomiendan remociones económicamente justificadas.

La salida es un **libro Excel 365 de seis pestañas gobernado por el motor, con aritmética viva**, un briefing ejecutivo en Markdown, artefactos CSV/JSON procesados y una **suite de 65 tests de pytest** que fija la matemática y la estructura del libro.

El catálogo sintético modela una marca ficticia de organización de viaje, **Northbound Supply Co.**: packing cubes, bolsas de compresión, neceseres, organizadores tecnológicos, bolsas para calzado y bolsas de lavandería. Cada cifra es reproducible sin depender de los datos de producto de una empresa real.

## 1. Línea base ejecutiva

La corrida incluida es determinista. Estos son los KPI que produce `python main.py --run-all`:

| KPI | Línea base | Interpretación |
| :--- | ---: | :--- |
| FNSKU hijos | 160 | 6 familias padre, matriz completa tamaño × color × herraje |
| Disponible en FBA | 19.980 u | Inventario vendible en Amazon al snapshot |
| En mano en 3PL | 35.827 u | Buffer doméstico aguas arriba |
| FNSKU con HDoS < 14d | 53 | Banda operativa de quiebre; ver nota de escenarios |
| Banda de tarifa 14–28d no exenta | 8 | Ventana de 30 días; el modelo de cobro usa max(30d, 90d) |
| FNSKU en acantilado (>270d) | 2 | Stock expuesto a los tramos de $5,45+ |
| Transferencia 3PL → FBA | 11.450 u / 147 cartones | Múltiplos exactos y seguros por edad |
| PO base de fábrica | 38.750 u / 461 cartones / 26,910 CBM | Antes del top-up Tier A |
| Contenedor | FCL 20' GP · 28,770 / 28,8 CBM · 99,9% | 492 cartones / 41.850 unidades cargadas |
| MOQ agregado del PO | CUMPLIDO | ≥ 5.000 unidades |
| Exposición a tarifa (30d, peor caso) | $3.442,00 | Cota superior: todas las unidades transferidas se venden dentro de la banda |
| AIS mensual proyectado | $38,63 | Recargo por antigüedad 2026 |
| Recomendaciones de remoción | 2 | Payback ≤ 12 meses |

**Nota sobre escenarios.** El generador inyecta **exactamente 3 SKU críticos (<14d HDoS), 4 en banda de penalización (14–28d) y 2 en acantilado (>270d)** en `generation_truth.csv`. El KPI operativo “FNSKU con HDoS < 14d = 53” cuenta todos los SKU cuya posición simulada al snapshot queda bajo 14 días, incluidos SKU de cola larga que no son escenario; no es el conteo de inyección. Los conteos de inyección están fijados por `test_scenario_injection_is_exactly_three_four_two`.

## 2. Topología del sistema y flujo de datos

Dos diagramas describen el mismo sistema. El primero es la **red física multi-eslabón**: un carril de reposición largo e incierto que alimenta un punto de desacople doméstico, el cual luego sirve a Amazon FBA y Shopify DTC con lead times y regímenes de tarifas distintos. El segundo es el **contrato computacional**: seis feeds crudos, un estimador consciente de la censura, dos eslabones de planificación y los artefactos que firma un operador.

### 2.1 Topología física multi-eslabón

```mermaid
flowchart LR
    subgraph UP["Nivel 2 - empuje aguas arriba"]
        direction TB
        F["Fábrica<br/>Shenzhen / Ningbo<br/>MOQ 300-500 u"]
        O["FCL oceánico 20' GP<br/>28,8 CBM<br/>L2 75 d +/- 10 d"]
        F -->|"PO exacto<br/>en cartones"| O
    end
    subgraph MID["Punto de desacople"]
        direction TB
        T["3PL doméstico<br/>35.827 u en mano"]
    end
    S["Shopify DTC<br/>pick / pack / post"]
    subgraph DOWN["Nivel 1 - tracción aguas abajo"]
        direction TB
        A["Amazon FBA<br/>19.980 u disponibles<br/>L1 14 d +/- 3 d"]
        LF["Tarifa de bajo inventario<br/>HDoS < 28 d"]
        AF["Recargo por antigüedad<br/>acantilado en el día 271"]
        A -.->|"exposición"| LF
        A -.->|"exposición"| AF
    end
    O -->|"manifiesto de contenedor<br/>+ ETA al 3PL"| T
    T -->|"transferencia semanal<br/>11.450 u / 147 cartones"| A
    T -->|"asignación DTC"| S
    S -->|"parcel"| DC["Cliente DTC"]
    A -->|"parcel"| AC["Cliente Amazon"]

    classDef upstream fill:#1A365D,stroke:#1A365D,color:#FFFFFF
    classDef decouple fill:#4A5568,stroke:#4A5568,color:#FFFFFF
    classDef pull fill:#EBF0F6,stroke:#1A365D,color:#1A365D
    classDef fee fill:#FFFFFF,stroke:#C53030,color:#742A2A
    classDef customer fill:#FFFFFF,stroke:#A0AEC0,color:#2D3748
    class F,O upstream
    class T decouple
    class A,S pull
    class LF,AF fee
    class AC,DC customer
```

*Diagrama 1. La red física multi-eslabón: un carril de fábrica que se mide en meses, un punto de desacople en un 3PL doméstico y dos carriles de pull con lead times y regímenes de tarifas distintos. Exportes estáticos: [SVG](assets/diagrams/topology-es.svg) · [PNG](assets/diagrams/topology-es.png) · [Fuente Mermaid](assets/diagrams/topology-es.mmd).*

Los dos carriles corren con relojes deliberadamente distintos. El carril de fábrica es una decisión **push** tomada con un lead time medio de 75 días y una desviación de 10 días; la dominan los MOQ, la granularidad de cartón maestro y el volumen del contenedor. El carril FBA es una decisión **pull** con un lead time medio de 14 días y una desviación de 3 días; la dominan el umbral de 28 días de Amazon y el tope de 120 días de DOS post-transferencia. El 3PL se sitúa entre ambos como punto de desacople: absorbe la irregularidad de la fábrica y agrupa la demanda DTC, mientras FBA retiene solo el inventario que puede venderse antes de convertirse en pasivo de tarifas.

### 2.2 Flujo de datos y de decisión

```mermaid
flowchart TD
    subgraph RAW["data/raw - seis feeds reproducibles"]
        direction LR
        C1["catalog_master.csv"]
        C2["amazon_fba_inventory.csv"]
        C3["shopify_sales_report.csv"]
        C4["warehouse_3pl_stock.csv"]
        C5["daily_sales_history.csv"]
        C6["open_purchase_orders.csv"]
    end
    G["Puertas de ingesta<br/>claves, signos, exactitud de cartón, tau en [0,1]"]
    U["Des-censurado<br/>días activos -> fallback creciente"]
    M["Buffers multi-eslabón<br/>SS1 / SS2, escudo, ROP / Smax"]
    K["Conciliación de MOQ<br/>piso agregado de 5.000 u"]
    N["Knapsack greedy 20' GP<br/>velocidad Tier A, tope de 135 días"]
    A["Auditoría de tarifas<br/>bajo inventario, antigüedad, payback"]
    X["Libro Excel 365<br/>outputs/"]
    B["Briefing ejecutivo<br/>outputs/"]

    RAW --> G --> U --> M
    M --> K --> N
    M --> A
    N --> X
    A --> X
    N --> B
    A --> B

    classDef raw fill:#F7FAFC,stroke:#A0AEC0,color:#2D3748
    classDef gate fill:#1A365D,stroke:#1A365D,color:#FFFFFF
    classDef engine fill:#EBF0F6,stroke:#1A365D,color:#1A365D
    classDef pack fill:#4A5568,stroke:#4A5568,color:#FFFFFF
    classDef fee fill:#FFFFFF,stroke:#C53030,color:#742A2A
    classDef output fill:#E6FFFA,stroke:#2C7A7B,color:#234E52
    class C1,C2,C3,C4,C5,C6 raw
    class G gate
    class U,M,K engine
    class N pack
    class A fee
    class X,B output
```

*Diagrama 2. El contrato computacional: seis feeds crudos atraviesan las compuertas de ingesta, el des-censurado y los buffers de dos eslabones, y de ahí pasan a la reconciliación de MOQ, el empaque del contenedor y la auditoría de tarifas que alimentan el libro y el briefing. Exportes estáticos: [SVG](assets/diagrams/data-flow-es.svg) · [PNG](assets/diagrams/data-flow-es.png) · [Fuente Mermaid](assets/diagrams/data-flow-es.mmd).*

Cada número derivado en `outputs/` es reproducible a partir de los seis feeds crudos más `src/config.py`. `generation_truth.csv` queda fuera de este camino a propósito: contiene las etiquetas de escenario inyectadas solo para validación y ningún módulo de producción lo lee.

## 3. Inicio rápido

### Requisitos

- Python **3.11+**
- Excel **Microsoft 365** para abrir el libro con recálculo de `LET` / `XLOOKUP` / `CEILING.MATH`
- No se requieren servicios externos, credenciales, bases de datos ni archivo `.env`

### Instalar y ejecutar

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

# Refresco semanal canónico: feeds -> motor -> briefing -> libro
python main.py --run-all

# Puerta de calidad
python -m pytest -q
```

En macOS/Linux, active con `source .venv/bin/activate` y ejecute los mismos comandos.

### Modos de CLI

| Comando | Qué hace |
| :--- | :--- |
| `python main.py --generate-data` | Regenera los seis CSV ERP crudos y `generation_truth.csv` con semilla 42 |
| `python main.py --run-pipeline` | Ejecuta des-censurado, buffers multi-eslabón, conciliación de MOQ, knapsack y auditoría de tarifas; escribe `data/processed/` |
| `python main.py --export-excel` | Reconstruye el libro de seis pestañas desde una corrida fresca |
| `python main.py --run-all` | Todo lo anterior más el briefing ejecutivo |
| `python -m src.diagnostics.estimator_backtest` | Puntúa cuatro estimadores en nueve cortes walk-forward contra la demanda latente; escribe `data/processed/estimator_backtest.csv` |
| `python main.py --help` | Referencia completa de argumentos |

`--seed` cambia la semilla del generador (por defecto 42). `--quiet` suprime el resumen de KPI en consola, pero escribe los artefactos.

### Salidas

```text
data/raw/                         seis feeds ERP reproducibles
data/processed/                   demanda, plan FBA, PO fábrica, manifiesto,
                                  auditoría de tarifas, verdad de generación,
                                  exec_summary.json, container_plan.json
outputs/
  Weekly_Operations_Replenishment_Model.xlsx   libro de firma (decisiones del motor + aritmética viva)
  Weekly_Executive_Briefing.md                 briefing ejecutivo de una página
```

## 4. Contrato de datos sintéticos

El generador produce un esquema relacional coherente. Cada feed es determinista para una semilla dada y cada clave foránea resuelve a `catalog_master.sku_id`.

| Feed | Grano | Campos clave |
| :--- | :--- | :--- |
| `catalog_master.csv` | 1 fila por FNSKU hijo | `sku_id`, `parent_sku_id`, dimensiones, `abc_xyz_tier`, especificación de cartón/MOQ, costos, `parent_stationary_share` |
| `amazon_fba_inventory.csv` | 1 fila por FNSKU al snapshot | disponible, transferencia a FC, inbound, HDoS 30/90d, cinco buckets de edad, ventas de 7d |
| `shopify_sales_report.csv` | 1 fila por línea de pedido DTC | timestamp, SKU, cantidad, precio bruto, descuento, estado de fulfillment |
| `warehouse_3pl_stock.csv` | 1 fila por FNSKU al snapshot | en mano, cartones sellados, unidades sueltas, asignación DTC |
| `daily_sales_history.csv` | 1 fila por SKU × canal × día | inventario inicial/final, ventas observadas, flag de quiebre, peso de exposición τ |
| `open_purchase_orders.csv` | 1 fila por línea de PO abierta | unidades ordenadas/abiertas, estado, modo de flete, ETA al 3PL |
| `generation_truth.csv` | solo validación | media diaria verdadera, demanda latente, flags de escenario y días objetivo |
| `demand_unconstrained.csv` | 1 fila por SKU hijo | `naive_30d`, `mu_active`, `mu_cs`, `baseline_90d`, `baseline_365d`, `mu_unconstrained` enviado, `sigma_unconstrained`, velocidades DTC y global |
| `estimator_backtest.csv` | 1 fila por corte × estimador | sesgo, WAPE, APE mediano y métricas del subconjunto agotado; lo produce el backtest de diagnóstico, el pipeline nunca lo lee |

### Parámetros de diseño

- **Historia:** 365 días; snapshot **2026-10-25**.
- **Catálogo:** 160 FNSKU hijos en 6 familias padre: P01 Aero Packing Cubes (36), P02 Vault Compression Bags (36), P03 Transit Toiletry Kits (36), P04 Grid Tech Organizers (24), P05 Cabin Shoe Bags (16), P06 Mesh Laundry Bags (12).
- **Matriz 4-D:** tamaños S/M/L en P01–P03 con **12% / 52% / 36%**; Compact/Large en P04 (60/40); Standard/Large en P05 (65/35); S/M/L en P06 (25/45/30). Seis colores con **38% / 24% / 14% / 11% / 8% / 5%** en P01–P04 y cuatro en P05–P06. Herraje: zip estándar 68% / zip resistente al agua 32% (P01–P04), cordón 68% / zip 32% (P05), cordón 100% (P06).
- **Nota sobre el mix realizado:** los tiers ABC-XYZ se asignan por ranking de participación estacionaria ponderada por familia, no re-normalizando los pesos de diseño. Por eso el mix realizado se desvía de la matriz de diseño: en las tres familias hero de packing, la talla S es **6,3%** del volumen frente al 12% diseñado, Black es **46,5%** frente al 38% y Terracotta es **1,4%** frente al 5%, mientras el invariante de Pareto (top 30 SKU = **73,5%**) se cumple exactamente. Es una decisión de modelado deliberada: la asignación por tiers es la que produce el sesgo de Pareto que el motor debe gestionar, así que el catálogo no se re-estratifica ni se regeneran KPI para alinear cosméticamente el mix.
- **Pareto:** el 18,8% superior de SKU (30) genera **73,5%** del volumen; el CV de AX/AY se mantiene en el sobre 0,22–0,45 con 14–48 unidades/día.
- **Tiers:** AX 18 · AY 12 · BX 30 · BY 20 · CZ 80.
- **Cartones maestros:** P01/P02/P04 = 100 u; P03/P05/P06 = 50 u.
- **MOQ:** P01/P02/P03/P05 = 300 u; P04/P06 = 500 u. El piso agregado del PO es 5.000 u.
- **Inyección de escenarios:** 3 críticos, 4 en banda de penalización y 2 en acantilado, etiquetados solo en `generation_truth.csv`; los flags nunca se filtran a los feeds de producción.

La capa de ingesta rechaza claves duplicadas, SKU huérfanos, inventario negativo, flags de quiebre inválidos, τ fuera de `[0,1]`, cantidades que no son múltiplos de cartón y archivos faltantes. Ver `src/data/ingestion.py`.

## 5. Resumen del motor de decisión

El motor ejecuta cuatro etapas en `src/engine/`, con todas las ecuaciones y derivaciones documentadas en [`METHOD.md`](METHOD.md):

1. **Des-censurado de demanda (`unconstraining.py`):** trata las ventas observadas como un proceso Poisson adelgazado por la exposición diaria en stock $\tau_{it} \in [0,1]$. Si un SKU no tiene días activos en los últimos 30 días, el motor amplía la ventana (30d → 90d → 365d) antes de recurrir a la imputación por SKUs hermanos.
2. **Stock de seguridad en dos eslabones y escudo de tarifas (`multiechelon.py`):** combina la varianza de demanda y lead time en ambos carriles (3PL → FBA: 14 ± 3 días; fábrica → 3PL: 75 ± 10 días). Los SKUs principales no exentos llevan un escudo de 32 días en FBA (umbral de 28 días de Amazon + 4 días de colchón), y las transferencias redondean a cartones master sin superar el tope de 120 días de antigüedad.
3. **MOQ de fábrica y mochila de contenedor 20' GP (`container_knapsack.py`):** concilia los MOQ por SKU (300-500 u), el piso agregado de 5.000 unidades y el tope de 135 días de DOS, rellenando el volumen restante del contenedor con una mochila entera voraz sobre velocidad de margen por CBM en Tier A (**28,770 / 28,8 CBM, 99,9%**).
4. **Auditoría de tarifas y payback de remoción (`fee_audit.py`):** valora las tarifas 2026 de bajo inventario (3.442,00 $ de exposición máxima a 30 días) y recargos de inventario envejecido (38,63 $/mes), recomendando `EXECUTE REMOVAL` solo cuando el payback es ≤ 12 meses y `DISCOUNT 25% NOW` en caso contrario.

### Backtest del estimador (nueve cortes walk-forward)

Evaluado frente a la demanda latente previa al truncamiento (`python -m src.diagnostics.estimator_backtest`):

| Estimador | Sesgo medio | WAPE medio | Peor WAPE | WAPE en subconjunto censurado |
| :--- | ---: | ---: | ---: | ---: |
| **Escalera implementada (30d → 90d → 365d → hermanos)** | **+0,5%** | **1,1%** | **2,4%** | **39,5%** |
| Run-rate ingenuo (ventas / 30) | −4,5% | 4,5% | 15,3% | 100,0% |
| Mezcla de credibilidad κ=7 | +5,8% | 7,0% | 13,3% | 318,5% |
| Solo prior de hermanos | +6,3% | 10,3% | 25,3% | 318,5% |

La regla ingenua confunde los días de rotura de stock con demanda cero, y la mezcla κ=7 se dispara en SKUs agotados cuando toda la familia está sin stock. Ampliar la ventana de exposición antes de extrapolar reduce el WAPE del subconjunto censurado del 318,5% al 39,5%. Las derivaciones completas están en [`METHOD.md`](METHOD.md).
## 6. Unit economics: FBA sano vs FBA penalizado vs Shopify DTC

La política de inventario solo es defendible si está conectada con el margen de contribución. La tabla valora una unidad del producto insignia **P01 Aero Packing Cube** (MSRP \$40,00, FOB \$4,20, landed \$5,15) en tres estados operativos: FBA con días de suministro sanos, FBA dentro de la banda de penalización <14 días, y Shopify DTC despachado desde el 3PL.

| Línea del P&L unitario | FBA sano | FBA penalizado (<14d) | Shopify DTC |
| :--- | ---: | ---: | ---: |
| Precio de venta bruto (MSRP) | \$40,00 | \$40,00 | \$40,00 |
| Descuento promocional / bienvenida | \$0,00 | \$0,00 | −\$2,00 (5,0%) |
| **Ingreso neto realizado** | **\$40,00** | **\$40,00** | **\$38,00** |
| Costo FOB de fábrica | −\$4,20 | −\$4,20 | −\$4,20 |
| Flete oceánico, arancel, putaway 3PL | −\$0,95 | −\$0,95 | −\$0,95 |
| Transferencia LTL entrante a FBA | −\$0,45 | −\$0,45 | - |
| **Margen bruto tras COGS landed y entrada FBA** | **\$34,40** | **\$34,40** | **\$32,85** |
| Referral / comisión de pago | −\$6,00 (15%) | −\$6,00 (15%) | −\$1,40 (2,9% + \$0,30) |
| Pick, pack y fulfillment de salida | −\$3,15 (FBA small standard) | −\$3,15 (FBA small standard) | −\$6,20 (pick 3PL \$1,65 + franqueo \$4,55) |
| **Tarifa de bajo inventario** | \$0,00 | **−\$0,89** | N/A |
| Almacenaje mensual y recargo por antigüedad | −\$0,02 | −\$0,01 | −\$0,01 |
| Devoluciones y merma | −\$1,35 (8,8%) | −\$1,35 (8,8%) | −\$0,95 (6,2%) |
| Medios pagados / adquisición de cliente | −\$4,80 (12% TACoS) | −\$4,80 (12% TACoS) | −\$11,50 (CPA paid social) |
| **Beneficio de contribución neto por unidad** | **\$19,08** | **\$18,20** | **\$12,79** |
| **Margen de contribución** | **47,7%** | **45,5%** | **33,7%** |

**Registro de supuestos: qué es constante de política y qué es benchmark.**

- **De `src/config.py`:** referral de Amazon **15%** (`AMAZON_REFERRAL_RATE`), recargo de bajo inventario **\$0,89** a <14 días (`LOW_INVENTORY_FEE_US`), descuento de bienvenida DTC **5%** (`DTC_WELCOME_DISCOUNT`), comisión de pago DTC **2,9% + \$0,30** (`DTC_PAYMENT_FEE_RATE`, `DTC_PAYMENT_FIXED_FEE`). La tarifa es cero en el estado sano porque el HDoS efectivo está en o por encima de 28 días.
- **Del dossier de investigación, no de una constante de config:** fulfillment FBA **\$3,15/unidad** (small standard, ≤4 oz) y pick-and-post 3PL **\$6,20/unidad** (\$1,65 pick + \$4,55 franqueo). Son las dos únicas líneas de fulfillment que no están en `src/config.py`; se mantienen constantes entre los estados FBA para que la comparación aísle la **política de plataforma**, no la negociación con proveedores. El dossier de investigación subyacente se mantiene privado y no forma parte de este repositorio.
- **Otros benchmarks del dossier:** almacenaje/antigüedad \$0,02, \$0,01 y \$0,01; devoluciones 8,8%, 8,8% y 6,2%; adquisición 12% TACoS, 12% TACoS y un CPA de \$11,50. Son supuestos explícitos, no datos auditados.
- **Alcance:** contribución unitaria antes de overhead fijo, depreciación, FX y nómina corporativa. Se usa P01 porque es la familia de mayor volumen; otras familias tienen retail y landed distintos y moverían los niveles, no el ranking. Todos los porcentajes son sobre el MSRP bruto salvo el margen DTC, que se expresa sobre el ingreso neto realizado de \$38,00.

**Cómo leer el resultado.** Una semana dentro de la banda <14 días cuesta **\$0,88 por unidad**, o **4,6% de la contribución sana**; exactamente por eso la exposición de transferencia de esta semana es **\$3.442,00**. Ese es el valor económico del escudo de 32 días. Shopify DTC gana **\$6,29 menos por unidad** que FBA sano, pero la brecha no la causa solo el fulfillment: los medios pagados son **\$6,70 más altos** y el franqueo 3PL es **\$3,05 más alto**, compensados en parte por la ausencia del referral de 15%. Por lo tanto, DTC es una **decisión de mix de margen y propiedad del cliente**, mientras que el escudo FBA es **un seguro barato contra una penalización conocida y fechada**. El motor optimiza lo segundo; lo primero pertenece a la estrategia comercial.

## 7. Libro Excel de firma

`outputs/Weekly_Operations_Replenishment_Model.xlsx` contiene seis pestañas, cinco tablas de Excel, 21 controles de política con nombre y **8.048 fórmulas vivas** (Excel informa 8.070 porque cuatro rangos combinados heredan la fórmula de su celda ancla). El motor de Python es la única fuente de verdad para las decisiones de política: demanda no censurada, stock de seguridad, escudos de tarifa, ROP/S_max, objetivos de cartones seguros por edad y la asignación del contenedor se escriben como salidas del motor. El libro mantiene auditable la aritmética: unidades, CBM, exposición a tarifas, alertas, chequeos de MOQ/DOS y todos los agregados de KPI son fórmulas vivas sobre esas decisiones.

| Pestaña | Propósito | Fórmulas vivas representativas |
| :--- | :--- | :--- |
| `00_Exec_Control_Tower` | Cockpit de KPI, chequeos de integridad, registro de riesgos, control de aprobación | `COUNTA(tbl_Catalog[sku_id])`, `SUM`, `COUNTIF`, `CBM_20GP` |
| `01_Catalog_&_Parameters` | Catálogo de 160 SKU y controles de política (`B3:B12`, `F3:F12`) | Rangos con nombre que alimentan todo el libro |
| `02_Demand_Unconstraining` | Velocidad naive vs días activos vs hermanos vs pool de fallback, σ, uplift | Tasas naive y DTC en `G5`/`O5`, uplift y exposición en `T5:X5`; `K5` es la velocidad enviada por el motor (escalera `H5` → `Y5` → `J5`) |
| `03_FBA_Nivel1_Transfer` | SS₁, escudo, ROP/Smax, transferencia segura por edad, exposición a tarifa | Transferencia `MIN(R5,Q5) × carton_qty` en `S5`; exposición `Z5`; chequeo de cartón `AB5` |
| `04_Factory_Nivel2_PO_&_CBM` | SS₂, ROP₂/Smax₂, conciliación de MOQ, top-up, CBM y estado | `LET` + `CEILING.MATH` en `P5`; estado `DOS_Cap` en `Z5` |
| `05_Fee_Risk_Audit` | Exposición a tarifas de bajo inventario y antigüedad, payback, recomendación | `AIS_Payback` en `S5`; `EXECUTE REMOVAL` / `DISCOUNT 25% NOW` |

Los controles incluyen `L1_Mean`, `L1_Std`, `L2_Mean`, `L2_Std`, `Shield_Days`, `Age_Cap`, `CBM_20GP`, `CBM_40HC`, `DOS_Cap`, `Kappa_Cred`, `Gamma_Cannib`, `Fee_Threshold`, `Removal_Fee`, `AIS_Payback`, `Aggregate_MOQ`, `TopUp_Reserve` y `Snapshot_Date`.

El libro se guarda con `fullCalcOnLoad = True` y `forceFullCalc = True`. Las celdas de fórmula no tienen valores cacheados, por lo que **Excel las recalcula al abrir**; un visor que no calcule puede mostrar celdas vacías hasta que eso ocurra. Las funciones futuras de Excel se almacenan con el prefijo `_xlfn.` requerido, y los parámetros de `LET` llevan además el marcador `_xlpm.` de Excel.

El recálculo nativo no forma parte de CI porque requiere una instalación de Excel de escritorio. Aun así se verificó manualmente en **Excel 16.0 (build 20527)** vía COM: el libro abre sin reparación, las 8.048 fórmulas sobreviven a un ciclo de apertura/guardado, el cockpit de KPI resuelve las mismas cifras que el motor (53 / 8 / \$3.442 / 147 / 11.450) y `LET` / `XLOOKUP` / `CEILING.MATH` devuelven valores. En CI, las 8.048 fórmulas se parsean con la librería `formulas` tras normalizar las referencias estructuradas de tabla; la suite también verifica funciones requeridas, integridad de tablas/columnas, alineación de SKU, formato condicional y controles de aprobación.

## 8. Estructura del repositorio

```text
omnichannel-inventory-control-tower/
├── main.py                          punto de entrada CLI
├── METHOD.md                        especificación matemática completa
├── DECISIONS.md                     registro de decisiones: alternativas y su coste
├── requirements.txt                 dependencias fijadas de runtime y test
├── LICENSE                          MIT
├── .gitignore                       cachés de Python, entorno local, secretos
├── src/
│   ├── config.py                    constantes de política, tarifas 2026, carriles
│   ├── data/
│   │   ├── generator.py             feeds deterministas, matriz 4-D, escenarios
│   │   ├── ingestion.py             loaders tipados + puertas de integridad referencial
│   │   └── database.py              tablas 3NF y vistas de auditoría en DuckDB
│   ├── engine/
│   │   ├── unconstraining.py        τ, imputación de hermanos, escala de ventanas, Tobit
│   │   ├── multiechelon.py          varianza, SS₁/SS₂, escudo, ROP, cartonización
│   │   ├── container_knapsack.py    conciliación MOQ, PO fábrica, knapsack FCL
│   │   ├── fee_audit.py             auditoría de tarifas y payback
│   │   └── pipeline.py              orquestación y KPI de resumen
│   └── deliverables/
│       ├── excel_generator.py       libro de seis pestañas: decisiones del motor + aritmética viva
│       └── briefing_report.py       briefing ejecutivo en Markdown
├── tests/                           65 tests de datos, motor, ingesta, knapsack, Excel, CLI y regresiones
├── data/raw/                        seis feeds ERP generados
├── data/processed/                  salidas del motor, tabla de verdad, resúmenes JSON
├── outputs/                         libro + briefing
└── assets/diagrams/                 exportes SVG + PNG y sus fuentes .mmd
```

### Uso como librería

El motor se puede importar sin la CLI:

```python
from src.engine.pipeline import run_pipeline
from src.deliverables.excel_generator import build_workbook

result = run_pipeline(persist=True)
build_workbook(result=result)

print(result["summary"]["fee_exposure_usd"])
```

Para materializar el almacén relacional:

```python
from src.data.database import build_database
build_database()   # -> data/processed/control_tower.duckdb
```

## 9. Reproducibilidad y pruebas

> **Antes de abrir el libro fuera de Excel.** El `.xlsx` se guarda con `fullCalcOnLoad`, así que Excel 365 (escritorio) recalcula sus 8.048 fórmulas vivas al abrirlo. Las celdas de fórmula no llevan valores cacheados: Google Sheets, la vista previa de GitHub, QuickLook de macOS o cualquier visor que no calcule pueden mostrar celdas vacías o funciones `_xlfn.` sin resolver. Para una lectura independiente del visor, use `outputs/Weekly_Executive_Briefing.md` y los CSV/JSON de `data/processed/`; llevan los mismos KPI.

- **Semilla:** 42 (`config.SEED`); corridas repetidas de `--generate-data` son idénticas byte a byte.
- **Snapshot:** fijo en 2026-10-25 para que todos los artefactos y tests sean estables.
- **Aislamiento de tests:** pytest genera feeds, salidas y libro en un directorio temporal; nunca modifica `data/` ni `outputs/` del repositorio.
- **Suite:** **65 passed** en Python 3.11.9 con pandas 2.3.2, NumPy 2.3.3, openpyxl 3.1.5, formulas 1.3.4, DuckDB 2.0.0 y pytest 8.4.2.

Cobertura destacada:

- catálogo determinista, participaciones 4-D, sobres Pareto/tier, exactamente 3/4/2 escenarios;
- identidad de ingesta `apertura − ventas = cierre`, rechazo de huérfanos, PO exactos en cartones;
- primitivas de des-censurado, recuperación de escenarios críticos, pisos/techos de σ, reproducibilidad;
- descomposición de varianza y dominancia del lead time (>0,85 para AX en L1, >0,93 en L2);
- bandas de tarifa, acantilados de antigüedad y pisos por unidad, reconciliación de la auditoría;
- MOQ por SKU, piso agregado del PO, tope de 135 días, múltiplos de cartón, llenado ≤28,8 CBM, ranking greedy Tier A;
- pestañas, tablas, controles con nombre, población de fórmulas, parseabilidad, control de aprobación;
- los cuatro flujos de CLI.

Ejecute un subconjunto con, por ejemplo:

```powershell
python -m pytest tests/test_engine.py -q
python -m pytest tests/test_excel_workbook.py -q
```

## 10. Supuestos y límites

- **Telemetría sintética, aritmética real.** Los feeds son generados, no un libro contable auditado. El valor está en la lógica de decisión, las restricciones y la reproducibilidad, no en pretender un P&L real.
- **Un 3PL, un carril de fábrica, USD, cadencia oceánica semanal.** Multi-almacén, multi-moneda y optimización de flete aéreo quedan fuera de alcance.
- **Las tarifas son insumos de política.** La tabla 2026 de Amazon está centralizada en `src/config.py`; verifique las tarifas publicadas vigentes antes de usarla en producción.
- **Los unit economics son un benchmark, no un P&L auditado.** La comparación sano/penalizado/DTC de la sección 6 combina constantes de política de config con supuestos de fulfillment, devoluciones y adquisición del dossier de investigación; excluye overhead fijo, depreciación y FX.
- **El libro es un artefacto de Excel 365.** `LET`, `XLOOKUP` y `CEILING.MATH` requieren una versión moderna de Excel. Los visores estáticos no lo calculan.
- **Sin conectores ERP/Amazon/Shopify en vivo.** El contrato CSV imita la forma de producción para poder dejar exports en `data/raw/`; autenticación y paginación de API quedan deliberadamente fuera.
- **El recálculo nativo de Excel no se ejecuta en CI.** Se validó manualmente en Excel 16.0 vía COM; se prueban la gramática y la estructura de las fórmulas, y el motor Python determinista es la fuente numérica de verdad.
- **Conteos de escenario vs. conteos operativos.** Se inyectan y etiquetan exactamente 3/4/2 casos de estrés; el KPI “HDoS < 14d” es un conteo operativo de toda la flota y puede ser mayor.

## 11. Documentación

Este README es el documento operativo. La especificación del motor vive en `src/engine/`, el esquema del libro en `src/deliverables/excel_generator.py` y las constantes de política en `src/config.py`. El razonamiento detrás de las decisiones (y las alternativas descartadas) está en [`DECISIONS.md`](DECISIONS.md). Las fuentes y exportes estáticos de los diagramas están en [`assets/diagrams/`](assets/diagrams/README.md). Las notas internas de trabajo y el dossier de investigación se mantienen privados y no forman parte de este repositorio.

## Licencia

MIT. Ver [LICENSE](LICENSE).

## Autor

Jaime Pérez · [GitHub](https://github.com/magnumjpg) · [LinkedIn](https://www.linkedin.com/in/jaime-p%C3%A9rez-656919237/) · [jaimeperezgms@gmail.com](mailto:jaimeperezgms@gmail.com)
