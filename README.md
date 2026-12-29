# Aprendizaje-automatico

# Análisis del analfabetismo en las provincias argentinas

Proyecto de la materia **Aprendizaje Automático I** (ISTEA, 2° cuatrimestre 2026, Lic. Javier Di Salvo).

## Objetivo

Estimar el nivel de analfabetismo a partir de la deserción escolar y la mortalidad infantil, y agrupar las provincias según sus similitudes.

## Datos

`Tabla_GDP_1parcial.xlsx`: indicadores socioeconómicos de las provincias argentinas.

| Variable | Descripción | Rol |
|---|---|---|
| `illiteracy` | Analfabetismo | Variable respuesta |
| `school_dropout` | Deserción escolar | Predictora |
| `birth_mortal` | Mortalidad infantil | Predictora |

## Preprocesamiento

1. Verificación de tipos de datos.
2. Eliminación de registros duplicados (quedan 22 provincias).
3. Imputación de valores faltantes con la media.
4. Estandarización (puntaje Z).

## Parte 1: árboles y clasificación

### Árbol de regresión

| Métrica | Sin podar | Podado (`max_depth=4`) |
|---|---|---|
| MAE | 1,257 | 1,585 |
| MSE | 4,464 | 4,268 |
| RMSE | 2,113 | 2,066 |
| R² | -0,376 | -0,315 |

La poda mejora levemente MSE, RMSE y R², pero empeora el MAE. Como el R² es negativo en ambos, ninguno predice mejor que usar el promedio.

### Clasificación del analfabetismo (bajo, medio, alto)

| Modelo | Accuracy |
|---|---|
| Naïve Bayes | 0,43 |
| Random Forest | 0,14 |

## Parte 2: regresión lineal y clustering

### Regresión lineal múltiple (80/20)

`illiteracy = 3,714 + 1,480 · z_school_dropout - 0,254 · z_birth_mortal`

| MAE | MSE | RMSE | R² |
|---|---|---|---|
| 2,409 | 6,729 | 2,594 | -8,32 |

### Clustering (deserción escolar y analfabetismo)

- **Jerárquico (single-link, corte en 0,8):** 3 grupos, de 15, 4 y 3 provincias.
- **K-means (k=3):** grupos de 13, 6 y 3 provincias, con silhouette 0,506 e inercia 10,107.

Ambos métodos aíslan a Chaco, Misiones y Santiago del Estero, con analfabetismo muy alto.

## Conclusiones

- Con estos datos, los modelos predictivos no logran un desempeño aceptable.
- El clustering permite describir perfiles provinciales diferenciados.
- La muestra es muy chica, por lo que las métricas en prueba son inestables.

**Próximos pasos:** ampliar la muestra, incorporar variables como pobreza o ingresos y usar validación cruzada.

## Cómo ejecutarlo

1. Abrir `PrimerParcialAAI.ipynb` en Google Colab.
2. Subir `Tabla_GDP_1parcial.xlsx` a Drive y ajustar la ruta en `pd.read_excel`.
3. Ejecutar las celdas en orden.

**Tecnologías:** Python, pandas, NumPy, scikit-learn, Matplotlib, seaborn.

