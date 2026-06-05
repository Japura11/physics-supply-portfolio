# Physics-Supply Portfolio

**Autor:** Richard Alburquerque Cruz ([@Japura11](https://github.com/Japura11))
**Descripción:** Portafolio de **5 modelos de física clásica** adaptados a problemas de
Finanzas y Supply Chain con datos peruanos (BCRP, INEI, BVL, Alicorp). Cada modelo trae
**dos notebooks**: *Finance Concept* (el modelo en su lectura financiera) y *Supply
Adaptation* (la aplicación directa a cadena de suministro).

> Complementa al portafolio cuantitativo de Data Science
> [`quant-supply-portfolio`](https://github.com/Japura11/quant-supply-portfolio) (10 modelos).

---

## Los 5 modelos

| # | Modelo físico | Idea central | Adaptación a Supply Chain |
|---|---------------|--------------|----------------------------|
| 01 | **Fourier** (1822) | Análisis espectral (FFT + STL): descomponer una señal en sus ciclos | Detectar estacionalidades y ciclos de demanda por SKU |
| 02 | **Péndulo / Osciladores** | Oscilaciones y acoplamientos entre sistemas | Acoplamientos entre SKUs/factores (vía PCA) |
| 03 | **Ley de Hooke** (1678) | Elasticidad: respuesta dinámica con lag a un shock (`F = -k·x`) | Elasticidad precio–demanda y velocidad de ajuste (SARIMAX) |
| 04 | **Modelo de Bass** (1969) | Curva S de adopción: innovadores + imitadores | Ciclo de vida de nuevos SKUs y forecast de adopción |
| 05 | **Difusión del calor** (Fourier, 1822) | Propagación espacio-temporal de un shock | Cómo una promoción/shock se propaga entre ciudades |

---

## Ver los notebooks (renderizado)

GitHub puede fallar al renderizar `.ipynb` con outputs grandes. Por eso el repo publica
versiones **HTML estáticas** (gráficos embebidos) vía **GitHub Pages** — sin depender de
servicios externos ni rate limits:

### 👉 [japura11.github.io/physics-supply-portfolio](https://japura11.github.io/physics-supply-portfolio/)

| Modelo | Finance Concept | Supply Adaptation |
|--------|-----------------|-------------------|
| 01 · Fourier | [ver](https://japura11.github.io/physics-supply-portfolio/01_FOURIER_1_Finance_Concept.html) | [ver](https://japura11.github.io/physics-supply-portfolio/01_FOURIER_2_Supply_Adaptation.html) |
| 02 · Péndulo | [ver](https://japura11.github.io/physics-supply-portfolio/02_PENDULUM_1_Finance_Concept.html) | [ver](https://japura11.github.io/physics-supply-portfolio/02_PENDULUM_2_Supply_Adaptation.html) |
| 03 · Hooke | [ver](https://japura11.github.io/physics-supply-portfolio/03_HOOKE_1_Finance_Concept.html) | [ver](https://japura11.github.io/physics-supply-portfolio/03_HOOKE_2_Supply_Adaptation.html) |
| 04 · Bass | [ver](https://japura11.github.io/physics-supply-portfolio/04_BASS_1_Finance_Concept.html) | [ver](https://japura11.github.io/physics-supply-portfolio/04_BASS_2_Supply_Adaptation.html) |
| 05 · Heat Diffusion | [ver](https://japura11.github.io/physics-supply-portfolio/05_HEAT_DIFFUSION_1_Finance_Concept.html) | [ver](https://japura11.github.io/physics-supply-portfolio/05_HEAT_DIFFUSION_2_Supply_Adaptation.html) |

> Los HTML viven en `docs/` y se regeneran con
> `jupyter nbconvert --to html --embed-images --output-dir docs <notebooks>`.

---

## Estructura del repositorio

```
physics-supply-portfolio/
├── 01_FOURIER/
│   ├── 01_FOURIER_1_Finance_Concept.ipynb
│   ├── 01_FOURIER_2_Supply_Adaptation.ipynb
│   ├── 01_FOURIER_README.md
│   └── data/                  ← gráficos (PNG) + CSV/JSON generados al ejecutar
├── 02_PENDULUM/
├── 03_HOOKE/
├── 04_BASS/
├── 05_HEAT_DIFFUSION/
└── README.md                  ← este archivo
```

Cada carpeta `data/` incluye los dashboards (`*_dashboard.png`), los EDA (`*_eda.png`),
las tablas de resultados (`.csv`) y un `validation_*.json` con el resumen del modelo.

---

## Cómo ejecutarlos

```bash
# Entorno (Python 3.10):
conda create -n entorno_quant python=3.10
conda activate entorno_quant
pip install numpy pandas matplotlib seaborn scipy statsmodels scikit-learn

# Abrir cualquier notebook y ejecutar de arriba a abajo.
# Cada notebook regenera su carpeta data/ con todos los gráficos.
```

Los notebooks usan `np.random.seed(42)`, por lo que los datos simulados y los gráficos
son **reproducibles**.

> **Nota sobre los datos:** las series son simulaciones calibradas con rangos reales de
> fuentes públicas peruanas (BCRP, INEI, BVL) y ciclos típicos de Alicorp. Sirven para
> mostrar la mecánica de cada modelo de forma reproducible, sin depender de descargas.
