# Balance de Carga con Algoritmo Genético 🧬

Implementación de un **Algoritmo Genético** para resolver el problema de distribución de microservicios entre clusters, optimizando el balance de carga y minimizando la comunicación entre clusters.

## 📋 Descripción del Problema

Se tienen **30 microservicios** que deben distribuirse entre **2 clusters** en la nube. Cada servicio tiene:
- Un consumo de CPU (carga computacional)
- Comunicación con otros servicios (volumen en MB/s)

### Objetivos de Optimización
1. **Balance de carga**: Diferencia ≤ 10% entre clusters
2. **Minimización de comunicación**: Reducir el tráfico entre clusters

### Tipo de Problema
Este problema corresponde a un **Problema de Bisección de Grafos Ponderada** (Weighted Graph Bisection Problem), el cual es **NP-difícil**.

## 🗂️ Estructura del Proyecto

```
├── balance_carga_ga.ipynb      # Notebook principal con la implementación
├── investigacion_complejidad.md # Investigación teórica sobre complejidad
├── cargas.csv                   # Datos de carga computacional por tarea
├── conexiones.csv               # Datos de comunicación entre tareas
├── requirements.txt             # Dependencias del proyecto
└── README.md                    # Este archivo
```

## 🚀 Instalación

1. Clonar el repositorio:
```bash
git clone <url-del-repositorio>
cd problema-balance-carga
```

2. Crear un entorno virtual (opcional pero recomendado):
```bash
python -m venv venv
source venv/bin/activate  # En macOS/Linux
# o
venv\Scripts\activate     # En Windows
```

3. Instalar dependencias:
```bash
pip install -r requirements.txt
```

## 💻 Uso

Abrir el notebook `balance_carga_ga.ipynb` en Jupyter Notebook o VS Code y ejecutar las celdas en orden.

```bash
jupyter notebook balance_carga_ga.ipynb
```

## 📊 Metodología

### 1. Modelo Matemático

**Variables de decisión:**
$$x_i = \begin{cases} 0 & \text{si tarea } i \text{ va al Cluster 1} \\ 1 & \text{si tarea } i \text{ va al Cluster 2} \end{cases}$$

**Función objetivo:**
$$\min Z = \sum_{i,j} c_{ij} \cdot |x_i - x_j|$$

**Restricción de balance:**
$$\frac{|L_1 - L_2|}{L_{total}} \leq 0.10$$

### 2. Solución Exacta (PuLP)

Se utiliza **Programación Lineal Entera Mixta (MILP)** con PuLP para obtener la solución óptima y comparar con el algoritmo genético.

### 3. Algoritmo Genético

| Componente | Implementación |
|------------|----------------|
| **Codificación** | Binaria (30 bits) |
| **Fitness** | Comunicación cruzada + penalización por desbalance |
| **Selección** | Torneo (tamaño 4) |
| **Crossover** | Uniforme (prob. 0.85) |
| **Mutación** | Intercambio + Flip (prob. 0.08) |
| **Elitismo** | 10 mejores individuos |

## 📈 Resultados

| Método | Comunicación Cruzada | Balance | Tiempo |
|--------|---------------------|---------|--------|
| **PuLP (Óptimo)** | 5,235 MB/s | 9.17% | ~60 seg |
| **Algoritmo Genético** | 5,235 MB/s | 9.17% | ~3 seg |

**Gap de optimalidad: 0.00%** ✅

El algoritmo genético encontró la solución óptima, demostrando su efectividad para este tipo de problemas.

## 📚 Contenido Teórico

El archivo `investigacion_complejidad.md` contiene información sobre:
- Complejidad del problema de **Coloración de Grafos** (NP-completo)
- Complejidad del problema de **Bisección de Grafos** (NP-completo)
- Justificación del uso de algoritmos genéticos

## 🛠️ Tecnologías Utilizadas

- **Python 3.9+**
- **PuLP** - Optimización lineal entera
- **Matplotlib** - Visualización de resultados
- **Jupyter Notebook** - Entorno de desarrollo interactivo

## 📝 Autor

Ricardo B. - Algoritmos Matemáticos Bioinspirados

## 📄 Licencia

Este proyecto es de uso académico para el curso de Algoritmos Matemáticos Bioinspirados del Tecnológico de Monterrey.
