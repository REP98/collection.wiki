# Value
Transforma el valor a su tipo correcto

## Métodos

### `create`
```php
public static function create(mixed $value): Value
```

Inicializa la estancia de analizáis del valor

Parámetros

| Nombre   | Tipo    | Default | Descripción      |
| :--      | :-:     | :--:    | :--              |
| `$value` | `mixed` |         | Valor a analizar |



Retorna [`Value`](Value)

Ejemplo:
```php
$value = "true";
$v = Value::create($value);
$Bool = $v->convert();
echo gettype($value); // Return string
echo gettype($Bool); // Return boolean
```

### `createOnly`
```php
public static function createOnly(mixed $value, string $type): mixed
```

Analiza un valor solo si es del tipo dado, si el valor no es del tipo dado este método retornara una cadena con el texto `NONE`

Parámetros

| Nombre   | Tipo     | Default | Descripción      |
| :--      | :-:      | :--:    | :--              |
| `$value` | `mixed`  |         | Valor a analizar |
| `$type`  | `string` |         | El tipo esperado |


Retorna `mixed`

Ejemplo:
```php
Value::createOnly("MyString", "boolean")
// Return NONE
$v = "MyString";
if (Value::createOnly($v, "boolean") === Value::NONE) {
     print("$v is not boolean");
}
```

### `convert`
```php
public function convert(mixed $default = null): mixed
```

Convierte el valor a su tipo correcto

Parámetros

| Nombre     | Tipo    | Default | Descripción                                 |
| :--        | :-:     | :--:    | :--                                         |
| `$default` | `mixed` | `null`  | Valor a devolver si no se encuentra su tipo |


Retorna `mixed`

Ejemplo:
```php
$value = "true";
$v = Value::create($value);
$Bool = $v->convert();
echo gettype($value); // Return string
echo gettype($Bool); // Return boolean
```

### `convertArray`
```php
public function convertArray(mixed $default = null): array
```

Recorre un matriz y evalúa el valor correcto

Parámetros

| Nombre     | Tipo    | Default | Descripción                                 |
| :--        | :-:     | :--:    | :--                                         |
| `$default` | `mixed` | `null`  | Valor a devolver si no se encuentra su tipo |

Retorna `array`

Ejemplo:
```php
$vType = [
     "true",
     "false",
     "11", 
     "1.", 
     "1.6",
     "mystring", 
     "empty", 
     "null",
     "{\"a\":1}",
     [1, "a", '"b"']
];
var_dump(
     Value::create($vType)->convertArray()
);
/*
array (size=10)
  0 => boolean true
  1 => boolean false
  2 => int 11
  3 => float 1
  4 => float 1.6
  5 => string 'mystring' (length=8)
  6 => string '' (length=0)
  7 => null
  8 => 
    array (size=1)
      'a' => int 1
  9 => 
    array (size=3)
      0 => int 1
      1 => string 'a' (length=1)
      2 => string 'b' (length=1)
 */
```

### `is`
```php
public function is(string $type): bool
```

Verifica si el valor actual es del tipo dado

Parámetros

| Nombre  | Tipo     | Default | Descripción      |
| :--     | :-:      | :--:    | :--              |
| `$type` | `string` |         | El tipo esperado |


Retorna `bool`

Ejemplo:
```php
$v = Value::create("subdominio");
if ($v->is("float")) {
     print("El texto es Float");
} else {
     print("La cadena no es float");
}

// Print La cadena no es float
```

### `validType`
```php
public function validType(string $type): bool
```

Valida si el tipo esperado es un tipo valido, esta función solo verifica que el tipo que estemos esperando se un tipo valido para `PHP`, dichos tipos son:

- boolean 
- integer 
- double 
- float 
- string
- array 
- object 
- resource 
- resource (closed) 
- NULL 
- unknown type

Parámetros

| Nombre  | Tipo     | Default | Descripción     |
| :--     | :-:      | :--:    | :--             |
| `$type` | `string` |         | Nombre del Tipo |



Retorna `bool`

Ejemplo:
```php
$v = Value::create("subdominio");
$type = "float"
if ($v->validType($type) && $v->is($type)) {
     print("El texto es $type");
} else {
     print("La cadena no es $type");
}

// Print La cadena no es float
```
