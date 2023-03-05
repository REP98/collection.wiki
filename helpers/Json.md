# Json

Manipulador de Elementos `JSON`

Con esta clase podra manejar cualquier matriz como un `Json`, codificar, descodificar, seriaizar entre otras.

Ejemplo:
```php
use Rep98\Collection\Helpers\Json;

$input = ["path" => "path/to/data/file.json"];
$json = Json::encode($input);
if (Json::valid($json)) {
    Json::header();
    echo $json;
}
```

## Metodos

### `write`
```php
public static function write(mixed $data, string $filename): int
```

Escribe un Archivo Json

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$data` | `mixed` | | Los datos |
| `$filename` | `string` | | Nombre y ruta del archivo |

Retorna `int`

Ejemplo:

```php
Json::write(["user" => "rep98"], "path/to/folder/myjson.json");
 ```

### `loadPath`
```php
public static function loadPath(string $file): array
```

Carga un `Json` desde un archivo

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$file` | `string` |  | Ruta del `Json` |


Retorna `array`

> Genera una excepción del tipo `FileNotFound` si el archivo dado no existe.

Ejemplo:

mi archivo `debug.json`
```json
{
    "test": "case",
    "php" : "unit",
    "rep" : 98,
    "has" : true
}
```

Mi script `PHP`

```php
$j = Json::loadPath(PATH_FILE."debug.json");
var_dump($j);
/**
 * Return
 * [
 *   "test" => "case",
 *   "php" => "unit",
 *   "rep" => 98,
 *   "has" => true
 * ]
 */
 ```

### `encode`
```php
public static function encode($value, int $flags = 0, int $depth = 512): string|false
```

Codifica una matriz en un `Json` valido

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$value` | `mixed` |  | El valor a ser codificado |
| `$flags` | `int` | 0  | Máscara de bits |
| `$depth` | `int` | 512  | Establece la profundidad máxima |

Retorna `string|false`

> Genera una excepción del tipo `JsonError` si ha ocurrido un error.

Ejemplo:
```php
var_dump(
 Json::encode(["username" => "rep98"])
);
/**
 * Return '{"username":"rep98"}'
 */
 ```

### `decode`
```php
public static function decode(
     string $json,
     ?bool $associative = true,
     int $depth = 512,
     int $flags = 0
): mixed
```

Decodifica una cadena de `JSON`

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$json` | `string` |  | La cadena de `json` a decodificar. |
| `$associative` | `bool|null` | `true`  | Cuando es true, los objectos `JSON` devueltos serán convertidos a un `array` asociativo |
| `$depth` | `int` | 512 | Establece la profundidad máxima |
| `$flags` | `int` | 0 | Máscara de bit |

Retorna `array|null`

> Genera una excepción del tipo `JsonError` si ha ocurrido un error.

Ejemplo:

```php
var_dump(
 Json::decode('{"username":"rep98"}')
);
/**
 * Return
 * array
 * [
 *   "username" => "rep98"
 * ]
 */
 ```

### `serialize`
```php
public static function serialize(string $json): mixed
```

Serializa un `Json`

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$json` | `string` |  | La cadena de `json` a decodificar. |

Retorna `mixed`

Ejemplo:

```php
echo Json::serialize('{"username":"rep98"}');
// 's:20:"{"username":"rep98"}";'
 ```

### `unserialize`
```php
public static function unserialize(string $str): string
```

Crea un `Json` de un `Json` Serializado

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$str` | `string` |  | La cadena serializada |

Retorna `string`

Ejemplo:
```php
echo Json::unserialize('s:20:"{"username":"rep98"}";');
// '{"username":"rep98"}'
 ```
> Tanto la Función `serialize` como la función `unserialize` hacen uso de la clase [`Serializable`](helpers/Serializable) las cuales generan un error typo `SerializeError` si los datos a codificar o decodificar son erroneos.

### `error`
```php
public static function error(bool $onlyMsg = false)
```

Retorna el ultimo error generado, las funciones `encode` y `decode` hacen uso de esta función y en caso de error generar una excepción.

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$onlyMsg` | `bool` | `false` | Indica si solo muestra el mensaje o generar un error |

La clase `Json` posee la propiedad publica `$returnMessage` el cual puede usar para establecer el valor del atributo `$onlyMsg` cuando se usa las funciones `Json::encode` y `Json::decode`.

Retorna `array|false`

Ejemplo:

```php
Json::decode('{ bar: "baz", }');
// lanza una Excepción `JsonError` con el mensaje "Sintax Error"
Json::$returnMessage = true; // Establecemos el parametro $onlyMsg a true
var_dump(Json::decode('{ bar: "baz", }'));
// Retorna una matriz con el mensaje de error
// [4 => 'Syntax error']
 ```

### `collection`
```php
public static function collection(string $json): Arr
```

Transforma una cadena `json` un una matriz dominanda por la clase [`Arr`](helpers/Arr)

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$json` | `string` |  | La cadena `json` a convertir en matriz |

Retorna [`Arr`](helpers/Arr)

Ejemplo:

```php
$j = Json::collection('{"username":"rep98"}');
// Ahora $j es tiene la instancia Arr
echo $j->username; // rep98
 ```

### `valid`
```php
public static function valid($json): bool
```

Verifica si la cadena dada es un `Json`

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$json` | `mixed` |  | la cadena a validar |

Retorna `bool`

Ejemplo:

```php
$j = Json::valid('{"username":"rep98"}'); // true
 ```

### `object`
```php
public static function object(string $json): Json
```

Permite usar la clase `Json` como matriz de datos dinámicos para nuestra cadena Json

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$json` | `string` |  | La cadena a utilizar |


Retorna [`Json`](helpers/Json)

Ejemplo:

```php
$o = Json::object('{}');
$o->username = "rep98";
echo $o->username; // rep98
 ```

### `getOrigin`
```php
public function getOrigin(): string
```

Retorna la cadena original pasada como argumento en [`Json::object`](Json#object)

Retorna `string`

Ejemplo:

```php
$o = Json::object('{}');
$o->username = "rep98";
echo $o->username; // rep98
echo $o->getOrigin(); // {}
 ```

### `getData`
```php
public function getData(): array
```

Retorna el `Json` como un `array`

Retorna `array`

Ejemplo:
```php
$o = Json::object('{}');
$o->username = "rep98";
echo $o->username; // rep98
echo $o->getData(); // ["username" => "rep98"]
 ```

### `header`
```php
public static function header(bool $remove = false)
```

Establece las cabeceras principales

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$remove` | `bool` | `false` |  Indica si remueve las cabeceras anteriores |

Ejemplo:

```php
Json::header();
echo Json::encode(["user" => "rep98"]);
 ```

### `response`
```php
public static function response(mixed $data)
```

Respuesa Http del Json

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$data` | `mixed` | | Los datos |

Ejemplo:

```php
Json::header();
Json::response(["user" => "rep98"]);
 ```
