# Slug
Generar una cadena `Url` validad y amigable
```php
$s = new Slug([
  "delimiter" => "_"
]);
echo $s->generator("Hello Word");
// Return hello_word
```

## Métodos

### `getSchema`
```php
public static function getSchema(): Schema
```

Establece el esquema de configuraciones de la clase [`Slug`](Slug)

Retorna [`\Nette\Schema\Schema`](https://doc.nette.org/schema)

#### Opciones de Configuraciones

| Nombre          | Tipo     | Default | Descripción                                                     |
| :--             | :--:     | :--:    | :--                                                             |
| `delimiter`     | `string` | `-`     | Especifica el separador                                         |
| `limit`         | `int`    | `-1`    | Limite de caracteres                                            |
| `lowercase`     | `bool`   | `true`  | Estable a minúscula el slug generador                           |
| `replacements`  | `array`  | `[]`    | Elementos a reemplazar en el slug `clave/valor`                 |
| `transliterate` | `bool`   | `true`  | Limpia el slug de caracteres de idioma como acentos entre otros |

### `generator`
```php
public function generator(string $str): string
```

Genera el Slug de la cadena dada, puede usar la función [`slug`](functions#slug) para su acceso rápido

Parámetros

| Nombre  | Tipo     | Default | Descripción        |
| :--     | :-:      | :--:    | :--                |
| `$slug` | `string` |         | La cadena de texto |

Retorna `string`

Ejemplo:
```php
echo slug("Hello Words");
// Return hello-words
```
