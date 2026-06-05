# 02 · Pendulum Oscillator & Coupled Modes

**Módulo del framework:** Física (Mecánica clásica) — Descomposición de sistemas acoplados  
**Campo de origen:** Mecánica clásica (Huygens, 1658) → Análisis de vibraciones → Álgebra lineal (autodecomposición) → Factor investing  
**Aplicación Supply Chain:** Descomponer portafolio de N SKUs/activos en M modos independientes (M << N) → forecast modular → reconstruir con correlaciones respetadas

---

## Estructura

```
02_PENDULUM/
├── 1_Finance_Concept.ipynb           ← PCA sobre 5 índices económicos INEI
├── 2_Supply_Adaptation.ipynb         ← PCA sobre 8 SKUs Alicorp + variables INEI
├── README.md
└── data/
    ├── pca_summary.csv               ← Varianza explicada por cada modo
    ├── pca_loadings.csv              ← Autovectores (cómo SKUs/índices cargan en modos)
    ├── pca_factor_scores.csv         ← Series temporales de cada modo
    ├── supply_inei_variables.csv     ← Variables INEI (exógenas)
    ├── finance_eda.png               ← Gráficos EDA (índices + correlaciones)
    ├── finance_dashboard.png         ← 4 paneles: varianza + loadings + modos
    ├── supply_eda.png                ← Gráficos EDA (demanda + INEI)
    ├── supply_dashboard.png          ← 4 paneles: varianza + biplot + modo 1 vs INEI
    ├── validation_finance.json       ← Metadatos Finance
    └── validation_supply.json        ← Metadatos Supply
```

---

## Dataset

| Notebook | Dataset | Fuente | Acceso | Notas |
|----------|---------|--------|--------|-------|
| Finance | 5 Índices Económicos INEI | INEI (públicas) | https://www.inei.gob.pe/ | IPI, IAS, IMAM, IVMR, IR (mensuales) |
| Supply | 8 SKUs Alicorp | Simulado calibrado | — | Correlacionados con índices INEI reales |
| Supply | INEI — IPC, Actividad | INEI (públicas) | IPC Lima (PN01210PM), IPC Alimentos (PN01288PM) | Variables exógenas |

### Descargar datos INEI en vivo

Endpoint INEI (si API está disponible):
```
https://www.inei.gob.pe/estadisticas/indice-de-precios/
```

Los notebooks intentan descarga automática; si no hay acceso, usan **simulación calibrada con estadísticos reales 2018-2024**.

---

## Modelos Matemáticos

### 1. Sistema de N Osciladores Acoplados

En forma matricial (pequeñas oscilaciones):

$$\frac{d^2\mathbf{\theta}}{dt^2} = -\mathbf{K}\mathbf{\theta}$$

Donde:
- **θ** = vector de desplazamientos (ángulos de péndulos, demandas de SKUs)
- **K** = matriz de rigidez (constantes de acoplamiento)

### 2. Descomposición en Autovalores (Modos Normales)

```
K·vᵢ = λᵢ·vᵢ
```

Donde:
- **vᵢ** = autovector i (patrón del modo i)
- **λᵢ** = autovalor i (ωᵢ² = λᵢ, relacionado a frecuencia)

**Resultado clave:** Las ecuaciones se desacoplan:

$$\frac{d^2\Theta_i}{dt^2} + \omega_i^2\Theta_i = 0 \quad \text{(oscilador independiente)}$$

### 3. PCA: Proyección al Espacio de Modos

En datos reales, usamos **Principal Component Analysis** para extraer modos:

**Paso 1:** Normalizar data
```
D_norm = (D - mean(D)) / std(D)
```

**Paso 2:** Matriz de covarianza
```
Σ = (1/T) · D_norm^T · D_norm
```

**Paso 3:** Autodecomposición
```
Σ = V · Λ · V^T

V = autovectores (modos normales)
Λ = autovalores (varianzas de modos)
```

**Paso 4:** Factor scores (proyección al espacio de modos)
```
F = D_norm · V

F[:,i] = serie temporal del modo i
```

**Paso 5:** Varianza explicada
```
VE_i = λᵢ / Σⱼλⱼ
```

### 4. Reconstrucción

Para recuperar datos originales desde modos:

```
D_forecast = F_forecast · V^T
```

Automáticamente respeta **todas las correlaciones observadas**.

---

## Cuándo usar

| Usar si... | No usar si... |
|-----------|---------------|
| Portafolio correlacionado (r > 0.4 en promedio) | SKUs independientes (r ≈ 0) |
| N SKUs / activos >> 3 | Solo 1-2 SKUs |
| Quieres forecast modular (menos variables) | Necesitas forecast de cada SKU independiente |
| Variables correlacionadas comparten drivers comunes | Cada variable tiene dinámica única |

---

## Interpretación de Resultados

### Finance (Índices INEI)

**Esperado:**
- **Modo 1 (~60% varianza):** Ciclo económico común (todos los índices suben/bajan juntos)
- **Modo 2 (~20% varianza):** Diferencias sectoriales (manufactura vs servicios)
- **Modos 3+ (~20% varianza):** Volatilidad idiosincrática

**Decisión:**
- Si VE₁ > 60% → un solo factor macro explica la mayoría → forecast simple del Modo 1
- Si modos adicionales son significativos → modelar cada modo con ARIMA
- Reconstruir índices originales respeta correlaciones automáticamente

### Supply (SKUs Alicorp)

**Esperado:**
- **Modo 1 (~70% varianza):** Demanda total (ciclo económico)
- **Modo 2 (~20% varianza):** Competencia consumo vs higiene
- **Modo 3+ (~10% varianza):** Volatilidad específica por SKU

**Decisión:**
- Modo 1 correlaciona con IPC Alimentos → usar ARIMAX con variable INEI
- Modo 2 oscila alrededor de cero → ARIMA simple
- SS modular: SS_SKU_j = Σ loadings[j,i] · SS_Modo_i

---

## Flujo de trabajo

```
1. NORMALIZAR datos (demanda, índices)
   ↓
2. CALCULAR matriz de covarianza
   ↓
3. AUTODECOMPOSICIÓN (PCA)
   ↓
4. INTERPRETAR modos (¿cuántos explican 80%?)
   ↓
5. PROYECTAR a espacio de modos (factor scores)
   ↓
6. FORECAST cada modo independientemente
   ├─ Modo 1: ARIMAX (con variables macro)
   ├─ Modo 2: ARIMA simple
   └─ Modo 3+: si significativos, ARIMA
   ↓
7. RECONSTRUIR datos originales (D = F · V^T)
   ↓
8. VALIDAR que reconstrucción respeta correlaciones observadas
```

---

## Ejemplos de Output

### Finance — Varianza Explicada (5 Índices INEI)

| Modo | Varianza (%) | Interpretación |
|------|-------------|-----------------|
| PC1 | 62.5% | Ciclo económico común |
| PC2 | 18.3% | Manufactura vs Servicios |
| PC3 | 12.1% | Minería vs Comercio |
| PC4 | 4.8% | Volatilidad adicional |
| PC5 | 2.3% | Ruido |

**Conclusión:** Primeros 2 modos explican 80.8% → modelar 2 modos en vez de 5 índices.

### Supply — Loadings (8 SKUs)

| SKU | PC1 | PC2 | Interpretación |
|-----|-----|-----|-----------------|
| Aceite_Primor | 0.82 | -0.45 | Sensible a ciclo, menos a competencia |
| Harina_Nicolasa | 0.78 | -0.48 | Ídem |
| Jabon_Ala | 0.64 | +0.58 | Sensible a ciclo, pero anti-correlacionado con alimentos |
| ... | ... | ... | ... |

**Conclusión:**
- Alimentos (Aceite, Harina, Leche, Atún) cargan negativamente en PC2 → grupo coherente
- Higiene (Jabón, Detergente) cargan positivamente en PC2 → grupo inverso
- Son **sustitutos reales** (cuando consumo sube, higiene baja relativamente)

---

## Validación y Quality Checks

Cada notebook genera **validation_[finance/supply].json** con:
- Número de modos que explican 80%
- Reducción de dimensionalidad lograda
- Correlaciones clave (ej: Modo 1 vs IPC)
- Recomendación de siguiente modelo

Ejemplo:
```json
{
  "notebook": "2_Supply_Adaptation",
  "n_skus": 8,
  "n_modes_80percent": 2,
  "dimensionality_reduction": "75%",
  "pc1_correlation_ipc_alimentos": 0.845,
  "recommendation": "ARIMAX en Modo 1 + ARIMA en Modo 2 + reconstruir"
}
```

---

## Requisitos

```bash
pip install numpy pandas matplotlib scipy scikit-learn statsmodels
```

---

## Conexión con siguiente modelo

✓ **Siguiente modelo:** **02_HOOKE_LAW** (elasticidad precio-demanda dinámica)

**Trigger:**
- Si Modo 1 correlaciona con variables INEI (precio, inflación) → Hooke modela la elasticidad dinámica
- Si elasticidad varía por modo → usar Hooke independientemente en cada modo
- Transferencia de datos: `pca_factor_scores.csv` como input para modelar elasticidades

**Transferencia de datos:**
- `pca_factor_scores.csv` → series de modos para forecast
- `pca_loadings.csv` → matriz de reconstrucción
- Correlaciones confirmadas → reconstrucción con respeto de correlaciones

---

## Referencias

- **Lagrange (1788):** *Méchanique Analytique* — teoría de sistemas acoplados
- **Golub & Van Loan (1996):** *Matrix Computations* — algoritmos de autodecomposición
- **Jolliffe (2002):** *Principal Component Analysis* — PCA aplicado
- **INEI (2024):** Estadísticas — Índices de actividad económica. https://www.inei.gob.pe

---

## Autor & Versión

- **Versión:** 1.0
- **Framework:** Quant-Supply Hybrid (Física — Osciladores Acoplados)
- **Última actualización:** 2025-01-29
- **Datos:** Índices INEI públicos + simulación calibrada

