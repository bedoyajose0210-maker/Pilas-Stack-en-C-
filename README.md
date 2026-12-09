# Pilas (Stack) en C# (.NET)

Taller académico de **Estructuras de Datos en C#** (Universitaria de Colombia) orientado a la implementación propia de **pilas dinámicas mediante nodos enlazados (principio LIFO)** aplicando programación orientada a objetos, encapsulamiento y manejo directo de referencias, **sin utilizar colecciones predefinidas** (`Stack<T>`, `List<T>`, `LinkedList<T>`, vectores ni matrices).

---

## Estructura del repositorio

```text
Taller_Pilas_CSharp/
├── .gitignore
├── README.md
├── TallerPilas.sln                      # Solución completa de Visual Studio
├── NavegadorInteligente/                # Reto académico principal (Secciones 8 a 10)
│   ├── NavegadorInteligente.sln
│   ├── NavegadorInteligente.csproj
│   ├── Nodo.cs                          # Nodo con dirección (Dato) y enlace (Siguiente)
│   ├── Pila.cs                          # Pila dinámica propia: Push, Pop, Peek, Count, IsEmpty, Mostrar, Clear
│   ├── Navegador.cs                     # Gestión de página actual, pila Atrás y pila Adelante
│   └── Program.cs                       # Menú interactivo (opciones 0 a 8) y validaciones
├── EditorTextoPila/                     # Ejercicio guiado (Secciones 2 a 7)
│   ├── EditorTextoPila.csproj
│   ├── Nodo.cs                          # Nodo de estado del documento
│   ├── Pila.cs                          # Pila dinámica para el historial de Deshacer
│   ├── EditorTexto.cs                   # Lógica del documento y su historial
│   └── Program.cs                       # Menú de consola (opciones 0 a 7)
└── docs/
    ├── DIAGRAMAS.md                     # Diagrama UML y representación gráfica de las dos pilas
    ├── MATRIZ_PRUEBAS.md                # Matriz de pruebas verificada y prueba de escritorio
    └── SUSTENTACION.md                  # Preguntas de comprensión (7.2), sustentación (10.4) y conclusiones
```

---

## Requisitos y ejecución

### Opción 1: Visual Studio Community (recomendado)
1. Abrir `TallerPilas.sln` (o `NavegadorInteligente/NavegadorInteligente.sln`).
2. Establecer **NavegadorInteligente** como proyecto de inicio (*Set as Startup Project*).
3. Presionar **F5** o **Ctrl + F5** para compilar y ejecutar en consola.

### Opción 2: Terminal con .NET SDK (.NET 8 o superior)
```bash
# Ejecutar el reto principal (Navegador Inteligente)
dotnet run --project NavegadorInteligente

# Ejecutar el ejercicio guiado (Editor de Texto con Deshacer)
dotnet run --project EditorTextoPila
```

---

## Funcionalidades implementadas — Navegador Inteligente

Modelo estructural: `Pila Atrás ← Página actual → Pila Adelante`

| Opción | Método | Descripción | Complejidad temporal |
| :---: | :--- | :--- | :---: |
| 1 | `VisitarPagina(string)` | Visita una dirección nueva, apila la actual en Atrás y vacía Adelante. | $O(1)$ |
| 2 | `Retroceder()` | Recupera la cima de Atrás y apila la página actual en Adelante. | $O(1)$ |
| 3 | `Avanzar()` | Recupera la cima de Adelante y apila la página actual en Atrás. | $O(1)$ |
| 4 | `MostrarPaginaActual()` | Muestra la dirección de la página actualmente abierta. | $O(1)$ |
| 5 | `MostrarHistorialAtras()` | Recorre y muestra la pila Atrás desde la cima hasta la base. | $O(n)$ |
| 6 | `MostrarHistorialAdelante()` | Recorre y muestra la pila Adelante desde la cima hasta la base. | $O(n)$ |
| 7 | `ContarPaginas()` | Informa la cantidad de elementos en Atrás, Adelante y el total en pilas. | $O(1)$ |
| 8 | `LimpiarHistorial()` | Vacía ambas pilas conservando intacta la página actual. | $O(1)$ |
| 0 | Salir | Finaliza la ejecución del programa. | $O(1)$ |

### Validaciones y restricciones cumplidas
- **Sin colecciones predefinidas:** `<ImplicitUsings>disable</ImplicitUsings>` y cero uso de `Stack<T>`, `List<T>`, `LinkedList<T>`, arreglos o matrices.
- **Direcciones vacías:** `VisitarPagina` rechaza entradas vacías o solo con espacios en blanco sin alterar el historial.
- **Misma página actual:** si se intenta visitar la misma dirección actual (sin distinguir mayúsculas/minúsculas), no se modifica ninguna pila.
- **Pilas vacías:** `Retroceder` y `Avanzar` verifican `IsEmpty()` antes de ejecutar `Pop()`, evitando excepciones o pérdida de estado.
- **Encapsulamiento:** las pilas y referencias internas (`cima`, `cantidad`, `pilaAtras`, `pilaAdelante`, `paginaActual`) son privadas; `Program` interactúa únicamente a través de `Navegador`.

---

## Diagrama UML de clases (`NavegadorInteligente`)

```mermaid
classDiagram
    class Program {
        +Main()$ void
        -MostrarMenu()$ void
    }

    class Navegador {
        -string paginaActual
        -Pila pilaAtras
        -Pila pilaAdelante
        +string PaginaActual
        +VisitarPagina(string direccion) void
        +Retroceder() void
        +Avanzar() void
        +MostrarPaginaActual() void
        +MostrarHistorialAtras() void
        +MostrarHistorialAdelante() void
        +ContarPaginas() void
        +LimpiarHistorial() void
    }

    class Pila {
        -Nodo? cima
        -int cantidad
        +Pila()
        +IsEmpty() bool
        +Push(string dato) void
        +Pop() string?
        +Peek() string?
        +Count() int
        +Mostrar() void
        +Mostrar(string titulo) void
        +Clear() void
    }

    class Nodo {
        +string Dato
        +Nodo? Siguiente
        +Nodo(string dato)
    }

    Program --> Navegador : usa
    Navegador *-- "2" Pila : pilaAtras / pilaAdelante
    Pila o-- "0..*" Nodo : cima
    Nodo --> "0..1" Nodo : Siguiente
```

---

## Conclusiones

1. **Principio LIFO en problemas reales:** tanto la función *Deshacer* de un editor de texto como los botones *Atrás* y *Adelante* de un navegador web responden naturalmente al comportamiento *Last In, First Out*, pues siempre se requiere recuperar el estado más reciente antes que los anteriores.
2. **Coordinación de dos pilas:** separar el historial en `pilaAtras` y `pilaAdelante` manteniendo `paginaActual` fuera de ambas permite moverse bidireccionalmente en tiempo constante $O(1)$ sin recorrer estructuras ni duplicar la página actual.
3. **Coherencia temporal al bifurcar:** descartar `pilaAdelante` mediante `Clear()` al visitar una dirección distinta tras haber retrocedido evita historiales contradictorios, replicando el comportamiento estándar de cualquier navegador real.
4. **Eficiencia con nodos enlazados:** mantener las referencias `cima` y el contador `cantidad` garantiza operaciones estructurales (`Push`, `Pop`, `Peek`, `Count`, `IsEmpty`, `Clear`) en $O(1)$, reservando $O(n)$ exclusivamente para la visualización completa con `Mostrar()`.

---

## Documentación adicional

- [Diagramas UML y trazabilidad de las dos pilas](docs/DIAGRAMAS.md)
- [Matriz de pruebas funcionales y prueba de escritorio](docs/MATRIZ_PRUEBAS.md)
- [Guía de comprensión y sustentación](docs/SUSTENTACION.md)
