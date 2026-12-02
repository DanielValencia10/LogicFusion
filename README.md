# LogicFusion

LogicFusion es un intérprete desarrollado en Racket para un lenguaje educativo con
sintaxis propia. El proyecto utiliza la especificación léxica y sintáctica de
EOPL/SLLGEN y contiene un evaluador con ambientes, procedimientos, estructuras de
control y colecciones.

## Integrantes

* **ANA SOFIA CANTILLO BOLAÑOS** — `202610112`
* **SARA JULISSA HERNANDEZ HERNANDEZ** — `202610102`
* **HECTOR DANIEL CARABALI VALENCIA** — `202410213`
* **SANTIAGO TORRES VANEGAS** — `202416930`

## Requisitos

- Racket y DrRacket instalados.
- La librería EOPL, incluida habitualmente en las distribuciones de Racket.

## Cómo correr el proyecto

### Desde DrRacket

1. Abrir `LP-ProyectoFinal.rkt`.
2. Presionar **Run** o usar `Ctrl + R`.
3. Ejecutar una prueba desde el área interactiva:

```racket
(ejemplos-procedimientos-control)
(ejemplos-colecciones)
```

### Con el intérprete interactivo

1. Abrir `LP-ProyectoFinal.rkt` y presionar **Run**.
2. Escribir `(interpretador)` en el área interactiva.
3. Cuando aparezca el prompt `-->`, pegar un programa completo de LogicFusion
   (desde `GLOBALS` hasta la última `}`). El intérprete lo ejecuta y muestra el resultado.

### Desde PowerShell

Desde la carpeta del proyecto:

```powershell
raco make LP-ProyectoFinal.rkt
racket LP-ProyectoFinal.rkt
```

Para abrir el intérprete interactivo y cargar el proyecto:

```powershell
racket -i -f LP-ProyectoFinal.rkt
```

También se pueden evaluar textos de LogicFusion directamente:

```racket
(probar "GLOBALS { } PROGRAM { proc main ( ) { return 1 + 2; } }")
```

## Funcionalidades implementadas

- Declaración de variables y constantes.
- Tipos `int`, `float`, `string`, `bool`, `void`, `list<T>`, `vector<T>`, `dict<T, U>` y `sat`,
  con validación de tipos (ver la sección *Sistema de tipos*).
- Operadores aritméticos (`+`, `-`, `*`, `/` y `mod`), comparadores y asignación con `->`.
- El módulo se escribe `mod` porque `%` es el comentario del lenguaje.
- Bloques `BLOCK` y variables temporales con `LOCALS`.
- Funciones lambda, procedimientos nombrados, clausuras y recursión.
- Paso de parámetros por valor.
- Impresión con `print`.
- Control de flujo con `if`, `else`, `switch`, `while` y `for`.
- Listas inmutables, vectores mutables y diccionarios.
- Cadenas (`longitud`, `concatenar`) e instancias SAT (`FNC`) con la primitiva `solve`.
- Ambiente basado en referencias y celdas.

## Ajustes de sintaxis respecto al enunciado

El enunciado permite "leves ajustes" a la sintaxis y pide que cada grupo proponga la de los vectores. Estas son las decisiones que tomamos y por qué.

### Literales de colecciones

| Estructura | Cómo se escribe en LogicFusion | Ejemplo |
|---|---|---|
| Lista vacía | `empty` | `list<int> nums = empty;` |
| Lista | corchetes `[ ]` | `list<int> nums = [1, 2, 3];` |
| Vector | `#[ ]` | `vector<int> v = #[1, 2, 3];` |
| Diccionario | llaves `{ }` con `clave : valor` | `{"Juan": 25, "Ana": 30}` |

En el enunciado las listas aparecen entre paréntesis, por ejemplo `(1, 2, 3)`. Los paréntesis ya se usan para agrupar expresiones, como en `(2 + 3) * 4`, y con ellos no se podría distinguir `(5)` de una lista de un solo elemento. Por eso las listas se escriben con corchetes, y los vectores llevan el prefijo `#` para no confundirse con ellas.

### Nombres de las primitivas

Los nombres de las primitivas llevan guion, como en el enunciado: `ref-list`, `make-list`, `make-vector`, `ref-vector`, `set-vector`, `append-vector`, `delete-val-vector` e `insert-val-vector`. Para que el analizador los lea como una sola palabra, el guion `-` se admite dentro de los identificadores. Consecuencia: la resta debe escribirse **con espacios** (`a - b`), porque `a-b` se lee como un único identificador.

### Primitivas de listas implementadas

`empty`, `empty?`, `head`, `tail`, `make-list`, `append`, `ref-list`, `length` y `list?`. Las listas son inmutables: `make-list`, `tail` y `append` devuelven una lista nueva y no modifican la original. `head` y `tail` sobre una lista vacía, y `ref-list` con un índice fuera de rango, producen un error.

### Primitivas de vectores implementadas

| Primitiva | Descripción |
|---|---|
| `vector?(valor)` | Indica si el valor es un vector |
| `make-vector(n)` | Crea un vector de tamaño `n`; al declararlo se rellena con el valor por defecto del tipo (`0`, `0.0`, `""`, `False`, ...) |
| `ref-vector(v, i)` | Obtiene el elemento en la posición `i` |
| `set-vector(v, i, valor)` | Cambia el elemento en la posición `i` |
| `append-vector(v, valor)` | Agrega un elemento al final |
| `delete-val-vector(v, i)` | Elimina el elemento en la posición `i` |
| `insert-val-vector(v, i, valor)` | Inserta un elemento en la posición `i` |

Los índices comienzan en `0`. Las operaciones sobre vectores modifican el vector
original y varias variables pueden compartir el mismo vector. Un `vector<T>` guarda
el tipo `T` de sus elementos y `set-vector`, `append-vector` e `insert-val-vector`
validan que cada valor nuevo lo respete.

## Sistema de tipos

Las declaraciones llevan un tipo (`int a = 10;`, `const float pi = 3.14;`) y el
intérprete lo valida en tres momentos:

1. **Al crear** una variable o constante.
2. **Al asignar** con `->` (el tipo declarado no cambia; las constantes no se pueden asignar).
3. **Al invocar** un procedimiento, para cada parámetro según su tipo declarado.

| Tipo | Valores que acepta |
|---|---|
| `int` | Enteros (`3` sí, `3.0` y `3.5` no) |
| `float` | Cualquier número, incluidos los enteros (`float x = 20;` es válido) |
| `string` | Cadenas entre comillas dobles |
| `bool` | `True` o `False` |
| `void` | Cualquier valor; la variable puede cambiar de tipo libremente |
| `list<T>` | Listas cuyos elementos son todos de tipo `T` |
| `vector<T>` | Vectores cuyos elementos son todos de tipo `T` |
| `dict<T, U>` | Diccionarios con claves de tipo `T` y valores de tipo `U` |
| `sat` | Instancias SAT (`FNC n (...)`) |

Si un valor no coincide, el programa termina con un error del estilo
`El valor "hola" no coincide con el tipo "int"`.

El vector guarda el tipo de sus elementos al declararse: `vector<string> s = make-vector(3);`
llena las posiciones con `""`, mientras que los valores de un literal como `#[0, 0]`
sí se validan contra el tipo y fallarían para `vector<string>`.

## Ejemplo básico

```racket
GLOBALS {
  int numero = 5;
  proc factorial = lambda ( int n ) {
    return if ( n <= 1 ) { 1; } else { n * factorial(n - 1); };
  }
}
PROGRAM {
  proc main ( ) {
    return factorial(numero);
  }
}
```

## Pruebas incorporadas

El archivo incluye cinco suites de ejemplos que verifican el resultado esperado:

- `(ejemplos-procedimientos-control)`: procedimientos, lambda, clausuras,
  recursión, impresión y estructuras de control.
- `(ejemplos-colecciones)`: listas, vectores y casos de error.
- `(ejemplos-tipos)`: declaración de cada tipo, asignación, parámetros y vectores con tipo.
- `(ejemplos-cadenas-y-diccionarios)`: cadenas y diccionarios.
- `(ejemplos-sat)`: instancias SAT y `solve`.

Cada prueba exitosa imprime `[OK]` y una prueba fallida informa el resultado
esperado y el obtenido.

## Limitaciones conocidas

- La división entre enteros devuelve el cociente entero (`17 / 5` da `3`); si algún operando
  es flotante devuelve un decimal (`7.5 / 2.0` da `3.75`).
- `and`, `or` y `not` no son primitivas del lenguaje (el enunciado solo define las aritméticas
  y las relacionales); se simulan con procedimientos e `if`.
- Las primitivas del lenguaje (`head`, `keys`, `values`, `solve`, ...) se reconocen antes
  que los procedimientos del usuario, así que un procedimiento con uno de esos nombres
  no podría invocarse.

## Estructura del proyecto

```text
LogicFusion/
├── .gitignore
├── LP-ProyectoFinal.rkt
└── README.md
```

## Enlace al repositorio

[https://github.com/DanielValencia10/LogicFusion.git](https://github.com/DanielValencia10/LogicFusion.git)

## Declaración de uso de inteligencia artificial

- Aclarar conceptos.
- Corregir errores de sintaxis de Racket y de la gramática.
- Crear casos de prueba.
- Redactar y mejorar los comentarios del código y el README.
