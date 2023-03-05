# Arr

Manipulador de Matrices

Con esta clase PHP podemos manejar las matrices de una forma simple, pero potente logrando facilitar la forma en que interactuamos con los `array`.

Implementa `ArrayAccess` la interfaz para proporcionar acceso a objetos como arrays, para conocer sus métodos visite [ArrayAccess](https://www.php.net/manual/es/class.arrayaccess.php).

Ejemplo
```php
use Rep98\Collection\Helpers\Arr;

$a = Arr::from(["profile" => ["username" => "rep98"]]);
$a->color = "red";

echo $a["color"]; // red
echo $a; // '{"profile":{"username":"rep98"},"color":"red"}'
echo $a->get("profile.username"); // "rep98"
```

## Métodos

### `from`

```php
public static function from(mixed $array = []): static
```
Constructor inicial de `Arr`

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$array` | `mixed`| Matris vacia | La matriz inicial |

Retorna [`static`](Arr)

Ejemplo:
```php
$a = Arr::from(); // Arr;
$b = Arr::from($a); // $a
$c = Arr::from(["test"=>"some"]); // Arr
```


### `fill`

```php
public static function fill(int|array $start_index,  mixed $value, int $count=0): array
```
Llena una matriz con valores dado

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|------:|----------|
| `$start_index` | `int\|array` | | Número de inicio o matriz con claves de inicio |
| `$value` | `mixed` | | Valor a rellenar |
| `$count` | `int` | 0 | Si `$start_index` es un número esto es la cantidad de datos a rellenar |

Retorna `array`

Ejemplo:
```php
$a = Arr::fill(0, "test", 3); // ["test", "test", "test"];
$b = Arr::fill(["has", "have"], true); // ["has"=>true, "have"=>true]
```

### `wrap`

```php
public static function wrap($value): array
```
Encierra un valor en una matriz

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$value` | `mixed`|  | El Valor a encerrar |

Retorna `array`

Ejemplo:
```php
$a = Arr::wrap(); // [];
$b = Arr::wrap("test"); // ["test"]
$c = Arr::wrap([1]); // [1]
$Arr = Arr::from(["rep","98"]);
$d = Arr::wrap($arr) // ["rep","98"]
```

### `loadPath`

```php
public static function loadPath(string $file): Arr|bool
```
Intenta Cargar una matriz desde un archivo dado

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$value` | `mixed`|  | El Valor a encerrar |

Retorna [`Arr`](Arr)|`False`

> Genera una excepción del tipo `FileNotFound` si el archivo dado no existe.

Ejemplo:

Archivo array.php
```php
return [
    "test" => "some"
];
```

Archivo notisarray.php
```php
return "I not an array";
```

```php
$a = Arr::loadPath("path/to/array.php");
$a->all() // ["test"=>"some"];
$b = Arr::loadPath("path/to/notisarray.php"); // False

Arr::loadPath("file-not-found.php");
/**
 * Rep98\Collection\Exceptions\FileNotFound: 
 * File file-not-found.php does not exist or cannot be loaded.
 **/
```

### `isAssoc`

```php
public static function isAssoc(array $array): bool
```

Verifica si una matriz es asociativa,

> Una matriz es "asociativa" si no tiene claves numéricas secuenciales que comiencen con cero.

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$array` | `array`|  | La matriz a verificar |

Retorna `bool`

Ejemplo:

```php
Arr::isAssoc(["test" => "case"]); // TRUE
Arr::isAssoc(["test", "case"]); // FALSE
```

### `isList`

```php
public static function isList(array $array): bool
```

Determina si la matriz es una Lista

> Una matriz es una "lista" si todas las claves de la matriz son números enteros secuenciales que comienzan desde 0 sin espacios intermedios.

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$array` | `array`|  | La matriz a verificar |

Retorna `bool`

Ejemplo:

```php
Arr::isList(["test" => "case"]); //  FALSE
Arr::isList(["test", "case"]); // TRUE
```

### `add`

```php
public function add(mixed $key, mixed $value): Arr
```

Añade un elemento a la matriz si no existe


Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$key` | `mixed`|  | La clave |
|`$value` | `mixed`|  | El Valor |

Retorna [`Arr`](Arr)

Ejemplo:

```php
$a = Arr::from();
var_dump($a->all()); // []
$a->add("key", "val");
var_dump($a->all()); // ["key" => "val"]
```

### `set`

```php
public function set(mixed $key, mixed $value): Arr
```

Añade o Actualiza elementos de una matriz

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$key` | `mixed`|  | La clave |
|`$value` | `mixed`|  | El Valor |

Retorna [`Arr`](Arr)

Ejemplo:

```php
$a = Arr::from();
$a->set("test", true); // ["test" => true]
$a->set("php.test", "some"); 
// ["test" => true, "php" => ["test" => "some"]]
$a->set("test", $a["php"]["test"]);
// ["test" => ["test" => "some"], "php" => ["test" => "some"]]
```

### `get`

```php
public function get(mixed $key = null, mixed $default = null): mixed
```

Obtiene uno o varios elementos de la matriz, puede usar la notación de puntos para buscarla

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$key` | `mixed`| null  | La clave a buscar |
|`$default` | `mixed`| null | El Valor por defecto si no lo encuentra |

Retorna `mixed`

Ejemplo:

```php
$a = Arr::from(["test"=>"case", "php"=> ["unit" => "frameword"]]);
$a->get("test"); // case
$a->get("php.unit"); // frameword
$a->get(); // ["test"=>"case", "php"=> ["unit" => "frameword"]]
$a["test"]; // case
```

### `exists`

```php
public function exists($key, $strict = false): bool
```

Verifica si existe una clave en la matriz

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$key` | `mixed`| null  | La clave a validar |
|`$strict` | `mixed`| null | Indica si la comparación debe ser estricta |

Retorna `bool`

Ejemplo:

```php
$a = Arr::from(["test"=>"case", "php"=> ["unit" => "frameword"]]);
$a->exits("test"); // True
```

### `contains`

```php
public function contains(mixed $value, bool $strict = false): bool
```

Verifica si la matriz contiene un valor

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$value` | `mixed`| null  | El valor a validar |
|`$strict` | `mixed`| null | Indica si la comparación debe ser estricta |

Retorna `bool`

Ejemplo:

```php
$a = Arr::from(["test"=>"case", "php"=> ["unit" => "frameword"]]);
$a->contains("case"); // True
```

### `shuffle`

```php
public function shuffle(int|null $seed = null): array
```

Mezcla una Matriz

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$seed` | `int\|null`| null  | Una Semilla para su mezcla aleatoria |

Retorna `array`

Ejemplo:

```php
$a = Arr::from(["test"=>"case", "php"=> ["unit" => "frameword"]]);
$a->shuffle(); // Ramdon Array
```

### `has`

```php
public function has(mixed $offset): bool
```

Comprueba si existe un índice

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$offset` | `mixed`|   | El índice a comprobar |

Retorna `bool`

Ejemplo:

```php
$a = Arr::from(["test"=>"case", "php"=> ["unit" => "frameword"]]);
$a->has("test"); // True
$a->has("php.unit"); // True
$a->has("key.notfound"); // False
```

### `except`

```php
public function except($keys): array
```

Extrae parte de una Array identificada por su claves

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$keys` | `mixed`|   | La clave a identificar |

Retorna `array`

Ejemplo:

```php
$a = Arr::from(["test"=>"case", "php"=> ["unit" => "frameword"]]);
$a->except("test"); // ["php"=> ["unit" => "frameword"]]
$a->get(); // ["php"=> ["unit" => "frameword"]]
```


### `chunk`

```php
public function chunk(int $length, bool $preserve_keys = false): array
```

Divide la matriz en fragmentos

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$length` | `int`|   | El tamaño de cada fragmento. |
| `$preserve_keys`     | `bool` | `false` | Cuando se establece en true las keys serán preservadas |

Retorna `array`

Ejemplo:

```php
$a = Arr::from(["test"=>"case", "php"=> ["unit" => "frameword"]]);
$a->except("test"); // ["php"=> ["unit" => "frameword"]]
$a->get(); // ["php"=> ["unit" => "frameword"]]
```

### `column`

```php
public function column(mixed $column_key, mixed $index_key = null): array
```

Divide la matriz en fragmentos

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$column_key` | `mixed`|   | La columna de valores a devolver |
| `$index_key`     | `mixed` | `null` | La columna a usar como los índices/claves para el array devuelto |

Retorna `array`

Ejemplo:

```php
$arr = Arr::from([
    ["id"=>512, "name" => "jhon doe"],
    ["id"=>513, "name" => "pedro perez"]
]);
var_dump($arr->column("name", "id"));
/**
 * [
 *   512 => "jhon doe",
 *   513 => "pedro perez"
 * ]
 **/
```

### `combine`

```php
public function combine(array $values): array|false
```

Crea un nuevo array, usando una matriz para las claves y otra para sus valores

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$values` | `array`|   | Array de valores a usar |

Retorna `array|false`

Ejemplo:

```php
$arr = Arr::from(['green', 'red', 'yellow']);
var_dump($arr->combine(['avocado', 'apple', 'banana']));
/**
 * [
 *  "green" => "avocado",
 *  "red" => "apple",
 *  "yellow" => "banana"
 * ]
 **/
```


### `divide`

```php
public function divide(): array
```

Divide la matriz en una matriz multidimención compuesto de claves y valores

Retorna `array`

Ejemplo:

```php
$arr = Arr::from(['green', 'red', 'yellow']);
var_dump($arr->combine(['avocado', 'apple', 'banana']));
/**
 * [
 *  "green" => "avocado",
 *  "red" => "apple",
 *  "yellow" => "banana"
 * ]
 **/
```

### `count`

```php
public function count(bool $countValue = false): int|array
```

Cuenta los items de una matriz o sus valores

Parámetros

|Nombre|Tipo|Default|Descripción|
|------|----|-------|----------|
|`$countValue` | `bool`|   | si es true contara los valores de la matriz |

Retorna `int|array`

Ejemplo:

```php
$arr = Arr::from([1, "hello", 1, "world", "hello"]);

var_dump(
    $arr->count(), // 5
    $arr->count(true) // [1 => 2, "hello" => 2, "world" => 1]
);
```

### `diff`
```php
public function diff(array|string $flat = self::DIFF, callable|null|array $callback = null, ...$array): array
```
Calcula la diferencia entre arrays

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
|  `$flat`  |  `array\|string`   |   `Arr::DIFF`  | Tipo de Calculo, Valores Posibles `Arr::DIFF`, `Arr::DIFF_ASSOC`, `Arr::DIFF_KEY`, `Arr::DIFF_UKEY`, `Arr::DIFF_UASSOC` |
|  `$callback`   |  `callable\|null\|array`   |  `null`   | Funciones o demas Matrices |
|  `...$array`  |   `array`  |     | demas matrices |

Retorna `int\|array`

```php
$arr = Arr::from(['blue'  => 1, 'red'  => 2, 'green'  => 3, 'purple' => 4]);
$dif = ['green' => 5, 'blue' => 6, 'yellow' => 7, 'cyan'   => 8];
$a = $arr->diff(Arr::DIFF_UKEY, function($k1, $k2) {
    return $k1 == $k2 ? 0 : ($k1 > $k2 ? 1 : -1);
}, $dif);
var_dump( $a );
/**
array (size=2)
  'red' => int 2
  'purple' => int 4
 */
```

### `merge`
```php
public function merge(...$array): array
```
Añade y mescla matrices

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `...$array` | `array` | | Matrices a mezclar |

Retorna `array`

Ejemplo:
```php
$arr = Arr::from(["html", "css"]);
var_dump($arr->merge(["js"]));
// ["html", "css", "js"]
```

### `mergeRecursive`
```php
public function mergeRecursive(...$array): array
```
Anade y mescla matrices de forma recursiva

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `...$array` | `array` | | Matrices a mezclar |

Retorna `array`

Ejemplo:
```php
$arr = Arr::from(["color" => array("favorite" => "red"), 5]);
$arr2 = [
    10, 
    "color" => ["favorite" => "green", "blue"]
];
var_dump($arr->mergeRecursive($arr2));
/*
[
   'color' => [
      'favorite' => [
         'red', 'green'
      ],
       0 => 'blue'
   ],
   0 => 5,
   1 => 10
]
 */
```

### `extend`
```php
public function extend(array $array): array
```

Extiende una matriz

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$array` | `array` | | Matriz para extender |

Retorna `array`

Ejemplo:
```php
$arr = Arr::from([
    "system" => [
        "lang" => "en-US",
        "theme" => "auto"
    ],
    "debug" => false
]);
$arr2 = [
    "system" => [
        "lang" => "es-VE"
    ],
    "debug" => true
];
var_dump($arr->extend($arr2));
/*
[
    "system" => [
        "lang" => "es-VE",
        "theme" => "auto"
    ],
    "debug" => true
]
 */
```

### `filter`
```php
public function filter(callable $callback = null): array
```
Filtra datos de una matriz

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$callback` | `callable` | null | Función de filtrado |

Retorna `array`

Ejemplo:
```php
$arr = Arr::from(['a' => 1, 'b' => 2, 'c' => 3, 'd' => 4, 'e' => 5]);

var_dump(
    $arr->filter(function($a, $b) {
        return $a & 1;
    })
);
// RETURN
/*
[
  'a' => 1,
  'c' => 3,
  'e' => 5
]
*/
```

### `filterNotNull`
```php
public function filterNotNull(): array
```
Filtra una matriz y elimina los valores nulos

Retorna `array`

Ejemplo:
```php
$arr = Arr::from([
    0=> "not_null",
    1 => null,
]);

var_dump(
    $arr->filterNotNull()
);
// [  0 => "not_null" ]
```

### `flip`
```php
public function flip(bool $returnClass = false): Arr|array
```
Intercambia todas la claves por sus valores conviritendolo en una matriz asociativ

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$returnClass` | `bool` | | Si es `true` retornara una instancia de `Arr` |

Retorna [`Arr`](Arr)|`array`

Ejemplo:
```php
$arr = Arr::from([
     "fruta" =>"mango",
    "color" => "rojo",
]);
var_dump( $arr->flip() );
// [ "mango" => "fruta", "rojo" => "color" ]
```

### `first`
```php
public function first(): mixed
```
Obtiene el valor del primer elemento

Retorna `mixed`

Ejemplo:
```php
$arr = Arr::from([
     "fruta" =>"mango",
    "color" => "rojo",
]);
var_dump( $arr->first() ); 
// mango
```

### `last`
```php
public function last(): mixed
```
Obtiene el valor del Ultimo elemento

Retorna `mixed`

Ejemplo:
```php
$arr = Arr::from([
     "fruta" =>"mango",
    "color" => "rojo",
]);
var_dump( $arr->last() ); 
// rojo
```

### `keys`
```php
public function keys(): array
```
Obtiene las claves de la matriz

Retorna `array`

Ejemplo:
```php
$arr = Arr::from([
     "fruta" =>"mango",
    "color" => "rojo",
]);
var_dump( $arr->keys() ); 
// ["fruta", "color"]
```
### `map`
```php
public function map(?callable $callback = null): array
```
Mapea la matriz y retorna su valores por una funcion dada

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$callback` | `callable` | `null` | la función a pasar o `null` para usar el mapeo natura |

Retorna `array`

Ejemplo:
```php
$arr = Arr::from([
     "fruta" =>"mango",
    "color" => "rojo",
]);
var_dump( $arr->keys() ); 
// ["fruta", "color"]
```

### `keys`
```php
public function keys(): array
```
Obtiene las claves de la matriz

Retorna `array`

Ejemplo:
```php
$arr = Arr::from([
     "fruta" =>"mango",
    "color" => "rojo",
]);
var_dump( $arr->keys() ); 
// ["fruta", "color"]
```
### `searchKeyByValue`
```php
public function searchKeyByValue(mixed $search_value, bool $strict = false): array
```
Busca una clave por su valor

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$search_value` | `mixed` |  | el valor a buscar |
| `$strict` | `bool` | `false`|  Indica si la busquedad debe ser estricta |

Retorna `array`

Ejemplo:
```php
$arr = Arr::from([
     "fruta" =>"mango",
    "color" => "rojo",
]);
var_dump( $arr->searchKeyByValue("mango") ); 
// ["fruta"]
```

### `search`
```php
public function search(mixed $needle, bool $strict = false): int|string|false
```
Busca un valor en la matriz y retorna su clave

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$needle` | `mixed` |  | el valor a buscar |
| `$strict` | `bool` | `false`|  Indica si la busquedad debe ser estricta |

Retorna `int|string|false`

Ejemplo:
```php
$arr = Arr::from([
     "fruta" =>"mango",
    "color" => "rojo",
]);
var_dump( $arr->search("mango") ); 
// "fruta"
```

### `only`
```php
public function only(mixed $keys): array
```

Retorna una matriz solo con las claves dadas

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$keys` | `mixed` |  | Lista de Claves |

Retorna `array`

Ejemplo:
```php
$arr2 = Arr::from([1 => "one", 2=> "two", 3 => "there"]);
var_dump( $arr2->only([1,3]) ); 
// [1 => "one", 3 => "there"]
```

### `intersect`
```php
public function intersect(array $items): Arr
```

Calcula la intersección de arrays

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$items` | `array` |  | Un array con el que comparar los valores. |

Retorna [`Arr`](Arr)

Ejemplo:
```php
var_dump( 
     Arr::from(["a" => "green", "red", "blue"])
     ->intersect(["b" => "green", "yellow", "red"])->all() 
); 
// ["a" => "green", 0 => "red"]
```

### `intersectByKeys`
```php
public function intersectByKeys(array $items): Arr
```

Calcula la intersección de arrays usando sus claves para la comparación

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$items` | `array` |  | Un array con el que comparar las claves. |

Retorna [`Arr`](Arr)

Ejemplo:
```php
var_dump( 
     Arr::from(["a" => "green", "red", "blue"])
     ->intersectByKeys(["b" => "green", "yellow", "red"])->all() 
); 
// [0 => "red", 1 => "blue"]
```

### `all`
```php
public function all(): array
```

Retorna toda la Matriz, similar a [get](Arr#get) sin parametros.

Retorna `array`

Ejemplo:
```php
var_dump( 
     Arr::from(["a" => "green", "red", "blue"])->all() 
); 
// ["a" => "green", "red", "blue"]
```

### `toJson`
```php
public function toJson(int $flags = 0): string
```

Retorna la matriz en formato JSON

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$flags` | `int` | 0 | Máscara de bits, para conocerlas visite [Constantes de JSON.](https://www.php.net/manual/es/json.constants.php) |

Retorna `string`

Ejemplo:
```php
echo Arr::from(["a" => "green", "red", "blue"])->toJson();
// '{"a":"green","0":"red","1":"blue"}'
```
### `isEmpty`
```php
public function isEmpty(): bool
```

Verifica si el Elemento esta Vacia

Retorna `bool`

Ejemplo:
```php
var_dump(Arr::from(["a" => "green", "red", "blue"])->isEmpty()); // False
var_dump(Arr::from([])->isEmpty()); // true
var_dump(Arr::from()->isEmpty()); // true
```

### `join`
```php
public function join(string $glue, string $finalGlue = ''): string
```

Une elementos de un array en un string

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$glue` | `string` |  | Separador de los elementos |
| `$finalGlue` | `string` | "" | Separador final de los elementos |

Retorna `string`

Ejemplo:
```php
echo Arr::from(["firstname", "lastname", "email", "phone"])
          ->join(", ", " and ");
// 'firstname, lastname, email and phone'
```

### `pad`
```php
public function pad(int $length, mixed $value): array
```

Rellena un array a la longitud especificada con un valor

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$length` | `int` |  | Nuevo tamaño del array. |
| `$value` | `mixed` |  | Valor a rellenar si array es menor que `$length`. |

Retorna `array`

Ejemplo:
```php
var_dump(Arr::from([12, 10, 1])->pad(4, 0));
// [12, 10, 1, 0]
```

### `push`
```php
public function push(mixed ...$values): int
```

Inserta uno o más elementos al final de un array

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `...$values` | `mixed` |  | Valores a añadir |

Retorna `array`

Ejemplo:
```php
$arr = Arr::from([12, 10, 1]);
$arr->push(0);
var_dump($arr->get());
// [12, 10, 1, 0]
```

### `pull`
```php
public function pull($key, $default = null)
```

Inserta uno o más elementos al final de un array

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$key` | `mixed` |  | La clave |
| `$default` | `mixed` | `null` | El Valor por defecto a retornar si la clave no existe |

Retorna `array`

Ejemplo:
```php
$arr2 = Arr::from([12, 10, 1]);
$i = $arr2->pull(2); 
echo $i // 1
var_dump($arr->get()); // [12, 10]
```

### `prepend`
```php
public function prepend($value, $key = null): Arr
```

Añade un elemento al principio de la matriz

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$value` | `mixed` |  | Los valores |
| `$key` | `mixed` | `null` | La nueva clave del valor |

Retorna [`Arr`](Arr)

Ejemplo:
```php
var_dump(Arr::from([12, 10, 1])->prepend(2)->all()); // [2, 12, 10, 1]
var_dump(Arr::from([12, 10, 1])->prepend(2, 1)->all()); // [2, 12, 1]
```

### `remove`
```php
public function remove($keys = null): Arr
```

Remueve uno o varios elementos de la matriz por su claves

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$key` | `mixed` | `null` | La clave a remover |

> `$key` puede ser el nombre de una clave o puede usar la notación de puntos para matrices multidimesionales


Retorna [`Arr`](Arr)

Ejemplo:
```php
var_dump(
     Arr::from([12, 10, 1])->remove()->all(), // empty
     Arr::from([12, 10, 1])->remove([])->all(), // [12, 10, 1]
     Arr::from([
          "color" => ["red" => "#f00", "blue" =>"#0f0"]
     ])->remove("color.blue")->get("color.blue","NONE") // NONE
 ); 
```

### `replace`
```php
public function replace(array|bool $recursive = false, ...$replacements): array
```

Reemplaza los elementos del array original con elementos de array adicionales

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$recursive` | `array\|bool` | `false` | Indica si el reemplazo es recursivo |
| `...$replacements` | `array` |  | Arrays de los cuales se extraerán los elementos |

> Si `$recursive` es una matriz se usara como array para los cuales extraer los elementos


Retorna `array`

Ejemplo:
```php
var_dump(
     Arr::from(["naranja", "plátano", "manzana", "frambuesa"])
          ->replace(
               [0 => "piña", 4 => "cereza"],
               [0 => "uva"]
          ), 
     // RETURN
     // ["uva", "plátano", "manzana", "frambuesa", "cereza"]
     Arr::from([
          'cítricos' =>  ["naranja"], 
          'bayas' => ["mora", "frambuesa"]
     ])->replace(true, [
          'cítricos' => ['piña'], 
          'bayas' => ['arándano']
     ])
     /*
     [
          'cítricos' => ['piña'],
          'bayas' => ["arándano", "frambuesa"]
     ]
      */
 ); 
 ```

### `reverse`
```php
public function reverse(bool $preserve_keys = true): array
```

Devuelve un array con los elementos en orden inverso

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$preserve_keys` | `bool` | `true` | Indica si se desea preservar las claves |


Retorna `array`

Ejemplo:
```php
var_dump(
     Arr::from(["naranja", "plátano", "manzana", "frambuesa"])
          ->reverse(false)
     // ["frambuesa", "manzana", "plátano", "naranja"]
 ); 
 ```

### `unique`
```php
public function unique(int $flags = SORT_STRING): Arr
```

Elimina valores duplicados de un array

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$flags` | `int` | `SORT_STRING` | Se utiliza para modificar el tipo de orden usando, para saber más visite [`array-unique PHP`](https://www.php.net/manual/es/function.array-unique.php) |

Retorna [`Arr`](Arr)

Ejemplo:
```php
var_dump(
     Arr::from(["a" => "verde", "rojo", "b" => "verde", "azul", "rojo"])
          ->unique()->all()
     // ["a" => "verde", "rojo", "azul"]
 ); 
 ```
### `union`
```php
public function union(array $items): Arr
```

Permite Unir la matriz actual con otra matriz similar a merge

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$items` | `array` |  | la matriz para unificar |

Retorna [`Arr`](Arr)

Ejemplo:
```php
var_dump(
     Arr::from(["hello"])
          ->union([5 => "world"])->all()
     // [
     //    0 => "hello",
     //    5 => "world"
     // ]
 ); 
 ```

### `values`
```php
public function values(): array
```

Retorna los valores de la matriz

Retorna `array`

Ejemplo:
```php
var_dump(
     Arr::from(["size" => "XL", "color" => "gold"])
          ->values()
     // ["XL", "gold"]
 ); 
 ```

### `query`
```php
public function query(): string
```

Generar una cadena de consulta codificada estilo URL a partir de la matriz actual

Retorna `string`

Ejemplo:
```php
var_dump(
     Arr::from(["username" => "myuser@domain.com", "alias" => "jhon doe"])
          ->query()
     // 'username=myuser%40domain.com&alias=jhon%20doe'
 ); 
 ```

### `sort`
```php
public function sort($callback = null): Arr
```

Ordena la matriz actual

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$callback` | `mixed` | `null` | función o nulo |


Retorna [`Arr`](Arr)

Ejemplo:
```php
$a = Arr::from(['a' => 4, 'b' => 8, 'c' => -1, 'd' => -9, 'e' => 2, 'f' => 5, 'g' => 3, 'h' => -4]);
var_dump(
     $a->sort()->all(),
     /*
     [
          'd' => -9,
          'h' => -4,
          'c' => -1,
          'e' =>  2,
          'g' =>  3,
          'a' =>  4,
          'f' =>  5,
          'b' =>  8
     ]
      */
     $a->sort(function($k, $v) {
          if ($k == $v) {
               return 0;
          }

          return $k > $v ? -1 : 1;
     })
     /*
     [
          'b' =>  8,
          'f' =>  5,
          'a' =>  4,
          'g' =>  3,
          'e' =>  2,
          'c' => -1,
          'h' => -4,
          'd' => -9
     ]
      */
 ); 
 ```

### `sortDesc`
```php
public function sortDesc(int $options = SORT_REGULAR): Arr
```

Ordena una matriz de forma decendente

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$options` | `int` | `SORT_REGULAR` | Se utiliza para modificar el tipo de orden usando |


Retorna [`Arr`](Arr)

Ejemplo:
```php
$a = Arr::from(['a' => 4, 'b' => 8, 'c' => -1, 'd' => -9, 'e' => 2, 'f' => 5, 'g' => 3, 'h' => -4]);
var_dump(
     $a->sortDesc()->all()
 ); 
/*
     [
          'b' =>  8,
          'f' =>  5,
          'a' =>  4,
          'g' =>  3,
          'e' =>  2,
          'c' => -1,
          'h' => -4,
          'd' => -9
     ]
 */
 ```

### `sortKeys`
```php
public function sortKeys(int $options = SORT_REGULAR, bool $descending = false): Arr
```

Orderna la matriz por las claves

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$options` | `int` | `SORT_REGULAR` | Se utiliza para modificar el tipo de orden usando |
| `$descending` | `bool` | `false` | Indica si es desendente |


Retorna [`Arr`](Arr)

Ejemplo:
```php
$a = Arr::from(['a' => 4, 'b' => 8, 'c' => -1, 'd' => -9, 'e' => 2, 'f' => 5, 'g' => 3, 'h' => -4]);
var_dump(
     $a->sortKeys()->all()
 ); 
/*
     [
          'a' =>  4
          'b' =>  8
          'c' => -1
          'd' => -9
          'e' =>  2
          'f' =>  5
          'g' =>  3
          'h' => -4
     ]
 */
 ```

### `sortKeysDesc`
```php
public function sortKeysDesc(init $options = SORT_REGULAR): Arr
```

Orderna la matriz por las claves de forma desendente

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$options` | `int` | `SORT_REGULAR` | Se utiliza para modificar el tipo de orden usando |

Retorna [`Arr`](Arr)

Ejemplo:
```php
$a = Arr::from(['a' => 4, 'b' => 8, 'c' => -1, 'd' => -9, 'e' => 2, 'f' => 5, 'g' => 3, 'h' => -4]);
var_dump(
     $a->sortKeysDesc()->all()
 ); 
/*
     [
         'h' => int -4
         'g' => int 3
         'f' => int 5
         'e' => int 2
         'd' => int -9
         'c' => int -1
         'b' => int 8
         'a' => int 4
     ]
 */
 ```
### `sortKeysUsing`
```php
public function sortKeysUsing(callable $callback): Arr
```

Ordene las claves de colección mediante una devolución de llamada.

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$callback` | `callable` |  | La función de comparación |


Retorna [`Arr`](Arr)

Ejemplo:
```php
$ab = Arr::from(["Víctor" => 1, "la Tierra" => 2, "una manzana" => 3, "un plátano" => 4]);

var_dump(
     $ab->sortKeysUsing(function($a, $b){
          $a = preg_replace('@^(un|una|la) @', '', $a);
         $b = preg_replace('@^(un|una|la) @', '', $b);
         return strcasecmp($a, $b);
     })->all()
 ); 
/*
     [
          'una manzana'  => 3,
          'un plátano'   => 4,
          'la Tierra'    => 2,
          'Víctor'       => 1
     ]
 */
 ```
