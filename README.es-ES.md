

# Bastion

[En vivo](https://albertngo1.github.io/bastion/)

Destacado [Aquí](http://www.microsiervos.com/archivo/ordenadores/algoritmos-resolucion-laberintos-accion.html)

## Antecedentes
`Bastion` es un proyecto de visualización en JavaScript que utiliza varios algoritmos de grafos populares para generar y resolver laberintos.

Todas las diferentes opciones generan y resuelven aleatoriamente.

Los algoritmos de generación de laberintos incluyen:
* Búsqueda en profundidad (DFS)
* Algoritmo de Prim
* Algoritmo de Kruskal
* Sidewinder

Los algoritmos de resolución de laberintos incluyen:
* Búsqueda en profundidad (DFS)
* Búsqueda en anchura (BFS)
* Algoritmo de búsqueda A*
* Algoritmo de Dijkstra

![alt text](/assets/example.gif)

## Cómo Funciona

La estructura del proyecto se centra en tener un objeto `Maze` que recibe un objeto `Maze Generator` y un objeto `Maze Solver`, con controladores de eventos para asignar los diferentes algoritmos que se utilizarán y mostrarán en el canvas.

La parte más frustrante del proyecto fue desarrollar la lógica para permitir que la generación del laberinto ocurriera sin intervenciones no deseadas y, posteriormente, que la resolución del laberinto se llevara a cabo de manera fluida. El repintado del canvas también debe ser consistente con la lógica y los algoritmos.

### Los Algoritmos

#### Búsqueda en Profundidad (DFS)
  El DFS recorre una ruta en particular hasta que no tiene más rutas por explorar. Si el buscador llega a una intersección con múltiples rutas, seleccionará una ruta al azar. En ese punto, retrocederá a una intersección anterior del laberinto y tomará una ruta diferente.

  La funcionalidad principal del DFS se basa en la pila (stack) para garantizar que las "ramas" más lejanas del laberinto hayan sido exploradas antes de volver a las intersecciones anteriores.

```javascript
const next = this.adjacentCells(this.current);
if (next) {
  next.visited = true;
  this.stack.push(this.current);
  this.current.removeWalls(next);
  this.current = next;
} else if (this.stack.length > 0) {
  this.current = this.stack.pop();
  if (this.start === this.current) {
    maze.generating = false;
  }
}
```

#### Búsqueda en Anchura (BFS)

El BFS visita todas las celdas adyacentes de la celda actual antes de hacer que cada una de las celdas adyacentes subsequentes sea la siguiente celda actual para repetir el proceso.

```javascript
const neighbors = this.adjacentCells(this.current);
if (neighbors) {
  neighbors.forEach(neighbor => {
    neighbor.parent = this.current;
    this.queue.push(neighbor);
  })
}
let next = this.queue.shift();
next.explored = true;
this.current = next;
```

#### Algoritmo de Prim

La aplicación de Prim para la generación de laberintos gira en torno a seleccionar "vecinos" no explorados de rutas (o celdas) ya exploradas del laberinto. Estos "vecinos", etiquetados como celdas de frontera, se seleccionan al azar, abriendo paso para el laberinto.

#### Algoritmo de Kruskal

Una variante aleatoria del algoritmo voraz, este algoritmo recopila todos los bordes existentes del laberinto y divide cada celda en su propio conjunto único. A medida que los bordes se extraen uno por uno (de un arreglo), las dos celdas que son propietarias de ese borde se fusionarán en un solo conjunto. Este proceso se repite hasta que el arreglo que contiene los bordes esté vacío, o hasta que solo quede un conjunto.

Se implementó una estructura de datos de tipo árbol para controlar los conjuntos, ya que es sencillo encontrar la raíz de un conjunto adjuntando un árbol a otro.

#### Sidewinder

Sidewinder comienza desde la esquina superior izquierda y termina en la esquina inferior derecha. Funciona a lo largo de cada fila, abriendo un camino hacia el este y creando una colección de celdas de fila. Existe una probabilidad aleatoria de que el camino se abra hacia el norte, momento en el que la colección se vacía y una nueva colección comienza en la siguiente celda a la derecha, o en la más a la izquierda de la siguiente fila.

#### Algoritmo de Búsqueda A*

La búsqueda A* adopta un enfoque heurístico para encontrar el destino final. Cada celda tiene tres propiedades: `g`, que es la distancia desde el `g` de la celda actual más la distancia entre la siguiente celda y la celda actual. `h` es la distancia entre la siguiente celda y el destino final. `g` y `h` se suman para dar `f`, y de un arreglo de celdas no exploradas se selecciona aquella con el menor `f`.

#### Algoritmo de Dijkstra

El algoritmo de Dijkstra tiene un enfoque similar al de A*, sin embargo, utiliza las distancias entre la celda actual y sus celdas vecinas para determinar el camino a seguir. Este algoritmo puede no visualizarse en su máxima extensión debido a que las celdas vecinas suelen estar a la misma distancia de la celda actual.

## Tecnologías

- HTML5 Canvas
- jQuery
