Bienvenido a la página de la Wiki dedicada al análisis de complejidad de bubble sort, insertion sort y quick sort.

## Contenido
1. [Introducción](#introducción)
2. [Algoritmos Analizados](#algoritmos-analizados)
3. [Metodología de Benchmarking](#metodología-de-benchmarking)
4. [Resultados y Gráficas](#resultados-y-gráficas)
5. [Validación Estadística](#validación-estadística)
6. [Cómo Reproducir el Análisis](#cómo-reproducir-el-análisis)

---

## Introducción
El objetivo de este análisis es evaluar el rendimiento experimental de tres algoritmos fundamentales de ordenamiento y comparar los resultados obtenidos con sus complejidades asintóticas teóricas ($O(n^2)$ y $$O(n \log n)$$).

## Algoritmos Analizados
*   **Bubble Sort:** Algoritmo de intercambio con complejidad teórica $O(n^2)$.
*   **Insertion Sort:** Algoritmo de inserción con complejidad teórica $O(n^2)$.
*   **Quicksort:** Algoritmo de "divide y vencerás" con complejidad promedio $O(n \log n)$.

## Metodología de Benchmarking
El análisis se automatizó mediante un script de Python y un Jupyter Notebook. La metodología consistió en:
*   **Tamaños de entrada ($n$):** Pruebas desde $n=10$ hasta $n=1000$.
*   **Múltiples Ensayos:** Se realizaron 10 intentos por cada tamaño de entrada para mitigar la variabilidad del sistema.
*   **Estadísticas:** Se calculó el promedio (mean) y la desviación estándar (std) para cada algoritmo.
*   **Entorno:** Los tiempos se midieron en nanosegundos utilizando `time.perf_counter_ns()`.

```mermaid
%%{init: {"theme":"dark","flowchart":{"htmlLabels":true}} }%%
flowchart TD
    Start([Inicio del Análisis]) --> Import[1. Importación de Librerías<br/>time, numpy, pandas, matplotlib,<br/>seaborn, statsmodels]
    Import --> AlgoImport[2. Importación de Algoritmos<br/>bubble_sort, insertion_sort, quicksort]
    AlgoImport --> DefMeasure[3. Definir Función measure_time<br/>Mide tiempo en nanosegundos<br/>usando time.perf_counter_ns]
    DefMeasure --> DefBench[4. Definir Función benchmark_algorithms<br/>Parámetros: tamaños de entrada, trials]
    DefBench --> RunBench{5. Ejecutar Benchmarking}
    RunBench --> Loop1[Para cada tamaño n:<br/>10, 50, 100, 250, 500, 750, 1000]
    Loop1 --> Loop2[Para cada trial 1-10:<br/>Generar lista aleatoria S]
    Loop2 --> Measure[Medir tiempo de ejecución<br/>de cada algoritmo con S]
    Measure --> Store[Almacenar en DataFrame:<br/>n, tiempo_bubble, tiempo_insertion,<br/>tiempo_quicksort]
    Store --> MoreTrials{¿Más trials?}
    MoreTrials -->|Sí| Loop2
    MoreTrials -->|No| MoreSizes{¿Más tamaños?}
    MoreSizes -->|Sí| Loop1
    MoreSizes -->|No| Stats[6. Calcular Estadísticas<br/>Agrupar por n y calcular<br/>media y desviación estándar]
    Stats --> Plot1[7. Visualización de Complejidad<br/>Gráfica tiempo vs n con barras de error<br/>Escala logarítmica en eje Y]
    Plot1 --> Regression[8. Análisis de Regresión]
    Regression --> RegBubble[8a. Regresión Bubble Sort<br/>Modelo: tiempo ~ n²]
    RegBubble --> RegInsertion[8b. Regresión Insertion Sort<br/>Modelo: tiempo ~ n²]
    RegInsertion --> RegQuick[8c. Regresión Quicksort<br/>Modelo: tiempo ~ n·log₂n]
    RegQuick --> Plot2[9. Visualización de Regresiones<br/>3 subgráficas con ajustes lineales<br/>para validar complejidad teórica]
    Plot2 --> Results[10. Resultados y Conclusiones<br/>Validación de:<br/>O n² para Bubble e Insertion<br/>O n log n para Quicksort]
    Results --> End([Fin del Análisis])

    style Start fill:#7C3AED
    style End fill:#DB2777
    style RunBench fill:#C026D3
    style Regression fill:#C026D3
    style Results fill:#0891B2
```
## Resultados y Gráficas

### Complejidad Experimental (Tiempo vs n)
En esta gráfica se observa cómo aumenta el tiempo de ejecución a medida que crece el tamaño de la lista. La escala logarítmica permite apreciar la gran eficiencia de Quicksort frente a los métodos cuadráticos.

<img width="1014" height="556" alt="image" src="https://github.com/user-attachments/assets/9f356114-4bf1-4a16-8883-efb76d85cca2" />

## Validación Estadística

Utilizamos el método de **Mínimos Cuadrados Ordinarios (OLS)** para ajustar modelos matemáticos a nuestros datos experimentales.

### ¿Qué representa la gráfica `plot_fit`?
Esta visualización compara nuestras mediciones reales con la predicción del modelo teórico:
*   **Puntos (Observed):** Los datos recolectados en el benchmark.
*   **Línea/Diamantes (Fitted):** La curva matemática que mejor describe el comportamiento del algoritmo.

<img width="1780" height="483" alt="image" src="https://github.com/user-attachments/assets/8692b2fb-116f-46e7-9a05-0421f1e7c49e" />

### Interpretación de la Regresión
*   **R-squared ($R^2$):** Un valor cercano a **1.0** confirma que el algoritmo se comporta exactamente como predice el modelo ($n^2$ o $n \log n$).
*   **Significancia:** Un valor p (**P>|t|**) de **0.000** nos da una confianza estadística total en los resultados.

## Cómo Reproducir el Análisis

1.  **Instalar Dependencias:**
    ```bash
    pip install pandas statsmodels matplotlib seaborn
    ```
2.  **Ejecutar el Script:**
    Ejecuta `run_analysis.py` para generar los archivos `.png`.
3.  **Explorar el Notebook:**
    Abre `Análisis_de_algoritmos_Revisión_regresión.ipynb` para ver el paso a paso del proceso y la carga de datos.
