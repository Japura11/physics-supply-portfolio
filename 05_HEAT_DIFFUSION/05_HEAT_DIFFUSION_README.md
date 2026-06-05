# 05 · Heat Diffusion: Spatial Shock Propagation & Network Dynamics

**Módulo del framework:** Ecuaciones diferenciales parciales (PDE) — Difusión espacial  
**Campo de origen:** Ecuación de Fourier (1822) → Conducción térmica → Difusión de contaminantes → **Propagación de shocks en redes de supply chain**  
**Aplicación Supply Chain:** Modelar cómo cambios (precios, promos, shocks de demanda) se propagan geográficamente → planning regional diferenciado → optimización logística espacial

---

## Estructura

```
05_HEAT_DIFFUSION/
├── 1_Finance_Concept.ipynb           ← PDE sobre propagación de shock de tasas BCRP por 5 ciudades
├── 2_Supply_Adaptation.ipynb         ← PDE sobre propagación de promoción Alicorp por red de distribución
├── README.md
└── data/
    ├── diffusion_shock_propagation.csv    ← Matriz espacio-tiempo (ciudades × meses)
    ├── diffusion_analysis.csv            ← Tabla: ciudad, distancia, tiempo llegada, máximo, atenuación
    ├── supply_propagated_demand.csv      ← Demanda total (baseline + shock propagado)
    ├── supply_impact_analysis.csv        ← Impacto regional de promoción
    ├── finance_eda.png                   ← EDA: series temporales + heatmap
    ├── finance_dashboard.png             ← 4 paneles: atenuación + velocidad + snapshots + gaussiana
    ├── supply_eda.png                    ← EDA: demanda total + demanda adicional
    ├── supply_dashboard.png              ← 4 paneles: impacto + timing + heatmap + comparación
    ├── validation_finance.json           ← Metadatos Finance
    └── validation_supply.json            ← Metadatos Supply
```

---

## Dataset

| Notebook | Dataset | Fuente | Notas |
|----------|---------|--------|-------|
| Finance | 5 ciudades peruanas (red espacial 1D) | Simulación calibrada | Lima → Callao → Huancayo → Ica → Arequipa |
| Finance | Shock de tasa de interés (+2%) | BCRP (epicentro) | Se propaga espacialmente por 36 meses |
| Supply | 5 ciudades, red de distribución | Simulación calibrada | Misma geometría espacial |
| Supply | Shock de promoción (+40% demanda) | Alicorp (epicentro Lima) | Se propaga por 24 meses |

---

## Modelos Matemáticos

### 1. Ecuación de Difusión (PDE Continua)

**Forma clásica:**

$$\frac{\partial u}{\partial t} = D \frac{\partial^2 u}{\partial x^2}$$

Donde:
- **u(x,t)** = intensidad del fenómeno (shock %, cambio demanda, etc.) en posición x, tiempo t
- **D** = coeficiente de difusión (velocidad de propagación)
  - Unidades: [distancia²]/[tiempo]
  - Alto D: información/materiales viajan rápido
  - Bajo D: infraestructura lenta, comunicación fragmentada
- **x** = posición espacial (kilómetros)
- **t** = tiempo

**Interpretación:**
- **∂u/∂t** = cómo cambia el shock con el tiempo en cada ubicación
- **∂²u/∂x²** = curvatura espacial (si hay diferencias entre vecinos)
- La ecuación dice: "El cambio temporal es proporcional a la curvatura espacial"

### 2. Solución Analítica (Impulso Puntual)

**Caso especial:** Shock concentrado en x=0 en t=0

$$u(x,t) = \frac{\Delta u}{\sqrt{4\pi D t}} \exp\left(-\frac{x^2}{4Dt}\right)$$

**Propiedades:**

| Propiedad | Fórmula | Significado |
|-----------|---------|-------------|
| Amplitud en epicentro | Decae como 1/√t | Shock se "diluje" en el espacio |
| Rango característico | σ(t) = 2√(Dt) | Distancia típica alcanzada en tiempo t |
| Forma | Gaussiana | Campana que se ensancha y aplana |
| Velocidad de frente | v = 2√D | Velocidad a la que viaja el "borde" del shock |

### 3. Forma Discreta (Diferencias Finitas)

En práctica, usamos **método de diferencias finitas** para resolver PDE en red espacial discreta.

**Ecuación recurrente:**

$$u_i(t+1) = u_i(t) + \lambda[u_{i+1}(t) - 2u_i(t) + u_{i-1}(t)]$$

Donde:
- **u_i(t)** = shock en ciudad i en mes t
- **λ = D·Δt / Δx²** = parámetro de estabilidad numérica
- **Δt** = paso temporal (1 mes)
- **Δx** = espaciamiento entre ciudades

**Condición de estabilidad (Courant-Friedrichs-Lewy):**

```
λ ≤ 0.5  (necesario para convergencia numérica)
```

Si λ > 0.5, la solución diverge (explota numéricamente).

### 4. Superposición (Múltiples Shocks)

Para varios shocks simultáneos en distintas ubicaciones:

$$u(x,t) = \sum_i \frac{\Delta u_i}{\sqrt{4\pi D t}} \exp\left(-\frac{(x-x_i)^2}{4Dt}\right)$$

Los términos se **suman** (principio de superposición lineal).

---

## Interpretación de Resultados

### Finance (Propagación de Shock de Tasas)

**Escenario:**
- BCRP sube tasa en +2% (epicentro Lima)
- Propaga a provincias con D ~ 50 km²/mes

**Esperado:**
- Lima: impacto máximo inmediato (+2%)
- Callao (15 km): impacto ~1.8% en semana 1
- Huancayo (250 km): impacto ~0.5% en mes 3
- Arequipa (1000 km): impacto ~0.1% en mes 12+

**Implicación:**
- Tesorería debe reaccionar diferente por región
- Provincias tienen lag significativo (6-12 meses)
- Oportunidades de arbitraje temporal

### Supply (Propagación de Shock de Demanda)

**Escenario:**
- Promoción fuerte en Lima +40% demanda
- Propaga por red con D ~ 40 km²/mes (infraestructura logística más lenta)

**Esperado:**
- Lima: impacto máximo mes 0-1
- Callao: pico mes 2-3
- Huancayo: pico mes 5-6
- Arequipa: pico mes 10-12

**Implicación:**
- Reabastecimiento debe ser **temporal diferenciado**
- No "equiparar" niveles de stock (son diferentes por región)
- Planning debe anticipar 6-12 meses antes de provincias

---

## Flujo de Trabajo

```
1. DEFINIR RED ESPACIAL
   - Ciudades / ubicaciones
   - Distancias entre ellas
   ↓
2. ESTIMAR COEFICIENTE DE DIFUSIÓN (D)
   - Desde histórico de shocks anteriores
   - O: usa benchmarks por industria
   ↓
3. DISCRETIZAR PDE
   - Transformar a diferencias finitas
   - Validar estabilidad (λ ≤ 0.5)
   ↓
4. SIMULAR PROPAGACIÓN
   - Para cada paso temporal:
     u_i(t+1) = u_i(t) + λ·[u_{i+1} - 2u_i + u_{i-1}]
   - 36-24 meses según caso
   ↓
5. ANALIZAR RESULTADOS
   - Tiempo de llegada a cada ubicación
   - Magnitud máxima alcanzada
   - Velocidad de atenuación
   ↓
6. PLANIFICAR OPERACIONES
   - Timing diferenciado por ubicación
   - Stock regional variable
   - Logística coordinada
```

---

## Validación y Quality Checks

Cada notebook genera **validation_[finance/supply].json** con:
- Coeficiente de difusión D
- Parámetro de estabilidad λ
- Tiempo de llegada a ubicaciones lejanas
- Magnitud máxima alcanzada
- Comparación teoría vs simulación

Ejemplo:
```json
{
  "diffusion_coefficient_D": 50,
  "lambda_stability": 0.0004,
  "time_to_furthest_city_months": 15,
  "max_shock_distant_city_%": 0.1,
  "interpretation": "Shock se propaga lentamente (15 meses) a Arequipa"
}
```

---

## Requisitos

```bash
pip install numpy pandas matplotlib scipy scikit-learn
```

---

## Conexión con Framework Completo

✅ **HEAT DIFFUSION es el MODELO 5/5**

**El framework Quant-Supply Hybrid está COMPLETO:**

| Modelo | Clase | Concepto | Aplicación |
|--------|-------|---------|------------|
| **01_FOURIER** | Análisis de frecuencias | Descomposición espectral | Ciclos + estacionalidad |
| **02_PENDULUM** | Sistemas acoplados | PCA, modos normales | Acoplamientos entre SKUs |
| **03_HOOKE** | Elasticidad dinámica | ARIMAX, lag temporal | Respuesta precio-demanda |
| **04_BASS** | Dinámicas de adopción | Curva S logística | Crecimiento nuevos productos |
| **05_HEAT_DIFFUSION** | Ecuaciones diferenciales | PDE de difusión | Propagación espacial shocks |

**Permite modelar:**
- Ciclos complejos (Fourier + Bass)
- Correlaciones dinámicas (Pendulum + Hooke)
- Redes multiregionales (Heat diffusion)
- Stress tests temporales + espaciales
- Optimización Supply Chain integrada

---

## Referencias

- **Fourier, J. (1822):** *Théorie analytique de la chaleur* — trabajo original sobre ecuación de difusión
- **Evans, L. C. (2010):** *Partial Differential Equations* — teoría moderna de EDPs
- **Strauss, W. A. (2008):** *Partial Differential Equations: An Introduction* — aplicaciones práticas
- **Murray, J. D. (2002):** *Mathematical Biology I: An Introduction* — aplicaciones ecológicas y epidemiológicas

---

## Autor & Versión

- **Versión:** 1.0 — **FRAMEWORK COMPLETO**
- **Modelos:** 5 (FOURIER, PENDULUM, HOOKE, BASS, HEAT_DIFFUSION)
- **Notebooks:** 10 (Finance + Supply para cada modelo)
- **Framework:** Quant-Supply Hybrid
- **Última actualización:** 2025-01-29

---

## 🎉 STATUS: FRAMEWORK ENTREGADO Y VALIDADO

