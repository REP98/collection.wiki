# Serializable

Serializa una los datos para su almacenamiento

Con esta clase puede preparar sus datos para almacenar en base de datos como tambien puede recovertirlo a su partida original.

Ejemplo: 
```php
$input = [
  "user" => "admin@rep98.com",
  "password" => Hash::encrypt("12345"),
  "alias" => "Rep98"
];

// Insertamos en nuesta DB la matriz.
$db->insert("username", Serializable::serialize($input));
```

## Metodos

### `serialize`
```php
public static function serialize(mixed $value): string
```

Genera una representación apta para el almacenamiento de un valor

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$value` | `mixed` |  | El valor a ser serializado |

Retorna `string`

Ejemplo:

```php
echo Serializable::serialize(["user" => "Name"]);
// 'a:1:{s:4:"user";s:4:"Name";}'
 ```

### `unserialize`
```php
public static function unserialize(string $str, ?array $options = null): mixed
```

Crea un valor PHP a partir de una representación almacenada

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$str` | `string` |  | El string serializado. |
| `$options` | `?array` |  | Cualquier opción para `unserialize()`, dada como un array asociativo. |

Retorna `mixed`

Ejemplo:

```php
$s = Serializable::unserialize('a:1:{s:4:"user";s:4:"Name";}')
var_dump( $s );
// imprime ["user" => "Name"]
 ```

### `valid`
```php
public static function valid(string $data, bool $strict = true): bool
```

Comprueba el valor para saber si se serializó.

> Esta función es una copia modificada de [is_serialized Wordpress](https://developer.wordpress.org/reference/functions/is_serialized/), las modificaciones realizadas solo fueron para adaptarlo a la clase.

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$data` | `string` |  | Valor para verificar si se serializó. |
| `$strict` | `bool` | `true` | Se utiliza para estricto con el final de la cadena. |

Retorna `bool`

Ejemplo:

```php
var_dump(
     Serializable::valid('a:1:{s:4:"user";s:4:"Name";}') // true,
);
 ```
