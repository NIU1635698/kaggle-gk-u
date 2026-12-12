# Cas Kaggle · ¿Quién ganará la partida? League of Legends SOLO-Q

**Alvaro Talavero Gonzalez · NIU 1645698** · Aprenentatge Computacional (APC), UAB

## Pregunta

A partir del estado de una partida clasificatoria de League of Legends en un minuto concreto (diferencia de oro y experiencia, kills, dragones, barones, torres…), **¿ganará el equipo?** Es una clasificación binaria (`hasWon`), y el resultado que interesa es la **probabilidad de victoria** en cada momento.

## Base de datos

[League of Legends SOLO-Q Ranked Games](https://www.kaggle.com/datasets/bobbyscience/league-of-legends-soloq-ranked-games) (Kaggle, *bobbyscience*): 242.572 filas y 24.912 partidas. De cada partida hay una foto cada 2 minutos, desde el minuto 10 hasta el final, desde el punto de vista de uno de los dos equipos. Son 59 columnas, todas numéricas.

**Cada partida aparece en varias filas**, así que la partición train/test y la validación cruzada se hacen **por partidas** (`gameId` como grupo). `gameDuration` se descarta porque solo se conoce al final de la partida (sería fuga de información).

## Resultados principales

| | AUC test | Accuracy test |
|---|---|---|
| Clase mayoritaria | 0.500 | 0.506 |
| Regla del oro (`goldDiff > 0`) | 0.865 | 0.782 |
| **Regresión logística (modelo final)** | **0.884** | **0.797** |

- Se comparan 4 modelos (regresión logística, KNN, Random Forest y HistGradientBoosting) con `StratifiedGroupKFold` (5 folds agrupados por partida) y búsqueda de hiperparámetros dentro de un `Pipeline`.
- La regresión logística, el Random Forest y el HGB quedan **empatados** (AUC entre 0.880 y 0.882 en validación cruzada con todo el train, desviación ±0.003). Por el criterio fijado antes de mirar el test, se elige el más simple: **regresión logística con `C = 0.001`**.
- Las probabilidades están bien calibradas. El modelo acierta el 97.5 % a menos de 2 minutos del final y el 56 % a más de 20: lo que no acierta es, sobre todo, incertidumbre real de la partida.
- Validar con folds por filas en lugar de por partidas infla la accuracy de un KNN(1) de 0.709 a 0.855.

![Comparación de modelos](figures/comparacion_modelos.png)
![Resultados en test](figures/resultados_test.png)
![Análisis por grupos](figures/analisis_grupos.png)

## Estructura

```
.
├── data/                      # aquí va lol_ranked_games.csv (no se sube: 38 MB)
├── figures/                   # figuras clave que genera el notebook
├── notebooks/
│   └── cas_kaggle_lol.ipynb   # todo el caso, ejecutado de principio a fin
├── requirements.txt
└── README.md
```

## Cómo ejecutarlo

1. Descarga `lol_ranked_games.csv` desde [Kaggle](https://www.kaggle.com/datasets/bobbyscience/league-of-legends-soloq-ranked-games) y déjalo en `data/`.
2. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
3. Ejecuta el notebook:
   ```bash
   cd notebooks
   jupyter nbconvert --to notebook --execute --inplace cas_kaggle_lol.ipynb
   ```
   O ábrelo con Jupyter y ejecuta todas las celdas. Tarda unos 10 minutos con 2 núcleos (la búsqueda de hiperparámetros del Random Forest y del KNN es lo más lento). En Colab, sube el CSV a la carpeta de trabajo y el notebook lo encontrará.

La semilla está fijada (`RANDOM_STATE = 42`) en la partición, la validación cruzada, la muestra y los modelos, así que los resultados se reproducen.

## Declaración de uso de IA

Se ha utilizado **Claude (Anthropic)** como asistente para estructurar el notebook, escribir y revisar el código y redactar parte de las explicaciones. El código se ha ejecutado de principio a fin y los resultados se han revisado.
