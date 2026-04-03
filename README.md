#tutorial de tags de GIN en GO 



#  Catálogo de Validaciones para Gin Gonic (Validator v10)

Esta tabla contiene los tags de validación más utilizados para asegurar la integridad de los datos en los DTOs de entrada.

### 1. Validaciones de Presencia y Flujo
| Tag | Explicación | Tipo de Dato |
| :--- | :--- | :--- |
| `required` | El campo no puede estar vacío ni ser el valor por defecto (0, "", nil). | `any` |
| `omitempty` | Si el campo viene vacío o nulo, ignora el resto de validaciones. | `any` |
| `required_if` | Obligatorio si otro campo cumple una condición (ej: `required_if=Status 1`). | `any` |
| `excluded_with` | El campo no debe estar presente si otro campo sí lo está. | `any` |

### 2. Comparaciones Numéricas y de Longitud
| Tag | Explicación | Tipo de Dato |
| :--- | :--- | :--- |
| `eq` | Debe ser exactamente igual al valor (ej: `eq=10`). | `numeric`, `string` |
| `ne` | Debe ser diferente al valor (Not Equal). | `numeric`, `string` |
| `gt` | Estrictamente Mayor que (`>`). En strings mide longitud. | `numeric`, `string`, `slice` |
| `gte` | Mayor o igual que (`>=`). | `numeric`, `string`, `slice` |
| `lt` | Estrictamente Menor que (`<`). | `numeric`, `string`, `slice` |
| `lte` | Menor o igual que (`<=`). | `numeric`, `string`, `slice` |
| `oneof` | Debe ser uno de los valores de la lista (separados por espacio). | `string`, `int` |

### 3. Validaciones de Cadena (Strings)
| Tag | Explicación | Tipo de Dato |
| :--- | :--- | :--- |
| `min` | Longitud mínima de caracteres. | `string` |
| `max` | Longitud máxima de caracteres. | `string` |
| `len` | Longitud exacta de caracteres. | `string` |
| `alpha` | Solo permite caracteres alfabéticos (letras). | `string` |
| `alphanum` | Solo permite letras y números. | `string` |
| `numeric` | Solo permite números (aunque sea un campo string). | `string` |
| `ascii` | Solo permite caracteres ASCII estándar. | `string` |
| `startswith` | Debe comenzar con el prefijo indicado (ej: `startswith=TASK-`). | `string` |
| `endswith` | Debe terminar con el sufijo indicado. | `string` |

### 4. Formatos de Red y Sistemas
| Tag | Explicación | Tipo de Dato |
| :--- | :--- | :--- |
| `email` | Formato de correo electrónico válido. | `string` |
| `url` | URL absoluta válida (requiere http/https). | `string` |
| `uuid` | Formato UUID válido (v3, v4, v5). | `string` |
| `ip` | Dirección IP válida (v4 o v6). | `string` |
| `ipv4` | Dirección IPv4 válida. | `string` |
| `ipv6` | Dirección IPv6 válida. | `string` |
| `datetime` | Formato de fecha según el layout de Go (ej: `datetime=2006-01-02`). | `string` |
| `hostname` | Nombre de host válido (RFC 952). | `string` |
| `json` | Debe ser un string que represente un JSON válido. | `string` |

### 5. Colecciones (Slices, Arrays, Maps)
| Tag | Explicación | Tipo de Dato |
| :--- | :--- | :--- |
| `unique` | Todos los elementos de la lista deben ser únicos. | `slice`, `array` |
| `dive` | Aplica los tags siguientes a cada elemento interno de la lista. | `slice`, `array`, `map` |
| `min` / `max` | Cantidad mínima o máxima de elementos en la colección. | `slice`, `array`, `map` |

---

###  Reglas de Oro del "Ingeniero de Hierro"
1. **Sin espacios:** Los tags se separan por comas sin espacios: `binding:"required,min=5,max=10"`.
2. **Punteros para Opcionales:** Si un campo `int` puede recibir un `0` pero es obligatorio que el cliente lo mande, usa `*int` en el struct.
3. **Dive profundo:** Siempre usa `dive` si quieres validar el contenido de un slice, por ejemplo: `Tags []string `binding:"required,dive,min=3"` (valida que el slice exista y que cada tag tenga al menos 3 letras).