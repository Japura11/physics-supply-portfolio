# 04 · Bass Model: S-Curve Adoption & Product Lifecycle

**Módulo del framework:** Marketing cuantitativo (Bass, 1969) — Dinámicas de difusión de innovaciones  
**Campo de origen:** Difusión de innovaciones → Marketing → Adopción de nuevos productos → Supply Chain forecasting  
**Aplicación Supply Chain:** Predecir demanda de nuevos SKUs siguiendo curva S logística → planning de capacidad, pricing, distribución

---

## Estructura

```
04_BASS/
├── 1_Finance_Concept.ipynb           ← Bass model sobre adopción de 3 servicios financieros peruanos
├── 2_Supply_Adaptation.ipynb         ← Bass model sobre ciclo de vida de 3 SKUs Alicorp (maduro + crec + intro)
├── README.md
└── data/
    ├── bass_parameters.csv           ← Parámetros p, q, M por servicio
    ├── bass_parameters_sku.csv       ← Parámetros p, q, M por SKU
    ├── bass_forecast_24m.csv         ← Proyección 24 meses (Finance)
    ├── bass_forecast_supply_24m.csv  ← Proyección 24 meses (Supply)
    ├── finance_eda.png               ← EDA: adopción de 3 servicios financieros
    ├── finance_dashboard.png         ← 4 paneles: parámetros + biplot + curvas + tasa de crecimiento
    ├── supply_eda.png                ← EDA: demanda de 3 SKUs en distintas fases
    ├── supply_dashboard.png          ← 4 paneles: parámetros + W-o-M + histórico+forecast + ciclo
    ├── validation_finance.json       ← Metadatos Finance
    └── validation_supply.json        ← Metadatos Supply
```

---

## Dataset

| Notebook | Dataset | Fuente | Acceso | Notas |
|----------|---------|--------|--------|-------|
| Finance | 3 Servicios Financieros | SBS + Histórico simulado | — | Billetera digital, Trading app, Crowdfunding |
| Supply | 3 SKUs Alicorp | Histórico simulado | — | Leche Entera, Deslactosada, Proteína |

---

## Modelos Matemáticos

### 1. Ecuación Diferencial de Bass

```
dN/dt = [p + q·(N/M)] · (M - N)
```

Donde:
- **N(t)** = número acumulado de adoptantes en tiempo t
- **M** = mercado potencial (ceiling)
- **p** = coeficiente de innovación (external influence)
- **q** = coeficiente de imitación (word-of-mouth)
- **(p+q)** = velocidad de adopción combinada

### 2. Solución Analítica (Curva S Logística)

$$N(t) = M \cdot \frac{1 - e^{-(p+q)t}}{1 + \frac{q}{p} e^{-(p+q)t}}$$

**Propiedades:**
- t=0: N(0) = 0 (sin adoptantes)
- t→∞: N(∞) → M (saturación completa)
- Inflexión en: N = M/2 (la curva cambia de convexa a cóncava)

### 3. Venta por Período (Tasa de Adopción)

```
S(t) = dN/dt = [p + q·(N(t-1)/M)] · (M - N(t-1))
```

**Interpretación:**
- **Término p**: Innovadores adoptan sin depender de otros (constante)
- **Término q·(N/M)**: Imitadores adoptan proporcional a penetración actual

### 4. Tiempo de Pico (Maximum Sales)

```
t_peak = ln(q/p) / (p + q)
```

**Máximo de venta:**

```
S_max = (p + q)² · M / (4q)
```

### 5. Forma Discreta (Datos Mensuales/Trimestrales)

```
S(t) = [p + q·(N(t-1)/M)] · (M - N(t-1))
N(t) = N(t-1) + S(t)
```

---

## Interpretación de Resultados

### Finance (Servicios Financieros Peruanos)

**Esperado:**

| Servicio | p típica | q típica | Interpretación |
|----------|----------|----------|-----------------|
| Billetera Digital | 0.001-0.005 | 0.25-0.35 | Strong word-of-mouth (social acceptance) |
| Trading App | 0.005-0.010 | 0.20-0.30 | Tech-savvy market, moderate WoM |
| Crowdfunding | 0.008-0.015 | 0.10-0.20 | Niche product, weak WoM |

**Fases del ciclo:**

| Fase | Característica | Duración típica | Acción |
|------|-----------------|-----------------|--------|
| **Introducción** | Crecimiento lento, p dominante | Años 0-2 | Educación, building awareness |
| **Crecimiento** | Aceleración, q dominante | Años 2-5 | Inversión en capacidad, marketing |
| **Madurez** | Pico, S_max alcanzado | Año ~5 | Pico de ventas, máxima presión operativa |
| **Saturación** | Desaceleración, N → M | Años 5+ | Enfoque en retención, cross-selling |

### Supply (SKUs Alicorp)

**Ciclo de vida típico:**

| SKU | Fase | Demanda | Acción |
|-----|------|---------|--------|
| Leche Entera | Madurez | Estable, baja variabilidad | Commodity, focus en volumen, margen bajo |
| Leche Deslactosada | Crecimiento | Acelerando, pico próximo | Inversión, expandir capacidad |
| Leche Proteína | Introducción | Lenta, despegando | Fortalecer distribución, marketing |

**Portfolio balancing:**

```
Cash Cows (Maduros):     Generan flujo → financiar nuevos
Stars (Crecimiento):     Alta demanda, invertiir en capacidad
Question Marks (Intro):  Riesgosos, monitorear tasa de adopción
```

---

## Flujo de Trabajo

```
1. DATOS: histórico de ventas por mes S(t)
   ↓
2. CONSTRUIR ACUMULADO: N(t) = Σ S(t)
   ↓
3. ESTIMAR (p, q, M) vía optimización no-lineal
   Minimize: Σ[S_obs(t) - S_model(t|p,q,M)]²
   ↓
4. VALIDAR ESTIMACIÓN
   - ¿Residuos centrados en cero?
   - ¿Curva teórica sigue los datos?
   - ¿R² > 0.80?
   ↓
5. EXTRAER INSIGHTS
   - ¿Cuándo ocurre pico? t_peak = ln(q/p)/(p+q)
   - ¿Qué tan fuerte es W-o-M? ratio = q/p
   - ¿Dónde estamos ahora? calcular N_actual / M
   ↓
6. PROYECTAR
   - Forecast demanda 12-24 meses adelante
   - Simular escenarios (marketing ↑p, cambios en M)
   ↓
7. PLANIFICAR OPERACIONALMENTE
   - Capacidad: incrementar antes de pico
   - Marketing: variar según fase
   - Distribución: expandir en crecimiento
```

---

## Ejemplos de Output

### Finance — Servicios Financieros

| Producto | p | q | M | t_peak | Fase actual |
|----------|---|---|---|--------|-------------|
| Billetera | 0.003 | 0.35 | 500k | 12 meses | Madurez (90% penetración) |
| Trading | 0.008 | 0.28 | 200k | 8 meses | Crecimiento (55% penetración) |
| Crowdfunding | 0.012 | 0.15 | 50k | 4 meses | Introducción (35% penetración) |

**Conclusión:** Billetera ya saturada, Trading en aceleración (next 6 meses crítico), Crowdfunding con potencial nicho.

### Supply — SKUs Alicorp

| SKU | p | q | M | Demanda actual | % del mercado | Recomendación |
|-----|---|---|---|---|---|---|
| Entera | 0.0001 | 0.25 | 50k | 2000 u/mes | 95% | Commodity, focus volumen |
| Deslactosada | 0.003 | 0.28 | 20k | 800 u/mes | 70% | Crecimiento, invertir capacidad |
| Proteína | 0.008 | 0.20 | 8k | 200 u/mes | 35% | Introducción, marketing fuerte |

**Portfolio:** Cash cow (Entera) financia growth (Deslactosada) y question mark (Proteína).

---

## Validación y Quality Checks

Cada notebook genera **validation_[finance/supply].json** con:
- Fase del ciclo de vida actual
- Parámetros estimados (p, q, M)
- Tiempo de pico y magnitud de pico
- Recomendación operacional

Ejemplo:
```json
{
  "sku": "Leche_Deslactosada",
  "phase": "Crecimiento",
  "penetration_percent": 70,
  "peak_month": 42,
  "recommendation": "Invertir en capacidad, pico próximo en 12-18 meses"
}
```

---

## Requisitos

```bash
pip install numpy pandas matplotlib scipy scikit-learn
```

---

## Conexión con siguiente modelo

✓ **Siguiente modelo:** **05_HEAT_DIFFUSION** (adopción espacial)

**Trigger:**
- Si nuevos SKUs se expanden a múltiples ciudades (Lima, Arequipa, etc.) → Heat diffusion modela propagación espacial
- Si hay coordinación de lanzamientos entre regiones → difusión acoplada

**Transferencia de datos:**
- `bass_parameters_sku.csv` → parámetros base para cada ciudad
- `bass_forecast_supply_24m.csv` → demanda total para calibrar difusión

---

## Referencias

- **Bass, F. M. (1969):** *A New Product Growth for Model Consumer Durables*. Management Science 15(5): 215-227
- **Mahajan, V., Muller, E., & Bass, F. M. (1990):** *New Product Diffusion Models*. Journal of Marketing 54(1): 1-26
- **Rogers, E. M. (1995):** *Diffusion of Innovations* (4th ed.) — teoría de adoptantes
- **SBS (2024):** Estadísticas de servicios financieros peruanos. https://www.sbs.gob.pe

---

## Autor & Versión

- **Versión:** 1.0
- **Framework:** Quant-Supply Hybrid (Marketing — Ciclos de vida de productos)
- **Última actualización:** 2025-01-29

