# Agente Pacman

Implementación de la clase `Pacman` con dos modos de juego: **manual** (controlado por teclas) y **automático** (controlado por una IA basada en búsqueda en anchura). La IA evalúa el entorno cada turno y decide entre cazar fantasmas, buscar píldoras, comer puntos o escapar.

## Tabla de contenidos

- [Estructura general y modos de juego](#1-estructura-general-y-modos-de-juego)
- [Ciclo de actualización por turno](#2-ciclo-de-actualización-por-turno)
- [Modo manual](#3-modo-manual)
- [Movimiento real y comer](#4-movimiento-real-y-comer)
- [Modo automático: el cerebro de la IA](#5-modo-automático-el-cerebro-de-la-ia)
- [Búsqueda en anchura (BFS)](#6-búsqueda-en-anchura-bfs)
- [Zona de peligro](#7-zona-de-peligro)
- [Escape](#8-escape)
- [Túneles y validación](#9-túneles-y-validación)
- [Resumen del flujo](#resumen-del-flujo)

---

## 1. Estructura general y modos de juego

La clase `Pacman` hereda de `Entidad` y puede operar en dos modos: **manual** (controlado por el usuario con teclas W/A/S/D) o **automático** (la IA decide a dónde ir). Esto se define en el constructor:

```python
def __init__(self, x, y, modo=MODO_MANUAL):
    super().__init__(x, y)
    self.puntos = 0
    self.pildoras = 0
    self.fantasmas_comidos = 0
    self.turnos_poder = 0
    self.direccion = (0, 0)
    self.direccion_deseada = (0, 0)
    self.configurar_modo(modo)
```

Las variables de estado más importantes son:

- `self.puntos`: puntaje acumulado.
- `self.pildoras`: cuántas píldoras de poder ha comido.
- `self.turnos_poder`: turnos restantes en los que Pacman puede comerse a los fantasmas (se inicia en `TURNOS_PODER_PILDORA = 30` al comer una píldora).
- `self.direccion`: dirección actual de movimiento, representada como una tupla `(dx, dy)`.
- `self.direccion_deseada`: dirección que el jugador quiere tomar, aunque no siempre sea posible aún (por ejemplo, si hay una pared).

Las direcciones están definidas como constantes vectoriales:

```python
ARRIBA = (0, -1)
ABAJO = (0, 1)
IZQUIERDA = (-1, 0)
DERECHA = (1, 0)
```

## 2. Ciclo de actualización por turno

En cada turno se llama a `actualizar`, que es el método central. Decide qué dirección tomar según el modo y luego intenta mover a Pacman:

```python
def actualizar(self, mapa, fantasmas=None, bloqueados=None):
    self._reducir_poder()
    self.bloqueados = bloqueados or set()

    if self.es_automatico():
        direccion = self._obtener_movimiento_automatico(mapa, fantasmas)
    else:
        direccion = self._obtener_movimiento_manual(mapa)

    if direccion != (0, 0):
        self.direccion = direccion

    return self._mover_y_comer(direccion, mapa)
```

Aquí ocurren tres cosas clave: se descuenta un turno de poder (`_reducir_poder`), se calcula la dirección según el modo, y se intenta mover y comer (`_mover_y_comer`). El parámetro `bloqueados` representa casillas que Pacman no puede pisar (por ejemplo, fantasmas en su misma celda).

## 3. Modo manual

En modo manual, Pacman intenta seguir la `direccion_deseada` que pidió el jugador. Si esa dirección choca contra una pared, mantiene la `direccion` anterior. Si esa tampoco sirve, se queda quieto:

```python
def _obtener_movimiento_manual(self, mapa):
    if self._direccion_valida(self.direccion_deseada, mapa):
        self.direccion = self.direccion_deseada

    if self._direccion_valida(self.direccion, mapa):
        return self.direccion

    return (0, 0)
```

Este comportamiento es típico de Pacman: aunque pidas girar antes de llegar a la intersección, el giro se aplica solo cuando es válido.

## 4. Movimiento real y comer

Una vez decidida la dirección, `_mover_y_comer` calcula la nueva posición, la normaliza (para soportar túneles que envuelven el mapa) y valida que no sea pared ni casilla bloqueada:

```python
def _mover_y_comer(self, direccion, mapa):
    if direccion == (0, 0):
        self._comer_si_hay_consumible(mapa)
        return False

    dx, dy = direccion
    nuevo_x, nuevo_y = self._normalizar_posicion(self.x + dx, self.y + dy, mapa)

    if not self._posicion_valida(nuevo_x, nuevo_y, mapa):
        return False

    self.x = nuevo_x
    self.y = nuevo_y
    self._comer_si_hay_consumible(mapa)
    return True
```

El consumo se delega a `_comer_si_hay_consumible`, que distingue entre comida normal (`+10` puntos) y píldora (`+50` puntos y activa el poder por 30 turnos):

```python
def _comer_si_hay_consumible(self, mapa):
    consumible = mapa.comer(self.x, self.y)

    if consumible == mapa.COMIDA:
        self.puntos += self.PUNTOS_COMIDA
        return True

    if consumible == mapa.PILDORA:
        self.puntos += self.PUNTOS_PILDORA
        self.pildoras += 1
        self.turnos_poder = self.TURNOS_PODER_PILDORA
        return True

    return False
```

## 5. Modo automático: el cerebro de la IA

Aquí está lo interesante. La IA decide su objetivo siguiendo una **jerarquía de prioridades** en `_resolver_objetivo_automatico`:

```python
def _resolver_objetivo_automatico(self, mapa, fantasmas=None):
    fantasmas = fantasmas or []

    if self.poder_activo() and fantasmas:
        siguiente = self._buscar_objetivo_mas_cercano(
            mapa,
            {(fantasma.x, fantasma.y) for fantasma in fantasmas},
        )
        if siguiente is not None:
            return siguiente

    if self._fantasma_cerca(fantasmas, distancia=5):
        siguiente = self._buscar_pildora_segura(mapa, fantasmas)
        if siguiente is not None:
            return siguiente

    siguiente = self._buscar_comida_mas_cercana(mapa, fantasmas)
    if siguiente is not None:
        return siguiente

    if fantasmas:
        return self._mejor_escape(mapa, fantasmas)

    return None
```

El orden de decisión es:

1. **Si tiene poder activo y hay fantasmas** → los persigue para comérselos.
2. **Si un fantasma está a 5 casillas o menos** → busca una píldora de poder cercana para defenderse.
3. **Si no hay peligro inmediato** → busca la comida más cercana de forma segura.
4. **Si nada de lo anterior es posible** → calcula la mejor ruta de escape.

## 6. Búsqueda en anchura (BFS)

El corazón del modo automático es `_buscar_objetivo_mas_cercano`, que implementa **BFS (Breadth-First Search)** usando una `deque`. Esto garantiza encontrar el camino más corto en pasos hasta el objetivo:

```python
def _buscar_objetivo_mas_cercano(self, mapa, objetivos, fantasmas=None, radio_peligro=None):
    if not objetivos:
        return None

    inicio = (self.x, self.y)
    frontera = deque([(inicio, [])])
    visitados = {inicio}
    peligros = self._posiciones_peligrosas(mapa, fantasmas, radio_peligro)

    while frontera:
        posicion, camino = frontera.popleft()

        if posicion != inicio and posicion in objetivos and posicion not in peligros:
            return camino[0] if camino else posicion

        for direccion in (ARRIBA, ABAJO, IZQUIERDA, DERECHA):
            dx, dy = direccion
            siguiente = self._normalizar_posicion(posicion[0] + dx, posicion[1] + dy, mapa)

            if siguiente in visitados:
                continue
            if not self._posicion_valida(siguiente[0], siguiente[1], mapa):
                continue
            if siguiente in peligros:
                continue

            visitados.add(siguiente)
            frontera.append((siguiente, camino + [siguiente]))

    return None
```

Las estructuras importantes son:

- `frontera`: cola de posiciones por explorar, cada una con su camino acumulado.
- `visitados`: conjunto de posiciones ya analizadas para no repetir.
- `peligros`: conjunto de casillas a evitar porque están cerca de un fantasma.

El método retorna `camino[0]`, es decir, **solo el primer paso** del camino más corto. Así Pacman se mueve una casilla por turno y recalcula en el siguiente.

## 7. Zona de peligro

`_posiciones_peligrosas` define qué casillas están "calientes" alrededor de los fantasmas usando distancia Manhattan:

```python
def _posiciones_peligrosas(self, mapa, fantasmas=None, radio=1):
    if self.poder_activo() or fantasmas is None or radio is None:
        return set()

    peligros = set()
    for fantasma in fantasmas:
        fx, fy = fantasma.x, fantasma.y
        for dy in range(-radio, radio + 1):
            for dx in range(-radio, radio + 1):
                if abs(dx) + abs(dy) > radio:
                    continue
                x = fx + dx
                y = fy + dy
                if self._posicion_valida(x, y, mapa):
                    peligros.add((x, y))
    return peligros
```

Si Pacman tiene poder, no hay zonas peligrosas (los fantasmas son comida). El radio se prueba en varios niveles: `(1, 0, None)`, lo que significa que primero intenta encontrar comida evitando cualquier casilla adyacente a un fantasma, luego solo la casilla del fantasma, y finalmente sin restricciones si no hay otra opción.

## 8. Escape

Cuando no encuentra comida segura, `_mejor_escape` elige la dirección que **maximiza la distancia mínima** al fantasma más cercano:

```python
return max(
    opciones,
    key=lambda posicion: min(
        self._manhattan(posicion, (fantasma.x, fantasma.y)) for fantasma in fantasmas
    ),
)
```

Es decir, evalúa cada movimiento posible y elige el que lo aleje más del fantasma que tendría más cerca.

## 9. Túneles y validación

`_normalizar_posicion` permite los túneles laterales típicos del Pacman clásico: si te sales por la izquierda, apareces por la derecha:

```python
if x < 0:
    x = ancho - 1
elif x >= ancho:
    x = 0
```

Y `_posicion_valida` verifica que la casilla no sea muro, no esté bloqueada y esté dentro del mapa.

---

## Resumen del flujo

En modo manual, Pacman lee la tecla, intenta girar si es válido y avanza. En modo automático, en cada turno evalúa el contexto en este orden: cazar fantasmas si tiene poder, buscar una píldora si hay peligro cercano, comer comida segura, o escapar. Toda la búsqueda se basa en BFS para garantizar caminos óptimos, y la noción de "peligro" se modela como un halo alrededor de cada fantasma que la IA intenta evitar.

## Constantes principales

| Constante | Valor | Descripción |
|-----------|-------|-------------|
| `PUNTOS_COMIDA` | 10 | Puntos al comer comida normal |
| `PUNTOS_PILDORA` | 50 | Puntos al comer una píldora de poder |
| `TURNOS_PODER_PILDORA` | 30 | Turnos que dura el poder tras comer una píldora |
| `MODO_MANUAL` | `"manual"` | Modo controlado por el usuario |
| `MODO_AUTOMATICO` | `"automatico"` | Modo controlado por la IA |

## Controles (modo manual)

| Tecla | Dirección |
|-------|-----------|
| `W` | Arriba |
| `S` | Abajo |
| `A` | Izquierda |
| `D` | Derecha |
