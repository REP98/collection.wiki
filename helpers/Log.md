# Log
Registra archivo log en sistema

Esta clase implementa [`monolog/monolog`](https://seldaek.github.io/monolog/) para procesar sus archivos Log y depende de la clase [`Config`](Config) para la configuraciónes, puede ver una lista de ellas en [Opciones de Configuraciones](#opciones-de-configuraciones)

## Métodos

### `getSchema`
```php
public static function getSchema(): Schema
```

Establece el esquema de configuraciones de la clase [`Log`](Log)

Retorna [`\Nette\Schema\Schema`](https://doc.nette.org/schema)

#### Opciones de Configuraciones

| Nombre            | Tipo     | Default                                                                | Descripción                                                  |
| :--               | :--:     | :--:                                                                   | :--                                                          |
| `enabled`         | `bool`   | `true`                                                                 | Especifica si se habilita el registro de Log                 |
| `path`            | `string` |                                                                       `/tmp` | Ruta de ubicación donde se alamacenara los Log (obligatorio) |
| `formated`        | `string` | `[%datetime%] %channel% <%level_name%>: %message% %context% %extra%\n` | Formato para imprimri en los log                             |
| `dateFormated`    | `string` | `"Y-m-d H:i:s"`                                                        | Formato de Fecha                                             |
| `channel`         | `array`  | `["name" => "main", "browser" => true]`                                | Matriz con datos del canal y navegador                       |
| `channel.name`    | `string` | main                                                                   | Nombre del canal de log a usar                               |
| `channel.browser` | `bool`   | `true`                                                                 | Establece si se imprime en la consola del navegador          |

### `getChanel`
```php
public static function getChanel(string $level = 'Debug'): Logger
```

Obtiene el canal y crea la instancia de [`Monolog`](https://seldaek.github.io/monolog/)

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$level` | `string` | Debug | Nivel de Adveretencia, se usa para crear el nombre |

Retorna [`\Monolog\Logger`](https://seldaek.github.io/monolog/)

Ejemplo:

```php
Log::getChanel("erro");
 ```
### Funcione de Estado

[`Log`](Log) posee un conjunto de funciones que nos permite establece el nivel de advertencia.

```php
// Advertencia
public static function warning(string $messager, array $context = []): Logger
// Error
public static function error(string $messager, array $context = []): Logger
// Información
public static function info(string $messager, array $context = []): Logger
// Debug
public static function debug(string $messager, array $context = []): Logger
// Noticia
public static function notice(string $messager, array $context = []): Logger
// Critico
public static function critical(string $messager, array $context = []): Logger
// Alerta
public static function alert(string $messager, array $context = []): Logger
// Emergencia
public static function emergency(string $messager, array $context = []): Logger
```
Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$messager` | `string` |  | El Mensaje |
| `$context` | `array` | `[]` | Contexto |

Retorna [`\Monolog\Logger`](https://seldaek.github.io/monolog/)

```php
Log::error("File not Found",
 ["file"=>"MyFile", "line" => 9]);
 ```
