# Informe del proyecto: Motor de Misiones de un Videojuego

**Curso:** CMP3002 Estructuras de Datos, sección 1640 — Proyecto 1
**Autoras:** Laura Reyes, Amelie Robalino y Andreina Rosales
**Fecha de entrega:** 29 de noviembre de 2026

**Resumen.** Diseñamos e implementamos en Python 3 el motor interno de gestión de misiones para un videojuego de mundo abierto: registra misiones, las busca por identificador, actualiza urgencias, gestiona cancelaciones, elige qué misión atender a continuación según una regla de prioridad en cascada, consulta las primeras $k$ misiones pendientes y calcula la ruta de menor costo dentro del mapa de la ciudad. El motor integra tres estructuras propias de tres familias distintas: `TablaHash` (Hashing), `HeapMisiones` (Árboles) y `GrafoCiudad` con Dijkstra y Min-Heap binario propio (Grafos). Comparamos cada una de las 7 operaciones frente a al menos dos candidatos razonables, medimos empíricamente dos operaciones (Operación 6: Heap vs. AVL, y Operación 7: Dijkstra con listas+heap vs. matriz+selección lineal) y validamos el motor completo frente a una implementación lineal de referencia (`MotorMisionesLento`) con 12 000 operaciones aleatorias sin discrepancias.

---

## 1. La app y sus operaciones

**La app.** Es el motor interno de gestión de misiones para un videojuego de mundo abierto. Administra todas las misiones activas e históricas del jugador, decide de forma eficiente cuál debe atenderse primero y calcula la ruta de menor costo para llegar hasta ella dentro del mapa de la ciudad. El motor lo consume directamente la lógica del juego (por ejemplo, el diario de misiones, el sistema de eventos dinámicos que eleva o reduce la urgencia de un encargo y el navegador de rutas del mapa), sin pantallas ni usuarios reales y sin usar datos personales reales (los identificadores, misiones y ubicaciones son ficticios).

**Estados de una misión:** `PENDIENTE` (en espera dentro del heap y registrada en la tabla hash), `EN_CURSO` (extraída del heap al asignarse al jugador; permanece consultable en la tabla hash) y `CANCELADA` (retirada del heap por cancelación; conserva sus datos históricos en la tabla hash).

**Regla de prioridad en cascada.** Entre misiones `PENDIENTE`:
1. Se atiende primero la misión con mayor **urgencia** (entero en `[1, 10]`).
2. Si hay empate en urgencia, tiene preferencia la misión `PRINCIPAL` sobre la `SECUNDARIA`.
3. Si el empate continúa, se elige la misión que **llegó antes** (menor `orden_llegada` secuencial).

**Operaciones auxiliares de configuración y conteo (se implementan y prueban, no se analizan):** `agregar_ubicacion(nombre)`, `agregar_camino(origen, destino, peso, bidireccional=True)` (rechazan nombres vacíos, ubicaciones duplicadas o inexistentes y pesos negativos o `bool`), `total_misiones()`, `total_pendientes()` y `obtener_mapa()`.

| # | Operación y entradas | Qué devuelve | Qué cambia en los datos | Casos borde manejados |
| --- | --- | --- | --- | --- |
| 1 | **Registrar misión** (`id_mision, nombre, tipo, urgencia, ubicacion`) | Confirmación (`exito`, `mensaje`) | Guarda la misión como `PENDIENTE` con nuevo `orden_llegada` en `TablaHash` y `HeapMisiones` | Rechaza campos vacíos, urgencia fuera de `[1, 10]` o `bool`, `tipo` inválido, ubicación inexistente en el mapa o ID repetido |
| 2 | **Buscar misión** (`id_mision`) | `encontrada`, copia de la `Mision` (con su estado) y `mensaje` | Nada (solo lectura) | Si el motor está vacío, el ID está vacío o no existe, devuelve `encontrada = False`. Consulta misiones pendientes, en curso y canceladas |
| 3 | **Cambiar urgencia** (`id_mision, nueva_urgencia`) | Confirmación (`exito`, `mensaje`) | Actualiza la urgencia en `TablaHash` y reubica la misión dentro de `HeapMisiones` | Rechaza urgencia fuera de `[1, 10]` o `bool`, ID inexistente o misión que no esté `PENDIENTE` (`EN_CURSO` o `CANCELADA`) |
| 4 | **Cancelar misión** (`id_mision`) | Confirmación (`exito`, `mensaje`) | Cambia su estado a `CANCELADA` en `TablaHash` (conserva sus datos) y la retira de `HeapMisiones` | Rechaza ID inexistente o misión que no esté `PENDIENTE` (`EN_CURSO` o ya `CANCELADA`) |
| 5 | **Obtener siguiente misión** () | `disponible`, copia de la misión elegida y `mensaje` | Extrae la misión de mayor prioridad de `HeapMisiones` y cambia su estado a `EN_CURSO` en `TablaHash` | Si el heap está vacío (motor vacío o sin pendientes), devuelve `disponible = False` sin alterar los datos |
| 6 | **Consultar primeras `k`** (`k`) | `exito`, lista ordenada de hasta `k` misiones pendientes y `mensaje` | Nada (consulta no destructiva mediante `_HeapAuxiliarIndices`) | Rechaza `k < 0`, no entero o `bool`; si `k == 0` o no hay pendientes devuelve lista vacía; si `k > total_pendientes()`, devuelve solo las existentes |
| 7 | **Calcular ruta a misión** (`ubicacion_jugador, id_mision`) | `existe`, secuencia de lugares (`camino`), `costo_total` y `mensaje` | Nada (solo lectura sobre `TablaHash` y `GrafoCiudad` con Dijkstra) | Rechaza ID inexistente, misión `CANCELADA`, origen inexistente en el mapa o ausencia de camino (isla desconectada); si `origen == destino`, retorna costo `0` y `[origen]` |

---

## 2. Las operaciones que cuentan

Las 7 operaciones principales del motor admiten al menos dos candidatos razonables, y en cada operación cada candidato gana en algún escenario realista:

| Operación | Candidato 1 (elegido en el motor) | Candidato 2 | Cuándo gana cada uno |
| --- | --- | --- | --- |
| 1. Registrar misión | `TablaHash` + Heap binario indexado (`HeapMisiones`) | `TablaHash` + Árbol AVL ordenado por prioridad | El Heap gana cuando predominan altas y cambios de urgencia con `k` pequeño (constantes menores sobre un arreglo contiguo sin rotaciones). El AVL gana si luego habrá consultas frecuentes por rango o `top-k` grande. |
| 2. Buscar misión por ID | `TablaHash` con encadenamiento separado | Árbol AVL ordenado por ID | La `TablaHash` gana cuando solo hay búsquedas exactas por ID (`O(1)` esperado). El AVL gana si también se piden búsquedas por rango de IDs o listados en orden alfabético (`O(log n + r)`). |
| 3. Cambiar urgencia | Heap binario indexado (`id -> índice` en `O(1)` + flotar/hundir en `O(log n)`) | `TablaHash` sin orden + reconstrucción perezosa (`heapify` `O(n)`) al consultar | El Heap indexado gana cuando los cambios de urgencia se intercalan con consultas de prioridad o `top-k`. La reconstrucción perezosa gana si ocurren ráfagas masivas de cambios (`O(1)` por cambio) casi sin consultar el máximo. |
| 4. Cancelar misión | Retiro inmediato del heap indexado (`O(log n)`) | Borrado perezoso (marcar `CANCELADA` y omitir al extraer) | El retiro inmediato gana cuando hay consultas `top-k` frecuentes o se exige tamaño real del heap sin elementos muertos. El borrado perezoso gana en ráfagas muy altas de cancelación (`O(1)`) con pocas consultas. |
| 5. Obtener siguiente misión | Extracción de raíz en Heap binario (`O(log n)`) | Arreglo mantenido ordenado descendente (`O(1)` extraer del final, `O(n)` insertar/reubicar) | El Heap gana con flujo mixto de inserciones, cambios y extracciones. El arreglo ordenado gana si se carga un lote estático una vez (o ya ordenado) y casi todas las operaciones son extracciones. |
| 6. Consultar primeras `k` | Heap indexado + heap auxiliar (`O(k log k)`) | Árbol AVL ordenado por prioridad (`O(log n + k)`) | El Heap gana cuando `k` es pequeño y dominan las actualizaciones de urgencia. El AVL gana cuando el `top-k` se pide de forma intensiva con `k` grande y pocos cambios. |
| 7. Calcular ruta a misión | Dijkstra con listas de adyacencia + Min-Heap (`O((V + E) log V)`) | Dijkstra con matriz de adyacencia + selección lineal (`O(V^2)`) | Listas + heap gana en mapas dispersos de ciudad (`E << V^2`). Matriz + selección lineal gana en grafos muy densos (`E = Theta(V^2)`) al evitar operaciones repetidas sobre el heap. |

---

## 3. Los escenarios

Definimos tres escenarios principales derivados de la vida del videojuego, más un escenario corto de frontera:

1. **Escenario 1 — Partida estándar en mundo abierto (día normal):** El motor mantiene `n = 20 000` misiones sobre un mapa disperso de `V = 500` ubicaciones y `E ≈ 1 500` caminos bidireccionales con pesos distintos en `[1, 100]`. Mezcla: **30 %** registros, **25 %** cambios de urgencia, **15 %** búsquedas por ID, **10 %** cancelaciones, **10 %** obtener siguiente misión, **5 %** consultas `top-10` y **5 %** cálculo de rutas. Las urgencias se distribuyen al azar en `[1, 10]`.
2. **Escenario 2 — Evento de asedio masivo (actualizaciones intensivas):** Durante una invasión hay `n = 50 000` misiones activas sobre un mapa disperso de `V = 250` lugares (`E ≈ 750`). Mezcla: **80 %** cambios de urgencia al azar, **10 %** registros/cancelaciones y **10 %** consultas `top-10` para el radar rápido del jugador.
3. **Escenario 3 — Tablero táctico y red densa de teletransporte:** El jugador planifica sobre `n = 50 000` misiones estáticas (sin modificaciones) en un mapa de `V = 1 000` portales con densidad `≈ 85 %` (`E ≈ 424 500` aristas no dirigidas). Mezcla: **80 %** consultas `top-500` y **20 %** cálculo de rutas entre portales. (En las mediciones empíricas de la sección 4, ambas cargas —consultas `top-500` y rutas en grafo denso— se miden por separado para aislar el comportamiento de cada estructura.)
4. **Escenario corto de frontera:** Evalúa situaciones límite: motor vacío, ráfagas de cancelación masiva, solicitudes `top-k` con `k > n` y `k = 0`, rutas hacia islas desconectadas del grafo y búsquedas de IDs inexistentes.

---

## 4. La comparación

### 4.1 Análisis teórico de los candidatos

`n` = misiones totales, `m` = misiones pendientes, `k` = cantidad solicitada, `V` = ubicaciones, `E` = aristas, `r` = resultados en rango. "Esp." = esperado.

| Operación | Candidato | Tiempo (caso) | Espacio extra | Mejor en escenario |
| --- | --- | --- | --- | --- |
| 1. Registrar misión | `TablaHash` + Heap indexado (elegido) | `O(log m)` esp. / `O(n)` peor (rehash) | `O(1)` amortizado por misión | Esc. 1 y 2 (altas y cambios frecuentes, `k` pequeño) |
| 1. Registrar misión | `TablaHash` + Árbol AVL por prioridad | `O(log m)` esp. / `O(n)` peor (rehash) | `O(1)` amortizado (nodos AVL) | Esc. 3 (si se consultará `top-k` grande de seguido) |
| 2. Buscar por ID | `TablaHash` (elegida) | `O(1)` esp. / `O(n)` peor | `O(n)` cubetas | Esc. 1, 2 y 3 (solo búsquedas exactas) |
| 2. Buscar por ID | Árbol AVL por ID | `O(log n)` peor (`O(log n + r)` rango) | `O(n)` punteros | Consultas por rango o prefijo de ID |
| 3. Cambiar urgencia | Heap indexado (elegido) | `O(log m)` esp. / `O(n)` peor | `O(m)` tabla de posiciones | Esc. 1 y 2 (cambios intercalados con consultas) |
| 3. Cambiar urgencia | Reconstrucción perezosa | `O(1)` esp. al cambiar + `O(m)` al consultar | `O(1)` adicional | Ráfagas puras de cambios sin consultas |
| 4. Cancelar misión | Retiro directo del heap (elegido) | `O(log m)` esp. / `O(n)` peor | `O(m)` tabla de posiciones | Esc. 1 y 2 (heap limpio para `top-k`) |
| 4. Cancelar misión | Borrado perezoso | `O(1)` esp. al cancelar / `O(m log m)` acumulado | `O(m)` entradas muertas | Ráfaga aislada de cancelaciones masivas |
| 5. Siguiente misión | Heap indexado (elegido) | `O(log m)` esp. / `O(n)` peor | `O(m)` arreglo del heap | Esc. 1 y 2 (flujo dinámico mixto) |
| 5. Siguiente misión | Arreglo ordenado | `O(1)` extraer / `O(m)` insertar o reubicar | `O(m)` arreglo | Lote estático donde casi todo son extracciones |
| 6. Primeras `k` | Heap + heap auxiliar (elegido) | `O(k log k)` peor | `O(k)` heap auxiliar | Esc. 1 y 2 (`k = 10` con muchas actualizaciones) |
| 6. Primeras `k` | Árbol AVL por prioridad | `O(log m + k)` peor | `O(m)` nodos + `O(log m)` pila | Esc. 3 (`k = 500` frecuente sin cambios) |
| 7. Ruta (Dijkstra) | Listas + Min-Heap (elegido) | `O((V + E) log V)` peor | `O(V + E)` grafo + `O(V)` aux. | Esc. 1 y 2 (mapa disperso `E << V^2`) |
| 7. Ruta (Dijkstra) | Matriz + selección lineal | `O(V^2)` peor | `O(V^2)` matriz | Esc. 3 (grafo denso `E ≈ 85 %`) |

### 4.2 Costo total por escenario (análisis según la mezcla)

| Escenario | Búsqueda por ID (2) | Cola de prioridades (1, 3, 4, 5, 6) | Cálculo de rutas (7) |
| --- | --- | --- | --- |
| **Esc. 1** (`n = 20 000`, `V = 500`, `E ≈ 1 500`) | `TablaHash` (`O(1)` esp., 15 % búsquedas exactas) | Heap indexado: 30 % altas + 25 % cambios + 10 % cancelar + 10 % siguiente en `O(log m)` y solo 5 % `top-10` | Listas + Min-Heap: grafo disperso (`E ≈ 3V`), `O((V + E) log V)` |
| **Esc. 2** (`n = 50 000`, `V = 250`, `E ≈ 750`) | `TablaHash` | Heap indexado: 80 % cambios de urgencia + 10 % `top-10` favorecen sus constantes frente a rotaciones AVL o `O(m)` en arreglo | Listas + Min-Heap: mapa disperso |
| **Esc. 3** (`n = 50 000`, `V = 1 000`, densidad `≈ 85 %`) | `TablaHash` | AVL por prioridad: 80 % consultas `top-500` sobre misiones estáticas cuestan `O(log m + k)` vs. `O(k log k)` del heap | Matriz + selección lineal: con `E ≈ 424 500`, `O(V^2)` vence a `O(V^2 log V)` |

### 4.3 Mediciones empíricas de dos operaciones

Se implementaron y midieron los dos candidatos de la **Operación 6** (*Consultar primeras `k` y actualizaciones*) y de la **Operación 7** (*Calcular ruta a una misión*) en Python 3 sobre la misma computadora (`benchmarks/mediciones.py`), repitiendo **5 veces** cada configuración y registrando promedio y mediana en **milisegundos (ms)** sin contar el tiempo de precarga inicial. Los CSV están en `benchmarks/resultados/medicion_top_k.csv` y `benchmarks/resultados/medicion_rutas.csv`.

#### Medición 1: Heap binario indexado vs. Árbol AVL (Operación 6)

Tamaños: `n ∈ {1 000, 5 000, 20 000, 50 000}`. Escenario A: `2 000` operaciones mixtas (`80 %` cambios de urgencia, `10 %` altas/bajas, `10 %` `top-10`). Escenario B: `80` consultas seguidas `top-500` sin modificaciones.

| Escenario | Tamaño `n` | Heap prom. (ms) | Heap med. (ms) | AVL prom. (ms) | AVL med. (ms) |
| --- | --- | --- | --- | --- | --- |
| Esc. A (Actualizaciones + `top-10`) | 1 000 | 16.443 | 16.366 | 33.191 | 26.625 |
| Esc. A (Actualizaciones + `top-10`) | 5 000 | 14.541 | 14.399 | 25.400 | 24.828 |
| Esc. A (Actualizaciones + `top-10`) | 20 000 | 28.509 | 28.847 | 61.502 | 61.453 |
| Esc. A (Actualizaciones + `top-10`) | 50 000 | 34.535 | 31.236 | 88.665 | 71.470 |
| Esc. B (80 consultas `top-500`) | 1 000 | 246.654 | 244.511 | 5.378 | 3.336 |
| Esc. B (80 consultas `top-500`) | 5 000 | 291.567 | 307.273 | 6.322 | 5.996 |
| Esc. B (80 consultas `top-500`) | 20 000 | 400.396 | 380.754 | 7.084 | 6.686 |
| Esc. B (80 consultas `top-500`) | 50 000 | 300.184 | 299.630 | 5.034 | 5.181 |

![Operación 6: Heap binario indexado vs Árbol AVL](benchmarks/resultados/grafico_top_k.png)

**¿Confirma o contradice el análisis?** **Confirma** el análisis teórico en ambos escenarios:
- En el **Escenario A**, el Heap es aproximadamente el doble de rápido en todos los tamaños (`31.236 ms` frente a `71.470 ms` en `n = 50 000`), porque reubicar en un arreglo contiguo evita rotaciones y reserva/eliminación de nodos en el AVL.
- En el **Escenario B**, el AVL domina por amplio margen (`5.181 ms` frente a `299.630 ms` en `n = 50 000`), porque el recorrido in-order hasta `k = 500` cuesta `O(log n + k)` sin construir un heap auxiliar `O(k log k)`.
- Se observan variaciones menores entre `n = 1 000` y `n = 5 000` en el Escenario A (`16.366 ms` a `14.399 ms`) y entre `n = 20 000` y `n = 50 000` en el Escenario B (`380.754 ms` a `299.630 ms`) atribuibles al recolector de basura de Python, la profundidad efectiva de empates y efectos de caché, sin alterar qué estructura gana.

#### Medición 2: Dijkstra listas+heap vs. matriz+selección lineal (Operación 7)

Tamaños: `V ∈ {100, 250, 500, 1 000}`. Escenario A: grafo disperso (`E ≈ 3V`, `10` consultas). Escenario B: grafo denso (`≈ 85 %` de aristas, `5` consultas).

| Escenario | Vértices `V` | Listas+Heap prom. (ms) | Listas+Heap med. (ms) | Matriz+Lineal prom. (ms) | Matriz+Lineal med. (ms) |
| --- | --- | --- | --- | --- | --- |
| Esc. A (Disperso, `E ≈ 3V`) | 100 | 2.221 | 2.179 | 4.786 | 4.702 |
| Esc. A (Disperso, `E ≈ 3V`) | 250 | 6.454 | 6.801 | 30.068 | 30.864 |
| Esc. A (Disperso, `E ≈ 3V`) | 500 | 13.600 | 13.451 | 101.795 | 102.170 |
| Esc. A (Disperso, `E ≈ 3V`) | 1 000 | 28.963 | 28.949 | 387.553 | 392.071 |
| Esc. B (Denso, `85 %` aristas) | 100 | 2.653 | 2.510 | 2.400 | 2.386 |
| Esc. B (Denso, `85 %` aristas) | 250 | 14.449 | 14.669 | 15.690 | 15.474 |
| Esc. B (Denso, `85 %` aristas) | 500 | 47.223 | 46.204 | 38.170 | 37.615 |
| Esc. B (Denso, `85 %` aristas) | 1 000 | 160.347 | 163.160 | 102.018 | 99.185 |

![Operación 7: Dijkstra Listas + Heap vs Matriz + Selección lineal](benchmarks/resultados/grafico_rutas.png)

**¿Confirma o contradice el análisis?** **Confirma** el modelo asintótico:
- En el **grafo disperso**, listas+heap escala casi linealmente con `V log V` (`2.179 ms → 28.949 ms`), mientras que la matriz crece cuadráticamente (`4.702 ms → 392.071 ms`, más de `13×` más lenta en `V = 1 000`).
- En el **grafo denso**, alrededor de `V = 250` ambos enfoques casi empatan (`14.669 ms` vs. `15.474 ms`), y desde `V = 500` y `V = 1 000` la matriz+selección lineal supera con claridad a listas+heap (`99.185 ms` frente a `163.160 ms` en `V = 1 000`), reflejando `O(V^2)` frente a `O(V^2 log V)`.

---

## 5. El motor completo

### 5.1 Estructuras del motor y qué guarda cada una

El motor final integra tres estructuras propias de **tres familias distintas**:

| Estructura | Familia | Qué guarda |
| --- | --- | --- |
| `TablaHash` propia (`id -> Mision`) | Hashing | Registro maestro de todas las misiones (`PENDIENTE`, `EN_CURSO` y `CANCELADA`). También se instancia internamente en `HeapMisiones._posiciones` (`id -> índice`) y en `GrafoCiudad._nombre_a_indice` (`nombre -> índice`). |
| `HeapMisiones` propio (Max-Heap binario indexado) | Árboles | Copias sincronizadas únicamente de las misiones en estado `PENDIENTE`, junto con `_posiciones` (`TablaHash`) para localizarlas en `O(1)` esperado. |
| `GrafoCiudad` propio (listas de adyacencia + `_MinHeapDijkstra`) | Grafos | Ubicaciones y caminos ponderados no negativos de la ciudad, más Dijkstra con Min-Heap binario propio. |

### 5.2 Costo integrado y tiempo/espacio de cada operación

Como las operaciones comparten datos entre estructuras, cada cambio de estado actualiza más de una estructura y ese costo cuenta (`n` = misiones totales, `m` = misiones pendientes, `V` = ubicaciones, `E` = aristas):

| Operación | Estructuras que toca | Tiempo (esperado / peor) | Espacio extra |
| --- | --- | --- | --- |
| 1. Registrar misión | `GrafoCiudad`, `TablaHash`, `HeapMisiones` | `O(log m)` esp. / `O(n)` peor (rehash) | `O(1)` amortizado |
| 2. Buscar misión | `TablaHash` | `O(1)` esp. / `O(n)` peor | `O(1)` |
| 3. Cambiar urgencia | `TablaHash`, `HeapMisiones` | `O(log m)` esp. / `O(n)` peor | `O(1)` |
| 4. Cancelar misión | `TablaHash`, `HeapMisiones` | `O(log m)` esp. / `O(n)` peor | `O(1)` |
| 5. Obtener siguiente misión | `HeapMisiones`, `TablaHash` | `O(log m)` esp. / `O(n)` peor | `O(1)` |
| 6. Consultar primeras `k` | `HeapMisiones` + `_HeapAuxiliarIndices` | `O(k log k)` peor | `O(k)` |
| 7. Calcular ruta a misión | `TablaHash`, `GrafoCiudad` (Dijkstra) | `O((V + E) log V)` peor (`O(1)`/`O(V)` hash) | `O(V)` |

El espacio total almacenado por el motor es `O(n + V + E)`.

### 5.3 Qué decisión cambiaría en otro escenario, y por qué

Si la aplicación operara principalmente bajo el **Escenario 3** (consultas `top-500` frecuentes sobre misiones casi estáticas y un mapa denso de teletransporte con ~85 % de conexiones):
- Sustituiríamos `HeapMisiones` por un **Árbol AVL ordenado por prioridad**, reduciendo `consultar_primeras_k` de `O(k log k)` a `O(log m + k)` (de `299.6 ms` a `5.2 ms` medidos para 80 consultas en `n = 50 000`).
- Cambiaríamos las listas de adyacencia de `GrafoCiudad` por una **matriz de adyacencia con Dijkstra lineal `O(V^2)`**, reduciendo el costo de rutas en grafos densos (de `163.2 ms` a `99.2 ms` medidos en `V = 1 000`).

---

## 6. La implementación y las pruebas

### 6.1 Propiedades que siempre cumplen las estructuras propias

- **`TablaHash` (`src/tabla_hash.py`):** (1) la cantidad de cubetas coincide con `_capacidad > 0`; (2) el factor de carga no excede `0.75` (duplica capacidad mediante `_rehash`); (3) la suma de longitudes de las cubetas equivale a `_cantidad`; (4) cada clave reside en la cubeta dictada por `_calcular_indice()` usando FNV-1a de 64 bits (o SplitMix64 para enteros); (5) no existen claves repetidas dentro de una cubeta. Comprobado en `verificar_invariante()`.
- **`HeapMisiones` (`src/heap_misiones.py`):** (1) la tabla `_posiciones` cumple su propio invariante; (2) `len(_datos) == _posiciones.tamano()`; (3) para todo índice `i`, `_posiciones.obtener(_datos[i].id) == i`; (4) ningún nodo `i > 0` tiene mayor prioridad que su padre `(i - 1) // 2` según `tiene_mayor_prioridad()`. Comprobado en `verificar_invariante()`.
- **`GrafoCiudad` (`src/grafo_ciudad.py`):** (1) `_nombre_a_indice` cumple su invariante de `TablaHash`; (2) existe biyección exacta 1 a 1 entre `_nombre_a_indice` e `_indice_a_nombre` en `[0, V - 1]`; (3) toda arista apunta a un índice válido en `[0, V - 1]` con `peso >= 0`. Comprobado en `verificar_invariante()`.
- **Invariante global (`MotorMisiones.verificar_invariantes()`):** toda misión con estado `PENDIENTE` en `TablaHash` existe idéntica en `HeapMisiones`, ninguna misión `EN_CURSO` o `CANCELADA` permanece en el heap, y el conteo de pendientes coincide con `HeapMisiones.tamano()`.

### 6.2 Fragmentos clave de la lógica implementada

```python
def tiene_mayor_prioridad(a: Mision, b: Mision) -> bool:
    if a.urgencia != b.urgencia:
        return a.urgencia > b.urgencia
    if a.tipo != b.tipo:
        return a.tipo.value > b.tipo.value
    return a.orden_llegada < b.orden_llegada

def actualizar_urgencia(self, id_mision: str, nueva_urgencia: int) -> bool:
    idx = self._posiciones.obtener(id_mision)
    if idx is None:
        return False
    urgencia_anterior = self._datos[idx].urgencia
    self._datos[idx].urgencia = nueva_urgencia
    if nueva_urgencia > urgencia_anterior:
        self._subir(idx)
    elif nueva_urgencia < urgencia_anterior:
        self._bajar(idx)
    return True
```

```python
while not cola.vacio():
    dist_actual, u = cola.extraer_minimo()
    if dist_actual > dist[u]:
        continue
    if u == idx_destino:
        break
    for v, peso in self._adyacencia[u]:
        nueva_dist = dist_actual + peso
        if nueva_dist < dist[v]:
            dist[v] = nueva_dist
            padre[v] = u
            cola.insertar(nueva_dist, v)
```

### 6.3 Pruebas realizadas (`tests/pruebas.py`)

1. **Unitarias de `TablaHash`:** inserciones, múltiples *rehash* (200 claves), sobrescritura sin duplicados, eliminaciones de la mitad de las claves y verificación de invariantes tras cada operación.
2. **Casos borde de las 7 operaciones:** motor vacío, IDs vacíos o repetidos, urgencias `0` y `11`, ubicación inexistente, regla de desempate en cascada, subida y bajada de urgencia, cancelación conservando datos en `TablaHash`, misiones `EN_CURSO` que rechazan cambios/cancelación, `k < 0`, `k = 0`, `k > total_pendientes()`, rutas con atajo, `origen == destino`, islas desconectadas y origen inexistente.
3. **Comparación diferencial contra `MotorMisionesLento`:** `12 000` operaciones aleatorias con semilla fija `20261126` (incluyendo IDs inexistentes, entradas inválidas, rutas en un grafo con componente desconectado y validación de caminos alternativos óptimos con `validar_camino()`), verificando coincidencia estricta en cada respuesta e invariantes globales cada 250 pasos (`0` discrepancias).

Para correrlas: `python tests/pruebas.py`.

---

## 7. Qué no demuestran nuestras pruebas y mediciones

**Pruebas**
- Las 12 000 operaciones diferenciales comprueban consistencia funcional frente a `MotorMisionesLento` para la semilla y distribución probadas, pero no constituyen una demostración formal para todo grafo o secuencia posible.
- El motor lento y el rápido comparten los tipos de datos (`src/mision.py`) y fueron escritos por el mismo equipo; si hubiera un malentendido en una regla del dominio, afectaría a ambos por igual.
- `tests/pruebas.py` tiene pruebas unitarias aisladas para `TablaHash`, mientras que `HeapMisiones` y `GrafoCiudad` se ejercitan a través de los casos borde, invariantes y pruebas diferenciales de `MotorMisiones`.
- No se probaron concurrencia multihilo, persistencia en disco ni fallos por agotamiento de memoria.

**Mediciones**
- Se ejecutaron en un único computador e intérprete Python 3; las constantes de tiempo y el efecto del recolector de basura son propios de ese entorno.
- En la medición de la Operación 7 (`benchmarks/mediciones.py`), `_GrafoMatrizLineal.dijkstra_costo(u, v)` recibe índices enteros y calcula únicamente la distancia mínima, mientras que `GrafoCiudad.calcular_ruta_minima(origen, destino)` además traduce nombres con `TablaHash` y reconstruye el camino en lista (esto añade un ligero costo constante a `GrafoCiudad`; aun así domina con claridad en grafos dispersos y el cruce asintótico en grafos densos sigue siendo visible).
- `benchmarks/mediciones.py` no ejecuta una aserción previa de equivalencia de salidas entre los dos candidatos medidos antes de cronometrar.
- Solo se midieron empíricamente las operaciones 6 y 7; el resto de comparaciones (operaciones 1 a 5) son de análisis teórico y no medimos consumo de memoria en bytes.

---

## 8. Bibliotecas, herramientas y apoyos utilizados

- **Biblioteca estándar de Python:** `dataclasses`, `enum`, `typing`, `random`, `time`, `csv`, `statistics`, `os` y `sys`.
- **matplotlib:** únicamente para generar los gráficos comparativos en `benchmarks/graficar.py`.
- **Apuntes y lineamientos de la asignatura CMP3002 Estructuras de Datos** (instrucciones del Proyecto 1 y de la Defensa).
- **Antigravity Gemini Neon** (Usado para generar el código bajo nuestra revisión y supervisión).

---

## Anexo: cómo reproducir

```bash
python tests/pruebas.py              # corre todas las pruebas (unitarias, casos borde y 12 000 ops diferenciales)
python benchmarks/mediciones.py      # repite las mediciones empíricas (regenera los 2 CSV)
python benchmarks/graficar.py        # regenera las gráficas PNG a partir de los CSV
```
