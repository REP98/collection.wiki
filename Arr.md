# Arr

Manipulador de Matrices

Con esta clase PHP podemos manejar las matrices de una forma simple, pero potente logrando facilitar la forma en que interactuamos con los `array`.

## Métodos

### Estáticos

#### `from`
```PHP
public static function from(mixed $array = []): static
```
<p> Constructor inicial de `Arr` </p>

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$array` | `mixed`| Matris vacia | La matriz inicial |

Retorna `static`

#### `fill`
```PHP
public static function fill(int|array $start_index,  mixed $value, int $count=0): array
```
<p> Llena una matriz con valores dado </p>

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
| `$start_index` | `int\|array` | | Número de inicio o matriz con claves de inicio |
| `$value` | `mixed` | | Valor a rellenar |
| `$count` | `int` | 0 | Si `$start_index` es un número esto es la cantidad de datos a rellenar |

Retorna `array`

#### `wrap`
```PHP
public static function wrap($value): array
```
Encierra un valor en una matriz

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$value` | `mixed`|  | El Valor a encerrar |

Retorna `array`