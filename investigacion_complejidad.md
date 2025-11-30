# Investigación: Complejidad Computacional de Problemas de Grafos

## 1. Problema de Coloración de Grafos

### ¿Qué es?
El **problema de coloración de grafos** consiste en asignar colores a los vértices de un grafo de manera que dos vértices adyacentes (conectados por una arista) no tengan el mismo color. El objetivo es usar el **menor número de colores posible**.

El número mínimo de colores necesarios para colorear un grafo se llama **número cromático** (χ).

### Ejemplo Visual
```
    A --- B
    |     |
    C --- D

Coloración válida con 2 colores:
- A: Rojo, B: Azul
- C: Azul, D: Rojo
```

### Complejidad Computacional

| Variante | Complejidad |
|----------|-------------|
| 2-coloración | **P** (Polinomial) - Equivale a verificar si el grafo es bipartito |
| k-coloración (k ≥ 3) | **NP-completo** |
| Encontrar χ (número cromático) | **NP-difícil** |

### ¿Por qué es NP-completo?

1. **Verificación fácil (está en NP)**: Dada una propuesta de coloración, podemos verificar en tiempo O(|E|) si es válida revisando cada arista.

2. **Encontrar solución es difícil**: No existe algoritmo conocido que encuentre una k-coloración (k ≥ 3) en tiempo polinomial.

3. **Demostración histórica**: Richard Karp incluyó este problema en su famosa lista de **21 problemas NP-completos** en 1972, demostrando que se puede reducir desde el problema de satisfacibilidad booleana (3-SAT).

### ¿Qué implica en la práctica?

- **No hay solución eficiente garantizada**: Para grafos grandes, encontrar la coloración óptima puede tomar tiempo exponencial.
- **Fuerza bruta inviable**: Probar todas las combinaciones de k colores para n vértices requiere O(k^n) operaciones.
- **Necesidad de heurísticas**: En aplicaciones reales se usan algoritmos aproximados como:
  - Algoritmo Greedy
  - DSatur (Saturación de Grados)
  - Algoritmos genéticos
  - Recocido simulado

### Aplicaciones
- Asignación de frecuencias en telecomunicaciones
- Programación de horarios (exámenes, clases)
- Asignación de registros en compiladores
- Resolución de Sudoku

---

## 2. Problema de Bisección de Grafos

### ¿Qué es?
El **problema de bisección de grafos** (Graph Bisection o Minimum Bisection) consiste en dividir los vértices de un grafo en **dos conjuntos de igual tamaño** (o lo más balanceados posible) **minimizando el número de aristas que cruzan entre ambos conjuntos**.

### Definición Formal
Dado un grafo G = (V, E), encontrar una partición {V₁, V₂} tal que:
- |V₁| = |V₂| = n/2 (restricción de balance)
- Minimizar |{(u,v) ∈ E : u ∈ V₁, v ∈ V₂}| (minimizar el corte)

### Ejemplo Visual
```
Grafo original:          Bisección óptima:
  1---2---3                 Grupo A: {1, 2}
  |   |   |                 Grupo B: {3, 4}
  4---5---6                 
                            Aristas cortadas: 2-3, 5 conecta ambos
```

### Complejidad Computacional

| Variante | Complejidad |
|----------|-------------|
| Bisección mínima | **NP-completo** |
| Bisección balanceada con pesos | **NP-difícil** |
| k-partición balanceada | **NP-completo** (incluso aproximar) |

### ¿Por qué es NP-completo?

1. **Verificación fácil**: Dada una partición, podemos verificar el balance y contar aristas cortadas en tiempo polinomial O(n + m).

2. **Problema de decisión**: Incluso responder "¿existe una bisección con a lo más k aristas cortadas?" es NP-completo.

3. **Reducción**: Se puede demostrar mediante reducción desde el problema de 3-Partición, que es fuertemente NP-completo.

### ¿Qué implica en la práctica?

- **Problemas de balance de carga**: Distribuir tareas entre procesadores minimizando comunicación es computacionalmente difícil.
- **No hay aproximación eficiente**: No existe algoritmo polinomial que garantice una solución cercana al óptimo (a menos que P = NP).
- **Algoritmos heurísticos necesarios**:
  - Kernighan-Lin
  - Fiduccia-Mattheyses
  - METIS (multinivel)
  - Algoritmos genéticos

### Aplicaciones
- **Balanceo de carga en sistemas distribuidos**
- Diseño de circuitos VLSI
- Particionamiento de mallas en elementos finitos
- División de redes sociales en comunidades

---

## 3. Comparación de Ambos Problemas

| Aspecto | Coloración de Grafos | Bisección de Grafos |
|---------|---------------------|---------------------|
| **Objetivo** | Minimizar colores usados | Minimizar aristas cortadas |
| **Restricción** | Vértices adyacentes ≠ color | Balance entre particiones |
| **Complejidad** | NP-completo (k ≥ 3) | NP-completo |
| **Verificación** | O(\|E\|) | O(\|V\| + \|E\|) |
| **Aproximación** | Muy difícil | Muy difícil |

---

## 4. ¿Por qué usar Algoritmos Genéticos?

Dado que ambos problemas son **NP-completos**, no existe (hasta donde sabemos) un algoritmo que los resuelva de manera óptima en tiempo razonable para instancias grandes.

Los **algoritmos genéticos** son una excelente alternativa porque:

1. **Exploración global**: Mantienen una población diversa de soluciones, evitando quedar atrapados en óptimos locales.

2. **Flexibilidad**: Se adaptan fácilmente a restricciones adicionales (como balance de carga ≤ 10%).

3. **Calidad vs Tiempo**: Permiten encontrar soluciones "suficientemente buenas" en tiempo razonable.

4. **Paralelización**: La evaluación de individuos puede hacerse en paralelo.

5. **Sin derivadas**: No requieren información del gradiente, útil para problemas combinatorios.

---

## 5. Referencias

1. Garey, M. R., & Johnson, D. S. (1979). *Computers and Intractability: A Guide to the Theory of NP-Completeness*. W. H. Freeman.

2. Karp, R. M. (1972). Reducibility among combinatorial problems. *Complexity of Computer Computations*, 85-103.

3. Kernighan, B. W., & Lin, S. (1970). An efficient heuristic procedure for partitioning graphs. *Bell System Technical Journal*, 49(2), 291-307.

4. Karypis, G., & Kumar, V. (1998). A fast and high quality multilevel scheme for partitioning irregular graphs. *SIAM Journal on Scientific Computing*, 20(1), 359-392.
