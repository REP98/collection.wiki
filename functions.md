# Functions
Ademas de las clases se han añadido una serie de funciones que faciliten el uso o acceso de algunas clases.

## Lista de Funciones

### `config`
```php
function config($key, $default = null): mixed
```

Esta función hace uso de la clase [`Config`](Config), es una  alias que permite obtener la configuraciones

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$key` | `mixed` |  | La clave a buscar, soporta la notación de puntos (`.`) |
| `$default` | `mixed` |  | EL valor por defecto en caso de que no exista |

Retorna `mixed`

Ejemplo:

```php
echo config("database.port"); // http://192.168.1.10
 ```

### `config_has`
```php
function config_has(mixed $key): bool
```

Verifica si una clave de configuración existe, hace uso de la Clase [`Config`](Config#exists)

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$key` | `mixed` |  | La clave a buscar |

Retorna `bool`

Ejemplo:

```php
if (config_has("database")) {
     // ... database code
}
 ```

### `slug`
```php
function slug(string $slug, array $options = []): string
```

Genera una `Url` amigable de una cadena de texto, estohace uso de la clase [`Slug`](Slug)

Parámetros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$slug` | `string` |  | La cadena de texto |
| `$options` | `array` | `[]` | Opciones de configuración |

Retorna `string`

Ejemplo:
```php
echo slug("Hello Words");
// Return hello-words
```

### `_log`
```php
function _log(string $level, string $message, array $context = []): Log
```

Almacenamiento de registro, esta función hace uso de la clase [`Log`](Log).

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$level` | `string` |  | Tipo de registro, error, notice, warning entre otros |
| `$message` | `string` |  | El mensaje |
| `$context` | `array` |  | El contexto |

Retorna [`Log`](Log)

Ejemplo:

```php
$a = 1;
if ($a > 1) {
     _log("warning", "$a debe ser menor o igual a 1", ["file" => "index", "line" => 1]);
}
 ```

### `values`
```php
function values($value, ...$args): mixed
```
Devuelve el valor predeterminado del valor dado.

> Esta función fue extraída de [Laravel Helper](https://laravel.com/docs/10.x/helpers#method-value) para ser usada por la clase [`Value`](Value)

Parámetros

| Nombre     | Tipo    | Default | Descripción |
| :--        | :-:     | :--:    | :--         |
| `$value`   | `mixed` |         | El valor    |
| `...$args` | `mixed` |         | Argumentos  |


Retorna `mixed`

Ejemplo:
```php
echo values("MyString");
echo values(function($v){ return $v; }, "myString");
// Ambos retorna MyString
```

### `value`
```php
function value(mixed $value, mixed $default = null): mixed
```

Evalué y establece el valor correcto, esta es una función que hace uso de la clase [`Value`](Value)

Parámetros

| Nombre     | Tipo    | Default | Descripción       |
| :--        | :-:     | :--:    | :--               |
| `$value`   | `mixed` |         | El valor          |
| `$default` | `mixed` |         | Valor por defecto |


Retorna `mixed`

Ejemplo:
```php
echo value("2023"); //Print int 2023
```


## Otros

Si se establece las configuraciónes de los registro en habilitado el archivo de `functions.php` registrara todos los errores de sistema con la clase [`Log`](Log).

```php
use Rep98\Collection\Helpers\Config;

Config::I()->set("logging.enabled", true); // VALOR POR DEFECTO
// Generar un Error
$a;
// Esto se almacenara en un archivo llamado error.log en su ruta de registo o /tmp si no 
// se ha establecido.
```
