# 01 · Fourier Transform & STL Decomposition & Wavelets

**Módulo del framework:** Física (Señales) — Descomposición de series de tiempo  
**Campo de origen:** Física teórica (Fourier, 1822) → Procesamiento de señales → Análisis financiero → Supply Chain  
**Aplicación Supply Chain:** Detectar ciclos ocultos (estacionalidades múltiples) → elegir modelo correcto (Prophet vs SARIMA vs ETS)

---

## Estructura

```
01_FOURIER/
├── 1_Finance_Concept.ipynb           ← FFT + STL sobre retornos BVL (2500 obs diarias)
├── 2_Supply_Adaptation.ipynb         ← FFT + STL sobre demanda Alicorp (84 obs mensuales)
├── README.md
└── data/
    ├── finance_fft_top10.csv         ← Top 10 ciclos detectados (período en días)
    ├── finance_stl_decomp.csv        ← Descomposición: Original + Trend + Seasonal + Residual
    ├── finance_eda.png               ← Gráficos EDA (índice + retornos + distribución)
    ├── finance_dashboard.png         ← 4 paneles: serie + espectro FFT + top ciclos + STL
    ├── supply_fft_by_sku.csv         ← Ciclos principales por cada uno de 8 SKUs
    ├── supply_stl_[SKU].csv          ← Descomposición STL del SKU principal
    ├── supply_eda.png                ← Gráficos EDA (demanda + TC BCRP + IPC)
    ├── supply_dashboard.png          ← 4 paneles: demanda + FFT + correlación BCRP + STL
    ├── supply_demand_normalized.csv  ← Demanda normalizada para próximo modelo
    ├── supply_sku_correlation.csv    ← Matriz de correlación entre SKUs
    ├── supply_bcrp_variables.csv     ← Variables exógenas BCRP (TC, IPC, IPC Alimentos)
    ├── validation_finance.json       ← Metadatos y resultados Finance
    └── validation_supply.json        ← Metadatos y resultados Supply
```

---

## Dataset

| Notebook | Dataset | Fuente | Acceso | Fallback |
|----------|---------|--------|--------|----------|
| Finance | BVL — Índice + retornos | Yahoo Finance | `yfinance` | Simulación calibrada con vol 1-3% diario |
| Supply | BCRP — TC, IPC, IPC Alimentos | BCRP API pública | https://estadisticas.bcrp.gob.pe | Simulación calibrada |
| Supply | Demanda 8 SKUs Alicorp | Público (inferido) | Simulado | Realista: elasticidades FX y IPC incorporadas |

### Descargar datos BCRP en vivo

```python
import urllib.request, json

def fetch_bcrp(serie, inicio='2018-1', fin='2024-12'):
    url = (f'https://estadisticas.bcrp.gob.pe/estadisticas/series/api/'
           f'{serie}/json/{inicio}/{fin}/ing')
    with urllib.request.urlopen(url) as r:
        data = json.loads(r.read())
    records = data['periods']
    # Procesar...

# Series útiles:
# PD04637PD — TC venta PEN/USD (diario)
# PN01210PM — IPC Lima (mensual)
# PN01288PM — IPC Alimentos (mensual)
# PD04649XD — Índice BVL (diario)
```

Los notebooks intentan descarga automática; si no hay internet, usan simulación calibrada con **estadísticos reales 2018-2024**.

---

## Modelos Matemáticos

### 1. Transformada de Fourier Discreta (DFT)

$$X(k) = \sum_{n=0}^{N-1} x(n) \cdot e^{-i\cdot2\pi\cdot k\cdot n/N}$$

**Output:** Coeficientes complejos X(k) que representan amplitud y fase de cada frecuencia k.

**Forma polar:**
$$A(k) = |X(k)| \quad ; \quad \phi(k) = \arg(X(k))$$

**Interpretación:**
- **A(k):** Qué tan fuerte es el ciclo con período = N/k
- **φ(k):** En qué punto del ciclo empieza (desfase)

### 2. STL Decomposition

$$x(t) = T(t) + S(t) + R(t)$$

Donde:
- **T(t)** = Tendencia (LOESS regression — robusta a outliers)
- **S(t)** = Estacionalidad (patrón periódico repetido)
- **R(t)** = Residuo (anomalías, shocks, ruido)

**Algoritmo:**
1. Aplicar LOESS a x(t) → estimar T(t)
2. Restar: D(t) = x(t) - T(t)
3. Agrupar D(t) por período (ej. semana del año) → suavizar cada grupo → S(t)
4. Residuo: R(t) = x(t) - T(t) - S(t)

**Ventajas:**
- ✅ Captura tendencias no-lineales (no asume forma)
- ✅ Estacionalidad variable (amplitud cambia año a año)
- ✅ Robusto a outliers (LOESS pondera menos los extremos)

### 3. Wavelets (Transformada Wavelet Continua)

$$W(a, b) = \int x(t) \cdot \psi^*\left(\frac{t-b}{a}\right) dt$$

**Parámetros:**
- **a** = escala (frecuencia): a pequeño → altas frecuencias (cambios rápidos)
- **b** = posición en tiempo (localización)
- **ψ** = función wavelet madre (ej. Morlet)

**Output:** Scalogram — mapa tiempo-frecuencia donde cada píxel representa amplitud en una escala y tiempo.

**Uso:** Detectar **cuándo y dónde** cambian las frecuencias (no solo qué frecuencias existen).

---

## Cuándo usar (Tabla de decisión)

| Usar FFT cuando... | No usar si... |
|-------------------|--------------|
| Quieres detectar ciclos ocultos | Datos muy cortos (< 50 obs) |
| Series largas (> 200 obs) | Muchos outliers (FFT amplifica) |
| Ciclos regulares y periódicos | Tendencia fuerte no-estacionaria |

| Usar STL cuando... | No usar si... |
|-------------------|--------------|
| Datos no-estacionarios (tendencia + estacional) | Ciclos muy irregulares o variables |
| Necesitas descomposición interpretable | Necesitas análisis en vivo (STL necesita historia) |
| Estacionalidad variable en amplitud | Estacionalidad perfectamente constante |

| Usar Wavelets cuando... | No usar si... |
|------------------------|--------------|
| Necesitas saber **cuándo** ocurren cambios | Solo te importan frecuencias globales |
| Hay shocks locales / cambios estructurales | Series suaves sin transiciones |
| Análisis multi-escala (tendencia + detalles) | Cálculo computacional es crítico |

---

## Flujo de decisión en Supply Chain

```
Serie de demanda observada
    ↓
┌─────────────────────────────────┐
│ 1. APLICAR FFT                  │
│    → Detectar ciclos principales│
└─────────────────────────────────┘
    ↓
¿Ciclos claros (picos nítidos en espectro)?
    ├─ SÍ → Estacionalidad fuerte
    │   ├─ Período = 52 (anual)?         → SARIMA(P,D,Q,52) o Prophet
    │   ├─ Períodos múltiples (4 + 52)?  → Prophet con Fourier terms o TBATS
    │   └─ Período no-estándar?          → STL + ARIMA(p,d,q) en residuo
    │
    └─ NO → Estacionalidad débil/ruidosa
        └─ ARIMA(p,d,q) simple o ETS(A,N,N)
            
┌─────────────────────────────────┐
│ 2. APLICAR STL                  │
│    → Descomponer en T+S+R       │
└─────────────────────────────────┘
    ↓
Analizar varianzas
    ├─ Var(Trend) > 50%? → Tendencia dominante, revisar ADF para d
    ├─ Var(Seasonal) > 30%? → Modelar estacionalidad separada
    └─ Var(Residual) > 50%? → Eventos/anomalías → investigar outliers

┌─────────────────────────────────┐
│ 3. APLICAR WAVELETS (OPT)       │
│    → Detectar shocks locales    │
└─────────────────────────────────┘
    ↓
¿Hay cambios estructurales visibles?
    ├─ SÍ → Prophet con changepoints o Markov Switching
    └─ NO → Proceder con modelo elegido en paso 1-2

MODELO FINAL → Implementar + Backtest
```

---

## Interpretación de Resultados

### Finance (BVL)

**Esperado:**
- Ciclo anual (período ~252 días): correlacionado con campañas, vacaciones
- Ciclo mensual (período ~21 días): efecto calendario (fin/inicio de mes)
- Componentes de alta frecuencia (< 5 días): noise, spreads

**Decisión:**
- Si potencia anual > 20% → SARIMA(p,1,q)(P,D,Q,252)
- Si ciclos múltiples → Prophet con Fourier terms
- Si tendencia fuerte en STL → usar d=1 en ARIMA

### Supply (Alicorp)

**Esperado:**
- Ciclo anual (período ~12 meses): Navidad, año nuevo, campañas
- Ciclo trimestral (período ~3 meses): reabastecimiento de cadena
- Elasticidad a BCRP: TC afecta importados, IPC afecta locales

**Decisión:**
- Si seasonal_strength > 30% → ARIMAX con variables BCRP
- Modelar SS (stock de seguridad) variable por mes
- Alertas cuando TC fluctúa > 5% o IPC > 2% (cambio de demanda inminente)

---

## Ejemplos de Output

### Finance — Top 10 ciclos detectados

| Período (días) | Potencia | Potencia (%) | Interpretación |
|----------------|----------|--------------|-----------------|
| 252.0 | 450 | 22.5% | Ciclo anual (trading year) |
| 126.0 | 280 | 14.0% | Ciclo semestral |
| 21.0 | 200 | 10.0% | Ciclo mensual (4 semanas de trading) |
| 63.0 | 150 | 7.5% | Ciclo trimestral |

### Supply — Ciclos por SKU

| SKU | Ciclo_1_meses | Ciclo_2_meses | Fuerza_Anual |
|-----|--------------|--------------|--------------|
| Aceite_Primor | 12.0 | 6.0 | 450 |
| Harina_Nicolasa | 12.0 | 4.0 | 380 |
| Leche_Gloria | 3.0 | 12.0 | 320 |
| ... | ... | ... | ... |

---

## Validación y Quality Checks

Cada notebook genera **validation_[finance/supply].json** con:
- Número de observaciones
- Rango de fechas
- Fuente (real vs simulado)
- Archivos de salida generados
- Key findings (seasonal strength, trend strength, etc.)
- Recomendación de siguiente modelo

Ejemplo:
```json
{
  "notebook": "2_Supply_Adaptation",
  "status": "valid",
  "observations": 84,
  "seasonal_strength_percent": "35.2%",
  "recommendation": "ARIMAX con ciclos estacionales + variables BCRP",
  "next_model": "Pendulum Oscillator (SKUs acoplados)"
}
```

---

## Requisitos

```bash
pip install numpy pandas matplotlib scipy scikit-learn statsmodels
# Para datos reales BVL:
pip install yfinance
```

---

## Conexión con siguiente modelo

✓ **Siguiente modelo:** **01_PENDULUM_OSCILLATOR** (modos normales de SKUs acoplados)

**Trigger:**
- Si FFT detecta **correlación fuerte entre SKUs** (ej. Coca-Pepsi) y **ciclos sincronizados** → Pendulum descompone en modos normales
- Si STL muestra **estacionalidad múltiple** → Pendulum captura las interacciones

**Transferencia de datos:**
- `supply_demand_normalized.csv` → input para PCA de modos
- `supply_sku_correlation.csv` → matriz de acoplamiento
- Ciclos detectados → períodos a usar en descomposición de modos

---

## Referencias

- **Fourier (1822):** *Théorie analytique de la chaleur* — trabajo original sobre descomposición en frecuencias
- **Cleveland et al. (1990):** *STL: A seasonal-trend decomposition* — statsmodels.tsa.seasonal.STL
- **Torrence & Compo (1998):** *A practical guide to wavelet analysis* — aplicación a ciencias
- **BCRP (2024):** Estadísticas — Series de tiempo. https://estadisticas.bcrp.gob.pe

---

## Autor & Versión

- **Versión:** 1.0
- **Framework:** Quant-Supply Hybrid (Física — Bloque Extendido)
- **Última actualización:** 2025-01-29

