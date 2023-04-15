# Config
Clase para administrar configuraciones de sus sistemas

> Esta clase hace uso de [`league/config`](https://config.thephpleague.com/) y de [`nette/schema`](https://doc.nette.org/schema).

## Método

### `I`
```php
public static function I(): Config
```

Cargador de Instancia de Configuraciones

Retorna [`Config`](Config)

Ejemplo:

```php
Config::I()->get("database.host");
 ```

### `default`
```php
public static function default(string|array $name, Schema $defaultConfig): Config
```

Establece las configuraciones por defecto a utilizar

Parámetros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$name` | `string|array` |  | Nombre de la Configuraciones |
| `$defaultConfig` | [`Schema`](https://doc.nette.org/schema) |  | Esquema de configuraciones a establecer por defecto |

Retorna [`Config`](Config)

Ejemplo:

```php
Config::default("database", Expect::structure([
     'driver' => Expect::anyOf('mysql', 'postgresql', 'sqlite')->required(),
     'host' => Expect::string()->default('localhost'),
     'port' => Expect::int()->min(1)->max(65535),
     'ssl' => Expect::bool(),
     'database' => Expect::string()->required(),
     'username' => Expect::string()->required(),
     'password' => Expect::string()->nullable(),
]));

echo config("database.host"); // localhost
 ```

### `loadSettingsFromJson`
```php
public static function loadSettingsFromJson(string $file): Config
```

Carga configuraciones desde un archivo `Json`

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$file` | `string` |  | Ruta de archivos `Json` |

Retorna [`Config`](Config)

Ejemplo:

`Setting.json`
```json
{
     "database": {
          "driver": "sqlite",
          "host": "http://192.168.1.10",
          "database": "mydb",
          "username": "user"
     }
}
```
`index.php`
```php
Config::default("database", Expect::structure([
     'driver' => Expect::anyOf('mysql', 'postgresql', 'sqlite')->required(),
     'host' => Expect::string()->default('localhost'),
     'port' => Expect::int()->min(1)->max(65535),
     'ssl' => Expect::bool(),
     'database' => Expect::string()->required(),
     'username' => Expect::string()->required(),
     'password' => Expect::string()->nullable(),
]));

Config::loadSettingsFromJson("Setting.json");

echo config("database.host"); // http://192.168.1.10
 ```

### `loadSettingsFromFile`
```php
public static function loadSettingsFromFile(string $file): Config
```

Carga configuraciones desde un archivo `PHP`

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$file` | `string` |  | Ruta del Archivo `PHP` |

Retorna [`Config`](Config)

Ejemplo:

`Setting.php`
```php
return [
     "database" => [
          "driver" => "sqlite",
          "host" => "http://192.168.1.10",
          "database" => "mydb",
          "username" => "user"
     ]
];
```
`index.php`
```php
Config::default("database", Expect::structure([
     'driver' => Expect::anyOf('mysql', 'postgresql', 'sqlite')->required(),
     'host' => Expect::string()->default('localhost'),
     'port' => Expect::int()->min(1)->max(65535),
     'ssl' => Expect::bool(),
     'database' => Expect::string()->required(),
     'username' => Expect::string()->required(),
     'password' => Expect::string()->nullable(),
]));

Config::loadSettingsFromFile("Setting.php");

echo config("database.host"); // http://192.168.1.10
 ```

### `loadSettingsFromEnv`
```php
public static function loadSettingsFromEnv(string $dir): Config
```

Permite cargar configuraciones desde una archivo de variable de entorno

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$dir` | `string` |  | Ruta de la carpeta del `.env` |

> Podemos definir una constante `ROOT_ENV` con la ruta del `.env`
> antes de llamar los archivos de configuraciones

Retorna [`Config`](Config)

Ejemplo:

`.env`
```env
DRIVER=sqlite
HOST=http://192.168.1.10
DATABASE=mydb
USERNAME=user
```
`index.php`
```php
Config::default("database", Expect::structure([
     'driver' => Expect::anyOf('mysql', 'postgresql', 'sqlite')->required(),
     'host' => Expect::string()->default('localhost'),
     'port' => Expect::int()->min(1)->max(65535),
     'ssl' => Expect::bool(),
     'database' => Expect::string()->required(),
     'username' => Expect::string()->required(),
     'password' => Expect::string()->nullable(),
]));

Config::loadSettingsFromEnv("path/to/folder");

echo config("database.host"); // http://192.168.1.10
 ```

### `get`
```php
public function get(mixed $key, mixed $default = null): mixed
```

Obtiene el valor de la configuración dada. puede usar la función [`config`](functions#config)

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$key` | `mixed` |  | La clave a buscar |
| `$default` | `mixed` |  | El valor a devolver en caso de que no exista |

Retorna `bool`

Ejemplo:

```php
config("logging.enabled", false); // retorna el valor de enabled o false si no esta definida
Config::I()->get("logging.enabled", false); // Igual que la anterior.
 ```

### `set`
```php
public function set(mixed $key, mixed $value): Config
```

Establece una configuración.

Parámetros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$key` | `mixed` |  | La clave |
| `$value` | `mixed` |  | El valor a establecer |

Retorna [`Config`](Config)

Ejemplo:

```php
// Cambiamo la ruta de almacenamiento de registro
Config::I()->set("logging.path", __DIR__.DS."storage");

echo config("logging.path"); // Retorna /path/current/storage;
 ```

### `exists`
```php
public function exists(mixed $key): bool
```

Verifica si una clave de configuración existe. Puede usar el Ayudante [`config_has`](functions#config_has)

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$key` | `mixed` |  | Tipo de registro, error, notice, warning entre otros |

Retorna `bool`

Ejemplo:

```php
if (Config::I()->exists("database")) {
     // ... database code
}
// O
if (config_has("database")) {
     // ... database code
}
 ```

### `setSchema`
```php
public function setSchema(string $key, Schema $schema): Config
```

Permite establecer un esquema de configuraciones

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$key` | `string` |  | El nombre del esquema |
| `$schema` | [`Schema`](https://doc.nette.org/schema) |  | El Esquema de configuraciones |

Retorna [`Config`](Config)

Ejemplo:

Supongamos que tiene una clase de conexión de base de datos, en ella establece un método estático de configuración llamado `getSquema` en donde se establece las configuraciones de conexión.

`DBConnection.php`
```php
declare(strict_types=1);
namespace Rep98\DB;

use Nette\Schema\Expect;
use Nette\Schema\Schema;

class DBConnection {
     public static function getSchema(): Schema
     {
          return Expect::structure([
            'driver' => Expect::anyOf('mysql', 'postgresql', 'sqlite')->required(),
            'host' => Expect::string()->default('localhost'),
            'port' => Expect::int()->min(1)->max(65535),
            'ssl' => Expect::bool(),
            'database' => Expect::string()->required(),
            'username' => Expect::string()->required(),
            'password' => Expect::string()->nullable(),
        ]);
     }
}
```
`index.php`
```php
use Rep98\DB\DBConnection;
// Cambiamo la ruta de almacenamiento de registro
Config::I()->setSchema("database", DBConnection::getSchema());
 ```
Esta método es utilizado por el método [`default`](Config#default)
`index.php`
```php
use Rep98\DB\DBConnection;
// Cambiamo la ruta de almacenamiento de registro
Config::default("database", DBConnection::getSchema());
// OR
Config::default([
     "database" => DBConnection::getSchema()
]);
 ```

## Dinámico
Ademas de los métodos aquí descrito también podemos configurar propiedades de forma dinámica.

Como regle generar en `php` las propiedades no pueden tener puntos, es por ello que al usar el dinamismo usamos piso `_` para identificar las escalas de profundidad.

```php
$c = Config::from([
  "logging" => [
    "path" => __DIR__."/log/"
  ]
]);

// Cambiamos la ruta
$c->logging_path = __DIR__;

echo $c->logging_path; // el valor de __DIR__
echo config("logging.path"); // El valor de __DIR__
```
