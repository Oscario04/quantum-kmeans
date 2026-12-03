# Quantum K-Means ⚛️: ¿mejora la computación cuántica al clustering?

**Investigación de tesis (en curso)** · Licenciatura en Inteligencia Artificial y Ciencia de Datos · CUGDL, Universidad de Guadalajara

En lugar de medir las distancias entre puntos y centroides con la fórmula clásica, este proyecto las estima **con circuitos cuánticos (swap-test en Qiskit)**. Después compara el resultado contra K-Means clásico en datos con distintas formas, dimensiones y niveles de ruido.

![Precisión del swap-test según la cantidad de shots](results/figures/08_estudio_shots.png)

## Pregunta de investigación

¿En qué condiciones un K-Means con distancias estimadas por circuitos cuánticos alcanza la calidad del K-Means clásico, y cuánto le afectan el número de mediciones (*shots*) y el ruido del hardware?

## Cómo funciona

```mermaid
flowchart LR
    A[Datos sintéticos<br/>4 familias · 3 dificultades] --> B[Normalización<br/>y codificación en qubits]
    B --> C{Embedding}
    C --> D[Amplitude]
    C --> E[Angle]
    D --> F[Swap-test<br/>Qiskit Aer]
    E --> F
    F --> G[Solapamiento → distancia]
    G --> H[K-Means iterativo<br/>asignar · actualizar centroides]
    H --> I[ARI · NMI · Silhouette<br/>vs K-Means clásico]
```

1. **Datos con dificultad controlada:** gaussianos, lunas, espirales y datos con valores atípicos, cada uno en nivel fácil, medio y difícil, de 2 a 32 dimensiones.
2. **Codificación cuántica:** cada punto se convierte en un estado cuántico con *amplitude embedding* o *angle embedding*.
3. **Swap-test:** un circuito estima qué tanto se parecen dos estados, y ese parecido se convierte en una distancia.
4. **K-Means cuántico:** mismo algoritmo y mismos centroides iniciales que el clásico, para que la comparación sea justa; solo cambia cómo se miden las distancias.

## Resultados principales

**El swap-test converge al valor correcto.** El error de la distancia baja a medida que aumentan los shots:

| Embedding | 256 shots | 1,024 shots | 4,096 shots |
|---|---:|---:|---:|
| Amplitude (MAE) | 0.035 | 0.023 | **0.011** |
| Angle (MAE) | 0.030 | 0.015 | **0.009** |

**El ruido del hardware afecta mucho más al amplitude embedding.** En la simulación con ruido de puertas y de lectura, su error sube de 0.031 a 0.198 (6.3 veces). El del angle embedding sube de 0.019 a 0.052 (2.8 veces).

**La calidad del clustering depende más de la forma de los datos que del método** (ARI, donde 1 es un agrupamiento perfecto):

| Familia | Clásico | Cuántico (amplitude) | Cuántico (angle) |
|---|---:|---:|---:|
| Gaussianos | 1.00 | **1.00** | 0.79 |
| Con valores atípicos | 1.00 | **1.00** | **1.00** |
| Lunas | 0.42 | 0.31 | 0.22 |
| Espirales | −0.02 | −0.02 | −0.02 |

- En datos bien separados, el K-Means cuántico con amplitude embedding **iguala al clásico**.
- En lunas, el K-Means clásico también falla (ARI 0.46), mientras que DBSCAN y Spectral aciertan en el nivel fácil (ARI 1.0). El límite viene de K-Means, que asume grupos redondos, no de medir las distancias con circuitos cuánticos. En espirales fallan los tres métodos.
- **El costo:** en simulación, el método cuántico tarda segundos donde el clásico tarda milisegundos. Es una prueba de concepto, no una ventaja de velocidad.

> Estos son resultados preliminares de una investigación en curso, obtenidos con simulador (Qiskit Aer), no con hardware cuántico real.

## Contenido del repositorio

| Ruta | Qué contiene |
|---|---|
| [`notebooks/quantum_kmeans.ipynb`](notebooks/quantum_kmeans.ipynb) | Todo el experimento, en 27 bloques: datos, baselines, swap-test, K-Means cuántico, shots, ruido, estadística y visualizaciones |
| [`results/`](results) | Resultados en CSV (incluye un experimento clásico de 1,500 corridas) |
| [`results/figures/`](results/figures) | Las 10 gráficas principales |
| [`configuracion.json`](configuracion.json) | Familias, dimensiones, shots y repeticiones usadas |

## Cómo reproducirlo

El notebook está pensado para **Google Colab** y no necesita GPU ni computadora cuántica real.

1. Abre `notebooks/quantum_kmeans.ipynb` en Colab.
2. Corre las celdas en orden. La primera instala las librerías.

Para correrlo en tu computadora: `pip install -r requirements.txt` y ábrelo con Jupyter.

## Tecnologías

`Qiskit` · `Qiskit Aer` · `scikit-learn` · `NumPy` · `pandas` · `SciPy` · `statsmodels` · `Matplotlib` · `Seaborn`

## Siguientes pasos

- Pruebas estadísticas emparejadas con 25 repeticiones por configuración.
- Pruebas en hardware real de IBM Quantum.
- Mitigación de errores para el amplitude embedding.

---

Hecho por [Oscar Guzmán](https://github.com/Oscario04) · [LinkedIn](https://www.linkedin.com/in/oscar-guzman-496329280)
