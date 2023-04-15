# Str
Manejador de elementos de texto basado en Laravel.
Esta clase depende de [`voku\helper\ASCII`](https://github.com/voku/portable-ascii), [`Arr`](Arr), [`Json`](Json) y [`Pluralizer`](Pluralizer)

## Constantes
Esta clase posee un grupo de contantes que permite en algunas funciones identificar el tipo devalor esperado a ser devuelto por la función.

+ `ORIGIN_CASE`: Indica si el valor devuelto es identeico al original su valor es `-1`
+ `SNAKE_LOWER_CASE`: Indica si la función `snake` retona el valor en minúscula, valor es `10`.
+ `SNAKE_UPPER_CASE`: Indica si la función `snake` retorna un valor en mayúsculas, el valor es `20`.
+ `SNAKE_CAPITAL_CASE`: Indica si la función `snake` retorna un valor con los primero caracteres en mayúsculas, el valor es `30`.
+ `LOWER_CASE`: Indica a las funciones que deben retornar un valor en minúscula, valor es `100`.
+ `UPPER_CASE`: Indica a las funciones que deben retornar un valor en mayúsculas, valor es `200`.

```php
use Rep98\Collection\Helpers\Str;
echo Str::reverse("Lorem Ipsum DOLOR sit amet", Str::LOWER_CASE);
// Print tema tis rolod muspi merol
echo Str::snake("Lorem ipsum dolor", "_", Str::SNAKE_CAPITAL_CASE);
// Print Lorem_Ipsum_Dolor
```

## Métodos

### `afterOf`
```php
public static function afterOf(string $haystack, string $needle): string
```

Obtiene el valor del contenido antes del texto dado.

Parámetros

| Nombre      | Tipo     | Default | Descripción       |
| :--         | :-:      | :--:    | :--               |
| `$haystack` | `string` |         | La cadena         |
| `$needle`   | `string` |         | EL valor a buscar |

Retorna `string`

Ejemplo:
```php
echo Str::afterOf("This is my name", "my ");
// print name
```

### `ascii`
```php
public static function ascii(string $value, string $lang = "es"): string
```

Transforma la cadena en sus caracteres `ASCII` según el idioma dado

Parámetros

| Nombre   | Tipo     | Default | Descripción |
| :--      | :-:      | :--:    | :--         |
| `$value` | `string` |         | La cadena   |
| `$lang`  | `string` | `es`    | EL idioma   |

Retorna `string`

Ejemplo:
```php
echo Str::ascii('�Düsseldorf�', 'en');
// print Dusseldorf
```

### `beforeOf`
```php
public static function beforeOf(string $haystack, string $needle, ?string $encoding = null): string
```

Obtiene el valor del contenido después del texto dado

Parámetros

| Nombre      | Tipo      | Default | Descripción       |
| :--         | :-:       | :--:    | :--               |
| `$haystack` | `string`  |         | La cadena         |
| `$needle`   | `string`  |         | El valor a buscar |
| `$encoding` | `?string` | `null`  | Codificación      |

Retorna `string`

Ejemplo:
```php
echo Str::beforeOf("This is my name", " my");
// print This is
```

### `between`
```php
public static function between(string $haystack, string $from, string $to, ?string $encoding = null): string|false
```

Extrae una parte de la cadena dada por dos cadenas de búsqueda

Parámetros

| Nombre      | Tipo      | Default | Descripción        |
| :--         | :-:       | :--:    | :--                |
| `$haystack` | `string`  |         | La cadena          |
| `$from`     | `string`  |         | Inicio de búsqueda |
| `$to`       | `string`  |         | Fin de búsqueda    |
| `$encoding` | `?string` | `null`  | Codificación       |

Retorna `string|false`

Ejemplo:
```php
$name = Str::between("This is my name Robert, and you?", "name ", ", and");
echo $name;
// print Robert
```

### `camel`
```php
public static function camel(string $value, int $mode = Str::LOWER_CASE): string
```

Convierte el texto a camelCase

Permite 3 modos o estilos para retornar el formato, puede ser:
+ *CamelCase* Modo `Str::UPPER_CASE`
+ *camelCase* Modo `Str::LOWER_CASE`

Parámetros

| Nombre   | Tipo     | Default         | Descripción                      |
| :--      | :-:      | :--:            | :--                              |
| `$value` | `string` |                 | La cadena                        |
| `$mode`  | `int`    | Str::LOWER_CASE | El estilo de camelCase a obtener |

Retorna `string`

Ejemplo:
```php
echo Str::camel("Lorem ipsum"); //loremIpsum
echo Str::camel("lorem ipsum", Str::UPPER_CASE); // LoremIpsum
```

### `capitalize`
```php
public static function capitalize(string $value, string $encoding = "UTF-8"): string
```

Convierte en Mayúscula la primera letra del texto

Parámetros

| Nombre      | Tipo     | Default | Descripción     |
| :--         | :-:      | :--:    | :--             |
| `$value`    | `string` |         | La cadena       |
| `$encoding` | `string` | `UTF-8` | La codificación |

Retorna `string`

Ejemplo:
```php
echo Str::capitalize("lorem ipsum dolor"); 
// print Lorem Ipsum Dolor
```

### `chr`
```php
public static function chr(int $codepoint, ?string $encoding = null): string|false
```

Retorna el carácter unicode dada

Parámetros

| Nombre       | Tipo      | Default | Descripción     |
| :--          | :-:       | :--:    | :--             |
| `$codepoint` | `int`     |         | El código       |
| `$encoding`  | `?string` |         | La codificación |

Retorna `string|false`

Ejemplo:
```php
echo Str::chr(64); 
// print @
```

### `contains`
```php
public static function contains(string $haystack, string $needle, bool $ignoreCase = false): bool
```

Retorna el carácter unicode dada

Parámetros

| Nombre        | Tipo     | Default | Descripción                           |
| :--           | :-:      | :--:    | :--                                   |
| `$haystack`   | `string` |         | La cadena                             |
| `$needle`     | `string` |         | El valor a buscar                     |
| `$ignoreCase` | `bool`   | `false` | Indica si ignora mayúscula/minúsculas |


Retorna `bool`

Ejemplo:
```php
$txt = "Lorem ipsum dolor sit amet";
if (Str::contains($txt, "dolor")) {
     // dolor exist in $txt
}
```

### `convertCase`
```php
public static function convertCase(string $value, int $mode = MB_CASE_TITLE, string $encoding = 'UTF-8'): string
```

Realiza una conversión a mayúsculas/minúsculas de una cadena

Parámetros

| Nombre      | Tipo     | Default       | Descripción               |
| :--         | :-:      | :--:          | :--                       |
| `$value`    | `string` |               | La cadena                 |
| `$mode`     | `int`    | MB_CASE_TITLE | El modo de transformación |
| `$encoding` | `string` | `UTF-8`       | La codificación           |

Para conocer los modos visite [`mb_convert_case`](https://www.php.net/manual/en/function.mb-convert-case.html)

Retorna `string`

Ejemplo:
```php
echo Str::convertCase("Lorem ipsum dolor sit amet");
// print "Lorem Ipsum Dolor Sit Amet"
```

### `endsWith`
```php
public static function endsWith(string $haystack, string $needle): bool
```

Verifica si la cadena termina en un valor dado

Parámetros

| Nombre      | Tipo     | Default | Descripción       |
| :--         | :-:      | :--:    | :--               |
| `$haystack` | `string` |         | La cadena         |
| `$needle`   | `string` |         | El valor a buscar |


Retorna `bool`

Ejemplo:
```php
$path = "path/to/folder/";
$path2 = "public";
if (Str::endsWith($path, "/")) {
     $path .= $path2;
} else {
     $path .= "/".$path2;
}
```

### `explode`
```php
public static function explode(string $separator, string $value): array
```

Dividir una cadena por una cadena

Parámetros

| Nombre       | Tipo     | Default | Descripción           |
| :--          | :-:      | :--:    | :--                   |
| `$separator` | `string` |         | La cadena límite      |
| `$value`     | `string` |         | La cadena de entrada. |

Retorna `array`

Ejemplo:
```php
var_dump( Str::explode("/", "public/folder/") );
/*
array (size=3)
  0 => string 'public' (length=6)
  1 => string 'folder' (length=6)
  2 => string '' (length=0)
 */
```

### `isAscii`
```php
public static function isAscii(string $char): bool
```

Verifica si la cadena dada es un `Ascii` Valido

Parámetros

| Nombre  | Tipo     | Default | Descripción |
| :--     | :-:      | :--:    | :--         |
| `$char` | `string` |         | La cadena   |

Retorna `bool`

Ejemplo:
```php
Str::isAscii("ú") // False
```

### `isJson`
```php
public static function isJson(string $string): bool
```

Verifica si la cadena dada es un `Json`

Alias [`Json::valid`](Json#valid)

### `lcfirst`
```php
public static function lcfirst(string $string): string
```

Convierte el primer carácter de una cadena en minúscula

Parámetros

| Nombre    | Tipo     | Default | Descripción |
| :--       | :-:      | :--:    | :--         |
| `$string` | `string` |         | La cadena   |

Retorna `string`

Ejemplo:
```php
echo Str::lcfirst("This is Str Class");
// print this is Str Class
```

### `length`
```php
public static function length(string $value, ?string $encoding = null): int
```

Obtiene la longitud de una cadena de caracteres

Parámetros

| Nombre      | Tipo      | Default | Descripción               |
| :--         | :-:       | :--:    | :--                       |
| `$value`    | `string`  |         | La cadena                 |
| `$encoding` | `?string` | `NULL`  | Codificación de la cadena |

Retorna `int`

Ejemplo:
```php
echo Str::length("This is Str Class");
// print 17
```

### `lower`
```php
public static function lower(string $value, string $encoding = 'UTF-8'): string
```

Convierte una cadena a minúsculas.

Parámetros

| Nombre      | Tipo     | Default | Descripción               |
| :--         | :-:      | :--:    | :--                       |
| `$value`    | `string` |         | La cadena                 |
| `$encoding` | `string` | `UTF-8` | Codificación de la cadena |

Retorna `string`

Ejemplo:
```php
echo Str::lower("My Name is ROBERT");
// print my name is robert
```

### `mask`
```php
public static function mask(
        string $string, 
        string $char = "*", 
        int $index = 2, 
        int $length = -1, 
        string $encoding = "UTF-8"): string
```

Mascara de caracteres para la cadena dada

Parámetros

| Nombre      | Tipo     | Default | Descripción                    |
| :--         | :-:      | :--:    | :--                            |
| `$string`   | `string` |         | La cadena                      |
| `$char`     | `string` | `*`     | El carácter con el cual cubrir |
| `$index`    | `int`    | 2       | La posición inicial            |
| `$length`   | `int`    | -1      | El Tamaño de la mascara        |
| `$encoding` | `string` | `UTF-8` | Codificación de la cadena      |

Retorna `string`

Ejemplo:
```php
echo Str::mask("delfinmundo@gmail.com", "*", 2, 15);
// print "de***************.com"
```

### `ord`
```php
public static function ord(string $value, ?string $encoding = 'UTF-8'): int|false
```

Obtiene el código de una carácter

Parámetros

| Nombre      | Tipo     | Default | Descripción               |
| :--         | :-:      | :--:    | :--                       |
| `$value`    | `string` |         | El carácter               |
| `$encoding` | `string` | `UTF-8` | Codificación de la cadena |

Retorna `int|false`

Ejemplo:
```php
echo Str::ord("@");
// print 64
```

### `pad`
```php
public static function pad(
        string $string,
        int $length = 1,
        string $pad_string = " ",
        int $pad_type = STR_PAD_BOTH
    ): string
```

Rellena una cadena

Parámetros

| Nombre        | Tipo     | Default        | Descripción                                |
| :--           | :-:      | :--:           | :--                                        |
| `$string`     | `string` |                | La cadena                                  |
| `$length`     | `int`    | `1`            | El Tamaño de nueva cadena                  |
| `$pad_string` | `string` | `" "`          | El valor con el cual rellenar              |
| `$pad_type`   | `int`    | `STR_PAD_BOTH` | Una contante que indica el modo de llenado |

Retorna `string`

Ejemplo:
```php
echo Str::pad("DIR", 7, "__"); // Print __DIR__
echo Str::pad("DIR", 7, "__", STR_PAD_RIGHT); // Print DIR____
echo Str::pad("DIR", 7, "__", STR_PAD_LEFT); // Print ____DIR
```

### `plural`
```php
public static function plural(string $value, $count = 2): string
```

Obtiene el plural de la palabra.

Parámetros

| Nombre   | Tipo     | Default | Descripción |
| :--      | :-:      | :--:    | :--         |
| `$value` | `string` |         | La cadena   |
| `$count` | `int`    | `1`     | Cantidad    |

Retorna `string`

Ejemplo:
```php
echo Str::plural("header"); // Print headers
```

### `remove`
```php
public static function remove(
        string|array $search, 
        string $string,
        bool $insensitive = true
    ): string
```

Remueve parte de una cadena

Parámetros

| Nombre         | Tipo           | Default | Descripción                                     |
| :--            | :-:            | :--:    | :--                                             |
| `$search`      | `string\|array` |         | Las palabras a borrar                           |
| `$string`      | `string`       |         | La cadena                                       |
| `$insensitive` | `bool`         | `true`  | Indica si es sensible a mayúsculas o minúsculas |



Retorna `string`

Ejemplo:
```php
echo Str::remove("dolor", "Lorem ipsum dolor sit amet");
// print "Lorem ipsum sit amet"
```

### `repeat`
```php
public static function repeat(string $string, int $count = 2): string
```

Repite la cadena tantas veces indique

Parámetros

| Nombre    | Tipo     | Default | Descripción                    |
| :--       | :-:      | :--:    | :--                            |
| `$string` | `string` |         | La cadena                      |
| `$count`  | `int`    | `2`     | La cantidad de veces a repetir |

Retorna `string`

Ejemplo:
```php
echo Str::repeat("=", 15);
// print "==============="
```

### `replace`
```php
public static function replace(array|string $search,  array|string $replace, string|array $subject, bool $insensitive = false): string|array
```

Repite la cadena tantas veces indique

Parámetros

| Nombre         | Tipo           | Default | Descripción                    |
| :--            | :-:            | :--:    | :--                            |
| `$search`      | `array\|string` |         | El valor a buscar para reemplazar  |
| `$replace`     | `array\|string` |         | El valor por el cual reemplazar |
| `$subject`     | `array\|string` |         | La cadena |
| `$insensitive` | `bool`         | `false` | Indica si debe ser sensible a mayúsculas y minúsculas |

Retorna `string|array`

Ejemplo:
```php
echo Str::replace("{name}", "Robert", "My name is {name}");
// print My name is Robert
```

### `reverse`
```php
public static function reverse(string $string, int $mode = Str::ORIGIN_CASE): string
```

Revierte la cadena, además admite 3 modos de devolución del texto obtenido basado en contantes

El parámetro $mode puede ser:
`Str::ORIGIN_CASE`, `Str::LOWER_CASE` y `Str::UPPER_CASE`

Parámetros

| Nombre    | Tipo     | Default            | Descripción         |
| :--       | :-:      | :--:               | :--                 |
| `$string` | `string` |                    | La cadena           |
| `$mode`   | `int`    | `Str::ORIGIN_CASE` | El valor resultante |

Retorna `string`

Ejemplo:
```php
echo Str::reverse("Lorem ipsum dolor sit amet");
// print tema tis rolod muspi meroL
echo Str::reverse("Arepera", Str::LOWER_CASE);
// arepera
```

### `shuffle`
```php
public static function shuffle(string $string, ?int $seed = null): string
```

Alegoriza una cadena

Parámetros

| Nombre    | Tipo     | Default | Descripción |
| :--       | :-:      | :--:    | :--         |
| `$string` | `string` |         | La cadena   |
| `$seed`   | `int`    | `NULL`  | La Semilla  |

Retorna `string`

Ejemplo:
```php
echo Str::shuffle("Murcielago", 1500 );
// print Mgiacroule
```

### `slug`
```php
public static function slug(string $value): string
```

Genera una URI valida

Alias [`slug`](functions#slug)

### `snake`
```php
public static function snake(string $string, string $delimiter = "_", int $mode = Str::SNAKE_LOWER_CASE): string
```

La función `snake` separa las palabras basado por su delimitador, comúnmente por un guión bajo (`_`)

Parámetros

| Nombre       | Tipo     | Default                 | Descripción                             |
| :--          | :-:      | :--:                    | :--                                     |
| `$value`     | `string` |                         | La cadena                               |
| `$delimiter` | `string` | `_`                     | El delimitador                          |
| `$mode`      | `int`    | `Str::SNAKE_LOWER_CASE` | El modo screaming snake case a devolver |

Retorna `string`

Ejemplo:
```php
echo Str::snake("Lorem ipsum dolor", "_");
// print lorem_ipsum_dolor
```

### `split`
```php
public static function split(string $string, string $pattern, int $limit = -1): array
```

Separa una cadena.

Parámetros

| Nombre     | Tipo     | Default | Descripción                 |
| :--        | :-:      | :--:    | :--                         |
| `$string`  | `string` |         | La cadena                   |
| `$pattern` | `string` |         | El patrón para separar      |
| `$limit`   | `int`    | `-1`    | La limitación de separación |

Retorna `array`

Ejemplo:
```php
echo Str::split("Lorem Ipsum", "\s")[0];
// print Lorem
```

### `startsWith`
```php
public static function startsWith(string $haystack, string $needle): bool
```

Determina si una cadena inicia por el valor dado

Parámetros

| Nombre      | Tipo     | Default | Descripción       |
| :--         | :-:      | :--:    | :--               |
| `$haystack` | `string` |         | La cadena         |
| `$needle`   | `string` |         | El valor a buscar |

Retorna `bool`

Ejemplo:
```php
$lorem = "Lorem ipsum dolor sit amet";
if (Str::startsWith($lorem, "Lorem")) {
     // La cadena empieza por Lorem
}
```

### `stripos`
```php
public static function stripos(string $haystack, string $needle, int $offset = 0, ?string $encoding = null): int|false
```

Encuentra la primera aparición de un valor dado

Parámetros

| Nombre      | Tipo      | Default | Descripción         |
| :--         | :-:       | :--:    | :--                 |
| `$haystack` | `string`  |         | La cadena           |
| `$needle`   | `string`  |         | El valor a buscar   |
| `$offset`   | `int`     | `0`     | La posición inicial |
| `$encoding` | `?string` | `null`  | La Codificación     |

Retorna `int|false`

Ejemplo:
```php
echo Str::stripos("This is my library", "is"); // return 2
echo Str::stripos("This is my library", "is", 4); // return 5
```

### `subCount`
```php
public static function subCount(string|array $haystack, string $needle): int
```

Cuenta la cantidad de veces que un texto se encuentra dentro de la cadena

Parámetros

| Nombre      | Tipo           | Default | Descripción         |
| :--         | :-:            | :--:    | :--                 |
| `$haystack` | `string\|array` |         | La cadena           |
| `$needle`   | `string`       |         | El valor a buscar   |

Retorna `int`

Ejemplo:
```php
$text = "Lorem ipsum dolor sit amet consectetur adipiscing elit";
echo Str::subCount($text, "it"); // return 2
```

### `substr`
```php
public static function substr(string $string, int $start = 0, ?int $length = null, ?string $encoding = 'UTF-8'): string
```

Obtiene partes de una cadena

Parámetros

| Nombre      | Tipo      | Default | Descripción     |
| :--         | :-:       | :--:    | :--             |
| `$string`   | `string`  |         | La cadena       |
| `$start`    | `int`     | `0`     | El inicio       |
| `$length`   | `?int`    | `null`  | El tamaño       |
| `$encoding` | `?string` | `UTF-8` | La codificación |

Retorna `string`

Ejemplo:
```php
$text = "Lorem ipsum dolor sit amet consectetur adipiscing elit";
Str::substr($text, 6, 5);
// Imprime ipsum
```

### `substrReplace`
```php
public static function substrReplace(
        array|string $string, 
        array|string $replace, 
        array|int $offset, 
        array|int|null $length = null
    ): string|array
```

Reemplaza y recorta una cadena

Parámetros

| Nombre     | Tipo             | Default | Descripción     |
| :--        | :-:              | :--:    | :--             |
| `$string`  | `array\|string`   |         | La cadena       |
| `$replace` | `array\|string`   | `0`     | El inicio       |
| `$offset`  | `array\|int`      | `null`  | El tamaño       |
| `$length`  | `array\|int\|null` | `null`  | La codificación |

Retorna `string|array`

Ejemplo:
```php
echo Str::substrReplace("1300", ":", 2, 0); // 13:00
```

### `strtr`
```php
public static function strtr(string $string, array $replace_pairs): string
```

Reemplaza partes de una cadena

Parámetros

| Nombre           | Tipo     | Default | Descripción                |
| :--              | :-:      | :--:    | :--                        |
| `$string`        | `string` |         | La cadena                  |
| `$replace_pairs` | `array`  |         | Las partes para reemplazar |

Retorna `string`

Ejemplo:
```php
echo Str::strtr("Lorem ipsum dolor", ["dolor" => "maria"]);
// print Lorem ipsum maria
```

### `transliterate`
```php
public static function transliterate(string $values): string
```

Traduce las cadenas dada

Parámetros

| Nombre    | Tipo     | Default | Descripción |
| :--       | :-:      | :--:    | :--         |
| `$values` | `string` |         | La cadena   |

Retorna `string`

Ejemplo:
```php
echo Str::transliterate("Привет, мир");
// print Privet, mir
```

### `truncated`
```php
public static function truncated(
     string $value, 
     int $width = 100, 
     string $trimMarker = "...", 
     ?string $encoding = null
): string
```

Limita la cadena al ancho especificado

Parámetros

| Nombre        | Tipo      | Default | Descripción       |
| :--           | :-:       | :--:    | :--               |
| `$value`      | `string`  |         | La cadena         |
| `$width`      | `int`     | `100`   | El ancho          |
| `$trimMarker` | `string`  | `...`   | El texto al final |
| `$encoding`   | `?string` | `null`  | La codificación   |

Retorna `string`

Ejemplo:
```php
$text = "Lorem ipsum dolor sit amet, consectetur adipiscing elit";
echo Str::truncated($text, 29);
// print Lorem ipsum dolor sit amet...
```

### `ucfirst`
```php
public static function ucfirst(string $value): string
```

Coloca el primer carácter en mayúscula

Parámetros

| Nombre   | Tipo     | Default | Descripción |
| :--      | :-:      | :--:    | :--         |
| `$value` | `string` |         | La cadena   |

Retorna `string`

Ejemplo:
```php
$text = "lorem ipsum dolor";
echo Str::ucfirst($text);
// print Lorem ipsum dolor
```

### `ucwords`
```php
public static function ucwords(string $value, string $delimiter = " \t\r\n\f\v"): string
```

Coloca en mayúscula las iniciles de palabras de una cadena

Parámetros

| Nombre       | Tipo     | Default       | Descripción    |
| :--          | :-:      | :--:          | :--            |
| `$value`     | `string` |               | La cadena      |
| `$delimiter` | `string` | ` \t\r\n\f\v` | El delimitador |

Retorna `string`

Ejemplo:
```php
echo Str::ucwords("hello world!");
// print Hello World!
echo Str::ucwords("hello|world!", "|"); 
// print Hello|World!
```

### `unaccent`
```php
public static function unaccent(string $value): string
```

Elimina los acentos y tildes de la cadena

Parámetros

| Nombre   | Tipo     | Default | Descripción |
| :--      | :-:      | :--:    | :--         |
| `$value` | `string` |         | La cadena   |

Retorna `string`

Ejemplo:
```php
echo Str::unaccent("año");
// print ano
```

### `uncamel`
```php
public static function uncamel(string $value, string $delimiters = "_", bool $lower = false): string
```

Regresa una cadena CamelCase a su estado original

Parámetros

| Nombre        | Tipo     | Default | Descripción                      |
| :--           | :-:      | :--:    | :--                              |
| `$value`      | `string` |         | La cadena                        |
| `$delimiters` | `string` | `_`     | Delimitadores                    |
| `$lower`      | `bool`   | `false` | Indica si debe ser en minúsculas |

Retorna `string`

Ejemplo:
```php
echo Str::uncamel("helloWord", " ");
// print hello Word
```

### `upper`
```php
public static function upper(string $value, string $encoding = "UTF-8"): string
```

Transforma en mayúscula una cadena

Parámetros

| Nombre      | Tipo     | Default | Descripción     |
| :--         | :-:      | :--:    | :--             |
| `$value`    | `string` |         | La cadena       |
| `$encoding` | `string` | `UTF-8` | La codificación |


Retorna `string`

Ejemplo:
```php
echo Str::upper("my name is robert");
// print "MY NAME IS ROBERT"
```

### `wordCount`
```php
public static function wordCount(string $string, ?string $characters = null): array|int
```

Cuenta la cantidad de palabras que hay en una cadena

Parámetros

| Nombre        | Tipo      | Default | Descripción                                                       |
| :--           | :-:       | :--:    | :--                                                               |
| `$string`     | `string`  |         | La cadena                                                         |
| `$characters` | `?string` | `null`  | Lista adicional de caracteres, para tomar en cuenta como palabras |

Retorna `array|int`

Ejemplo:
```php
echo Str::wordCount("my name is robert");
// print 4
```

### `wordTruncate`
```php
public static function wordTruncate(string $string, int $words= 100, string $end = "..." ): string
```

Limita una cadena por sus palabras

Parámetros

| Nombre    | Tipo     | Default | Descripción             |
| :--       | :-:      | :--:    | :--                     |
| `$string` | `string` |         | La cadena               |
| `$words`  | `int`    | `100`   | La cantidad de Palabras |
| `$end`    | `string` | `...`   | Fin de la cadena nueva  |


Retorna `string`

Ejemplo:
```php
echo Str::wordTruncate("my name is robert", 10);
// print my name is...
```

### `wordWrap`
```php
 public static function wordWrap(
        string $string,
        int $width = 75,
        string $break = "\n",
        bool $cut_long_words = false
    ): string
```

Recorta palabras y separa en linea

Parámetros

| Nombre            | Tipo     | Default | Descripción                        |
| :--               | :-:      | :--:    | :--                                |
| `$string`         | `string` |         | La cadena                          |
| `$width`          | `int`    | `75`    | El ancho                           |
| `$break`          | `string` | `\n`    | El separador                       |
| `$cut_long_words` | `bool`   | `false` | Indica si se corta palabras largas |

Retorna `string`

Ejemplo:
```php
echo Str::wordWrap("Recorta palabras y separa en linea", 10, "<br>");
// print "Recorta<br>palabras y<br>separa en<br>linea"
```

