# Md

Con esta Clase podemos manejar los markdown de forma simple y rapida.

Ejemplo:
```php
use Rep98\Collection\Helpers\Md;

$pathFilesMd = "path/to/filesmd/"
echo Md::load($pathFilesMd."file.md");
// Esto imprimira un el contenido del 
// archivo MD en formato html
```

> Esta clase hace uso de [`League\CommonMark`](https://commonmark.thephpleague.com/)

## Metodos

### `render`
```php
public static function render(string $text, array $options = []): string
```

Renderiza un texto markdown a `Html`

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$text` | `string` |  | El texto markdown. |
| `$options` | `array` | `[]` | Opciones del Environment |


Retorna `string`

Ejemplo:

```php
echo Md::render("# Hello Word");
// <h1>Hello Word</h1>\n
 ```

### `inline`
```php
public static function inline(string $text, array $options = []): string
```

Imprime un bloque de codigo Markdown en `Html`, esto no incluye los encabezados.

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$text` | `string` |  | El texto markdown. |
| `$options` | `array` | `[]` | Opciones del Environment |


Retorna `string`

Ejemplo:

```php
echo Md::inline("**My Strong text**");
// <strong>My Strong text</strong>
 ```

### `load`
```php
public static function load(string $file, array $options = []): string
```

Carga un archivo Markdown e imprime un `Html`

Párametros

|  Nombre  |  Tipo  |  Default  | Descripción |
| :-- | :-: | :--: | :-- |
| `$file` | `string` |  |  Ruta del archivo |
| `$options` | `array` | `[]` | Opciones del Environment |


Retorna `string`

Ejemplo:

```php
echo Md::load("path/to/markdown/Readme.md");
 ```
