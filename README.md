# 🐱 cookie-cats-retention · Test A/B de Retención en un Juego Móvil

[🇬🇧 Read in English](#en) | [🇦🇷 Leer en Español](#es)

[![Python](https://img.shields.io/badge/Python-3-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![fetchcache](https://img.shields.io/badge/Cache-fetchcache-4B5563?style=flat)](https://github.com/hh-bb/fetchcache)

---

<a id="en"></a>
## 🇬🇧 English Version

### 📌 Overview
Moving a paywall gate from level 30 to level 40 in a mobile game. Did it hurt retention? 90,189 players, randomised at install.

![retention](figures/retention.png)

### 🏆 Key Results
**Keep the gate at 30.** 7-day retention drops from 19.0% to 18.2% when it moves to 40.

| | gate 30 | gate 40 | diff | p | P(gate 30 better) |
|---|---|---|---|---|---|
| 1-day retention | 44.8% | 44.2% | 0.59 pp | 0.074 | 96% |
| 7-day retention | 19.0% | 18.2% | 0.82 pp | 0.002 | 99.9% |

- **Sample ratio mismatch.** 44,700 vs 45,489 players. A fair 50/50 split gives a gap that big less than 1% of the time (chi-square p = 0.009). The extra gate 40 players look normal on zero-round share, but this is the first thing to raise with engineering.
- **One player with 49,854 rounds**, about 3,500 a day, likely a bot. Doesn't matter for retention (one yes/no among 90k), would matter for rounds.
- **Power.** The test could detect about 0.73 pp on 7-day retention and 0.93 pp on 1-day. 7-day clears the bar and 1-day doesn't: "not significant" there means too small to see, not zero.

### 🧭 Methodology
- Wilson intervals for the rates.
- Two-proportion z-test and a bootstrap of the difference.
- Beta-Binomial posterior with a flat prior for P(better) and expected loss.
- MDE at 80% power, 5% significance.
- Intention to treat. Comparing only players who reached the gate sounds right, but rounds played happen after assignment and the gate changes them, so filtering on them breaks the randomisation.

### 📁 Project Structure
- `ab_test.ipynb`: the full analysis
- `data.lock`: dataset pinned by hash with [fetchcache](https://github.com/hh-bb/fetchcache)
- `figures/`: charts used here

### ▶️ How to Run
`pip install -r requirements.txt`
`fetchcache pull`
`jupyter nbconvert --execute --to notebook --inplace ab_test.ipynb`

### 📊 Visualizations
![bootstrap](figures/bootstrap.png)

![rounds](figures/rounds.png)

### ⚠️ Caveats & Data
- The unbalanced split doesn't invalidate the result, but in a real company you'd find out why it happened before shipping.
- Why a later gate would hurt is a hypothesis (the forced break comes while players are still keen), not something this data shows.
- Data: the Cookie Cats dataset (originally a DataCamp project) from the [ryanschaub](https://github.com/ryanschaub/Mobile-Games-A-B-Testing-with-Cookie-Cats) mirror.

---

<a id="es"></a>
## 🇦🇷 Versión en Español

### 📌 Descripción General
Mover una barrera de pago del nivel 30 al nivel 40 en un juego móvil. ¿Afectó la retención? 90.189 jugadores, asignados al azar al instalar.

![retention](figures/retention.png)

### 🏆 Resultados Clave
**Mantener la barrera en el nivel 30.** La retención a 7 días baja de 19,0% a 18,2% cuando pasa al 40.

| | barrera 30 | barrera 40 | dif. | p | P(30 mejor) |
|---|---|---|---|---|---|
| retención 1 día | 44,8% | 44,2% | 0,59 pp | 0,074 | 96% |
| retención 7 días | 19,0% | 18,2% | 0,82 pp | 0,002 | 99,9% |

- **Desbalance en la asignación (*sample ratio mismatch*).** 44.700 contra 45.489 jugadores. Un reparto 50/50 justo da una diferencia así menos del 1% de las veces (chi-cuadrado p = 0,009). Los jugadores de más en el grupo 40 se ven normales en la proporción de cero rondas, pero es lo primero que hay que consultar con ingeniería.
- **Un jugador con 49.854 rondas**, unas 3.500 por día, probablemente un bot. No importa para la retención (un sí/no entre 90 mil), sí importaría para las rondas.
- **Potencia.** El test podía detectar unos 0,73 pp en la retención a 7 días y 0,93 pp a 1 día. A 7 días supera el umbral y a 1 día no: "no significativo" ahí quiere decir demasiado chico para verlo, no cero.

### 🧭 Metodología
- Intervalos de Wilson para las tasas.
- Test z de dos proporciones y *bootstrap* de la diferencia.
- Posterior Beta-Binomial con *prior* plano para P(mejor) y pérdida esperada.
- Efecto mínimo detectable (MDE) con 80% de potencia y 5% de significancia.
- Intención de tratar. Comparar solo a quienes llegaron a la barrera parece lógico, pero las rondas jugadas ocurren después de la asignación y la barrera las cambia, así que filtrar por ellas rompe la aleatorización.

### 📁 Estructura del Proyecto
- `ab_test.ipynb`: el análisis completo
- `data.lock`: dataset fijado por hash con [fetchcache](https://github.com/hh-bb/fetchcache)
- `figures/`: los gráficos de este README

### ▶️ Cómo Ejecutarlo
`pip install -r requirements.txt`
`fetchcache pull`
`jupyter nbconvert --execute --to notebook --inplace ab_test.ipynb`

### 📊 Visualizaciones
![bootstrap](figures/bootstrap.png)

![rounds](figures/rounds.png)

### ⚠️ Limitaciones y Datos
- El desbalance no invalida el resultado, pero en una empresa real habría que averiguar por qué pasó antes de salir a producción.
- Por qué una barrera más tardía empeoraría la retención es una hipótesis (la pausa forzada llega cuando los jugadores todavía están enganchados), no algo que estos datos muestren.
- Datos: el dataset de Cookie Cats (originalmente un proyecto de DataCamp) desde el *mirror* de [ryanschaub](https://github.com/ryanschaub/Mobile-Games-A-B-Testing-with-Cookie-Cats).

---

<a id="disclaimer--aviso"></a>
## ⚠️ Disclaimer · Aviso
**🇬🇧** A/B test analysis on a public dataset.

**🇦🇷** Análisis de un test A/B sobre un dataset público.
