# 03 · Hooke Law: Price Elasticity & Dynamic Response

**Módulo del framework:** Física (Elasticidad) — Leyes de restauración dinámica  
**Campo de origen:** Mecánica clásica (Hooke, 1660) → Elasticidad de materiales → Dinámicas de precios → Supply Chain  
**Aplicación Supply Chain:** Estimar elasticidades precio-demanda con lag temporal → forecast dinámico de demanda ante cambios de precio → optimización de pricing

---

## Estructura

```
03_HOOKE/
├── 1_Finance_Concept.ipynb           ← Elasticidades de retornos a variables INEI (tasas, inflación)
├── 2_Supply_Adaptation.ipynb         ← Elasticidades precio-demanda de 8 SKUs Alicorp
├── README.md
└── data/
    ├── elasticity_estimates.csv      ← Elasticidades + velocidad de ajuste (Finance)
    ├── elasticity_by_sku.csv         ← Elasticidades por SKU (Supply)
    ├── shock_trajectory.csv          ← Trayectoria de ajuste ante shock de tasa
    ├── shock_scenario_aceite.csv     ← Trayectoria de ajuste ante cambio de precio
    ├── finance_eda.png               ← EDA: variables INEI vs retornos
    ├── finance_dashboard.png         ← 4 paneles: elasticidades + ajuste + shock
    ├── supply_eda.png                ← EDA: precios vs demanda por SKU
    ├── supply_dashboard.png          ← 4 paneles: elasticidades + tau + shock
    ├── validation_finance.json       ← Metadatos Finance
    └── validation_supply.json        ← Metadatos Supply
```

---

## Dataset

| Notebook | Dataset | Fuente | Acceso | Notas |
|----------|---------|--------|--------|-------|
| Finance | INEI Variables (tasas, inflación) | INEI públicas | https://www.inei.gob.pe | Tasa de interés, IPC, PBI growth |
| Finance | Retornos BVL | Yahoo Finance / Simulado | `yfinance` o simulación | Índice de la Bolsa de Valores |
| Supply | Precios | INEI IPC (público) | Índices de precios por categoría | Indexados a IPC INEI |
| Supply | Demanda 8 SKUs | Simulado calibrado | — | Elasticidades y lags realistas |

### Datos INEI públicos relevantes

```
Series INEI:
- PN01210PM: IPC Lima (mensual) — inflación general
- PN01288PM: IPC Alimentos (mensual) — para productos de consumo
- PD04637PD: Tipo de cambio PEN/USD (diario)
- TASA_DEP: Tasa promedio de depósitos (mensual)
- TASA_CRED: Tasa promedio de créditos (mensual)
```

---

## Modelos Matemáticos

### 1. Ley de Hooke (Forma continua)

```
dD/dt = -β·(P - P_eq) - λ·dD/dt
```

Donde:
- **D(t)** = demanda en tiempo t
- **P(t)** = precio observado
- **P_eq** = precio de equilibrio
- **β** = elasticidad (sensibilidad de demanda a precio)
- **λ** = amortiguamiento (inercia del ajuste)
- **dD/dt** = velocidad de cambio de demanda

### 2. Solución para escalón de precio (Step Response)

Si el precio salta de P_eq a P_eq + ΔP en tiempo t=0:

$$D(t) = D_{eq} - \frac{\beta \cdot \Delta P}{\lambda} \cdot [1 - e^{-\lambda t}]$$

Donde:
- **D_eq** = demanda de equilibrio
- **β·ΔP/λ** = cambio de demanda final (estado estacionario)
- **τ = 1/λ** = constante de tiempo (velocidad de ajuste)

**Interpretación:**
- t = τ: demanda alcanza 63% del cambio final
- t = 3τ: demanda alcanza 95% del cambio final (ajuste prácticamente completo)

### 3. Forma discreta (ARIMAX)

En datos mensuales, la ecuación se discretiza como:

$$D(t) = \rho \cdot D(t-1) - \beta \cdot (P(t) - P_{eq}) + \epsilon(t)$$

Donde:
- **ρ = 1 - λ·Δt** = coeficiente AR (cercano a 1 si λ es pequeño)
- **β** = elasticidad (coeficiente de la variable exógena)
- **ε(t)** = ruido blanco

**Conexión importante:**
- Si estimas un ARIMAX, los coeficientes de variables exógenas son directamente las elasticidades β
- El coeficiente AR (ρ) está relacionado al amortiguamiento λ
- **1 - ρ = λ·Δt** (la velocidad de ajuste)

### 4. Elasticidad Cruzada (Múltiples Variables)

Para demanda que responde a varias fuerzas:

$$D(t) = \rho \cdot D(t-1) - \beta_P \cdot (P(t) - P_{eq}) - \beta_{FX} \cdot (FX(t) - FX_{eq}) - \beta_{IPC} \cdot (IPC(t) - IPC_{eq}) + \epsilon(t)$$

Donde:
- **β_P** = elasticidad precio directo
- **β_FX** = elasticidad a tipo de cambio (para importados)
- **β_IPC** = elasticidad a inflación general
- Cada elasticidad tiene su propio lag temporal (mismo ρ para todos)

---

## Interpretación de Resultados

### Finance (Retornos BVL vs Variables INEI)

**Esperado:**
- **β_tasa < 0:** Relación inversa (tasas altas → retornos bajos)
- **β_inflacion < 0:** Retornos bajos con inflación alta (incertidumbre)
- **β_pbi > 0:** Retornos altos con crecimiento de PBI

**Constante de tiempo (τ):**
- Típicamente 2-6 meses para retornos financieros
- Si τ pequeño (~1 mes): mercado eficiente, precios ajustan rápido
- Si τ grande (~6 meses): ineficiencias de mercado

**Decisión:**
- Si τ es corto: cambios de tasa impactan rápidamente (forecast horizonte corto)
- Si τ es largo: hay oportunidades de arbitraje (mercado lento para ajustar)

### Supply (Demanda vs Precios)

**Elasticidades esperadas por categoría:**

| Tipo de bien | β típica | Ejemplos |
|-------------|----------|----------|
| Inelástico (necesarios) | 20-80 | Sal, medicinas, leche |
| Normal (semiduraderos) | 80-200 | Aceite, detergente, café |
| Elástico (muchos sustitutos) | > 200 | Refrescos, helados |

**Constante de tiempo (τ):**
- τ < 1 mes: Commodity, cambios de precio ven respuesta inmediata
- τ = 1-3 meses: Producto con hábitos, ajuste gradual
- τ > 3 meses: Bien duradero o alta lealtad de marca

**Decisión:**
- SKU elástica + τ corta: cambios de precio impactan fuerte y rápido → reorden anticipado
- SKU inelástica + τ larga: cambios de precio impactan poco y lento → stock estable

---

## Flujo de trabajo

```
1. DATOS: precio P(t), demanda D(t)
   ↓
2. NORMALIZAR/ESTANDARIZAR
   ↓
3. ESTIMAR ARIMAX(1,0,0)
   Modelo: D(t) = ρ·D(t-1) - β·ΔP(t) + ε(t)
   ↓
4. EXTRAER COEFICIENTES
   ├─ ρ (AR coefficient)
   ├─ β (elasticidad)
   └─ λ = 1 - ρ, τ = 1/λ
   ↓
5. INTERPRETAR
   ├─ ¿Qué tan sensible es demanda a precio?
   ├─ ¿Qué tan rápido se ajusta?
   └─ ¿Hay lags significativos?
   ↓
6. PROYECTAR ESCENARIOS
   D_forecast(t) = ρ·D(t-1) - β·(P_new - P_eq)
   ↓
7. VALIDAR TRAYECTORIA DE AJUSTE
   ¿Coincide la proyección con datos históricos?
```

---

## Ejemplos de Output

### Finance — Elasticidades de Retornos

| Variable | Elasticidad | Interpretación |
|----------|-------------|-----------------|
| Tasa Interés | -0.0245 | ↑1% tasa → ↓2.45% retorno |
| Inflación | -0.0152 | ↑1% inflación → ↓1.52% retorno |
| PBI Growth | +0.0089 | ↑1% PBI → ↑0.89% retorno |

| Parámetro | Valor | Interpretación |
|-----------|-------|-----------------|
| ρ (AR coef) | 0.65 | Inercia: 65% del retorno anterior persiste |
| λ (amortiguamiento) | 0.35 | — |
| τ (tau) | 2.86 meses | 63% del ajuste ocurre en ~3 meses |

### Supply — Elasticidades Precio-Demanda por SKU

| SKU | β | τ (meses) | Clasificación |
|-----|---|----------|-----------------|
| Aceite_Primor | -80 | 3.3 | Normal, ajuste moderado |
| Leche_Gloria | -120 | 5.0 | Normal, ajuste lento |
| Jabon_Ala | -200 | 6.7 | Elástico, ajuste lento |
| Azucar_Cristal | -250 | 5.6 | Elástico, muchos sustitutos |

**Conclusión:** Productos de higiene son más elásticos que alimentos. Cambios de precio requieren esperar 5-7 meses para que el efecto completo se vea.

---

## Validación y Quality Checks

Cada notebook genera **validation_[finance/supply].json** con:
- Elasticidades estimadas
- Velocidades de ajuste (τ, ρ, λ)
- SKU/variable más sensible
- Scenario de shock y su trayectoria

Ejemplo:
```json
{
  "elasticity_tasa": -0.0245,
  "tau_meses": 2.86,
  "interpretation": "Retornos responden a tasas de interés con lag de ~3 meses"
}
```

---

## Requisitos

```bash
pip install numpy pandas matplotlib scipy scikit-learn statsmodels
# Para datos reales:
pip install yfinance
```

---

## Conexión con siguiente modelo

✓ **Siguiente modelo:** **04_BASS_MODEL** (curva S logística de adopción)

**Trigger:**
- Si detectaste que nuevos SKUs crecen siguiendo patrón S → Bass modela esta dinámica
- Si elasticidades varían según el ciclo de vida del producto → combinar Hooke + Bass

**Transferencia de datos:**
- `elasticity_by_sku.csv` → elasticidades para cada SKU en fase madura
- Factor scores del Hooke → input para Bass Model (medir penetración de mercado)

---

## Referencias

- **Hooke, R. (1678):** *Lectiones Cutlerianae* — trabajo original sobre resortes y elasticidad
- **Marshall, A. (1890):** *Principles of Economics* — concepto de elasticidad en economía
- **Wooldridge, J. (2020):** *Introductory Econometrics* — modelos ARIMAX y elasticidades dinámicas
- **INEI (2024):** Estadísticas de precios y tasas de interés. https://www.inei.gob.pe

---

## Autor & Versión

- **Versión:** 1.0
- **Framework:** Quant-Supply Hybrid (Física — Elasticidad Dinámica)
- **Última actualización:** 2025-01-29
- **Datos:** INEI públicos + simulación calibrada

