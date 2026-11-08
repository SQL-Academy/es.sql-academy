---
meta:
    title: "Los operadores REGEXP y ~ en SQL"
    description: "Uso de expresiones regulares en SQL con los operadores REGEXP en MySQL y ~ en PostgreSQL."
---

**MySQL**

# El operador REGEXP para expresiones regulares

El operador `REGEXP` (o su sinónimo `RLIKE`) se usa en MySQL para buscar y procesar datos de texto
mediante expresiones regulares.

**PostgreSQL**

# El operador \~ para expresiones regulares

Los operadores `~` y `~*` se usan en PostgreSQL para buscar y procesar datos de texto
mediante expresiones regulares.

Las expresiones regulares ofrecen grandes posibilidades para patrones de búsqueda complejos,
que serían difíciles de conseguir con el operador `LIKE`.

## ¿Cuándo usar expresiones regulares en lugar de LIKE?

El operador `LIKE` es cómodo para patrones de búsqueda sencillos, como encontrar cadenas
que empiezan o terminan por un conjunto de caracteres concreto, o que contienen determinadas subcadenas.
Sin embargo, si necesitas una búsqueda más compleja y flexible (por ejemplo, con varias condiciones o
con caracteres especiales y rangos), los operadores de expresiones regulares se convierten en una herramienta imprescindible.

Es importante recordar que `LIKE` compara la cadena con el patrón completo, mientras que una expresión regular busca una coincidencia dentro de la cadena. Si necesitas comprobar precisamente el principio o el final de la cadena, usa los caracteres especiales `^` y `$`.

## Sintaxis de las expresiones regulares

**MySQL**

```sql
WHERE campo_tabla REGEXP patron;
```

- `campo_tabla` — la columna de texto en cuyos valores se busca una coincidencia.
- `patron` — una expresión regular entre comillas que define el patrón de búsqueda, por ejemplo
  `'^John'`.

**PostgreSQL**

```sql
WHERE campo_tabla {~ | ~*} patron;
```

- `campo_tabla` — la columna de texto en cuyos valores se busca una coincidencia.
- `~ | ~*` — el operador de comparación con una expresión regular: `~` distingue entre mayúsculas y
  minúsculas; `~*`, no.
- `patron` — una expresión regular entre comillas que define el patrón de búsqueda, por ejemplo
  `'^John'`.

## Matices importantes

**MySQL**

1. **Mayúsculas y minúsculas**

    Por defecto, las expresiones regulares en MySQL no distinguen entre mayúsculas y minúsculas.
    Por ejemplo, la expresión `REGEXP 'abc'` encontrará tanto `abc` como `Abc` y `ABC`.

2. **Caracteres especiales**

    Algunos caracteres tienen un significado especial en las expresiones regulares y hay que escaparlos
    (por ejemplo, `.`, `*`, `+`, `?`, `[`, `]`, `(`, `)`, `{`, `}`, `|`, `\`).

    Para escapar estos caracteres, usa una barra invertida doble: `\\`.

**PostgreSQL**

1. **Mayúsculas y minúsculas**

    Por defecto, las expresiones regulares en PostgreSQL distinguen entre mayúsculas y minúsculas.

    - Operador `~`: distingue entre mayúsculas y minúsculas
    - Operador `~*`: no distingue entre mayúsculas y minúsculas

2. **Caracteres especiales**

    Algunos caracteres tienen un significado especial en las expresiones regulares y hay que escaparlos
    (por ejemplo, `.`, `*`, `+`, `?`, `[`, `]`, `(`, `)`, `{`, `}`, `|`, `\`).

    Para escapar estos caracteres, usa una barra invertida simple: `\`.

## Caracteres especiales y estructuras

| Caracteres y estructuras | A qué corresponden                                              |
| :----------------------- | :-------------------------------------------------------------- |
| `*`                      | 0 o más apariciones del patrón anterior                         |
| `+`                      | 1 o más apariciones del patrón anterior                         |
| `.`                      | Cualquier carácter individual                                   |
| `?`                      | 0 o 1 aparición del patrón anterior                             |
| `^`                      | El principio de la cadena                                       |
| `$`                      | El final de la cadena                                           |
| `[abc]`                  | Cualquier carácter de los indicados entre corchetes             |
| `[^abc]`                 | Cualquier carácter que no esté entre los indicados en corchetes |
| `[A-Z]`                  | Cualquier letra mayúscula                                       |
| `[a-z]`                  | Cualquier letra minúscula                                       |
| `[0-9]`                  | Cualquier dígito                                                |
| `p1\|p2\|p3`             | Cualquiera de los patrones `p1`, `p2` o `p3`                    |
| `{n}`                    | `n` apariciones del patrón anterior                             |
| `{m,n}`                  | Entre `m` y `n` apariciones del patrón anterior                 |

## Ejemplos explicados

- **Obtengamos a todos los usuarios cuyo nombre empieza por «John»:**

    **MySQL**

    ```sql
    SELECT * FROM Users WHERE name REGEXP '^John'
    ```

    **PostgreSQL**

    ```sql
    SELECT * FROM Users WHERE name ~ '^John'
    ```

    | id  | name          | email             | email_verified_at        | password             | phone_number    |
    | --- | ------------- | ----------------- | ------------------------ | -------------------- | --------------- |
    | 18  | John Travolta | wainwrig\@msn.com | 2016-11-19T12:30:43.000Z | fzjhl0v82o0amalr8649 | +1 202 555 0176 |
    | 28  | Johnny Depp   | cgarcia\@yahoo.ca | 2017-05-26T01:19:06.000Z | qpp6hbnae42cdhmxlk4j | +7 401 195 7363 |

    Esta expresión busca las cadenas que empiezan por «John». El carácter `^` indica el principio de la cadena.

- **Mostremos todas las asignaturas cuyo nombre termina en la letra «e» o «y»:**

    **MySQL**

    ```sql
    SELECT * FROM  Subject WHERE name REGEXP '[ey]$'
    ```

    **PostgreSQL**

    ```sql
    SELECT * FROM  Subject WHERE name ~ '[ey]$'
    ```

    | id  | name             |
    | --- | ---------------- |
    | 2   | Russian language |
    | 3   | Literature       |
    | 5   | Chemistry        |
    | 6   | Geography        |
    | 7   | History          |
    | 8   | Biology          |
    | 9   | English language |
    | 11  | Physical Culture |
    | 13  | Technology       |

    En este ejemplo, `[ey]` define la lista de valores posibles y `$` indica en qué debe terminar la cadena.

- **Busquemos a todos los usuarios cuyo correo electrónico termina en «@outlook.com» o en «@icloud.com»:**

    **MySQL**

    ```sql
    SELECT * FROM Users WHERE email REGEXP '@(outlook\\.com|icloud\\.com)$'
    ```

    **PostgreSQL**

    ```sql
    SELECT * FROM Users WHERE email ~ '@(outlook\.com|icloud\.com)$'
    ```

    | id  | name              | email                  | email_verified_at        | password             | phone_number      |
    | --- | ----------------- | ---------------------- | ------------------------ | -------------------- | ----------------- |
    | 7   | Samuel L. Jackson | moonlapse\@outlook.com | 2018-07-19T11:16:13.000Z | i6yvht95527z3idgqx9y | +1 202 555 0162   |
    | 13  | Steve Martin      | nelson\@outlook.com    | 2016-07-29T04:25:00.000Z | w76yphg3kvzg77ilmxfs | +1 202 555 0138   |
    | 29  | Pierce Brosnan    | treeves\@icloud.com    | 2019-03-08T01:56:00.000Z | lqiwecclne9rv8woo2go | +7 401 749 3620   |
    | 30  | Sean Connery      | jschauma\@icloud.com   | 2016-05-21T00:45:17.000Z | lyh4jkdxkvtvulvqi5db | +7 401 511 6783   |
    | 31  | Bruce Willis      | kewley\@icloud.com     | 2016-12-08T20:18:59.000Z | 0ofa2khvnptiackbssv0 | +375 154 771 3462 |

    Aquí también se usa `$` para marcar el final de la cadena y `|` para indicar varias opciones.

- **Busquemos a todos los usuarios cuyo número de teléfono no contiene los dígitos «2» ni «8»:**

    **MySQL**

    ```sql
    SELECT * FROM Users WHERE phone_number REGEXP '^[^28]*$'
    ```

    **PostgreSQL**

    ```sql
    SELECT * FROM Users WHERE phone_number ~ '^[^28]*$'
    ```

    | id  | name        | email                 | email_verified_at        | password             | phone_number    |
    | --- | ----------- | --------------------- | ------------------------ | -------------------- | --------------- |
    | 27  | Brad Pitt   | kewley\@optonline.net | 2017-02-11T05:45:15.000Z | 829j2ygocn8btzae49kv | +7 401 741 3797 |
    | 28  | Johnny Depp | cgarcia\@yahoo.ca     | 2017-05-26T01:19:06.000Z | qpp6hbnae42cdhmxlk4j | +7 401 195 7363 |

    En este ejemplo, `[^28]` representa cualquier carácter excepto «2» y «8», y
    `*` significa cualquier cantidad de esos caracteres. Los caracteres `^` y `$` marcan el principio y el final de la cadena,
    respectivamente, y garantizan que toda la cadena se ajuste al patrón.

- **Busquemos a todos los usuarios cuyo número de teléfono empieza por «+7»**

    **MySQL**

    ```sql
    SELECT name, phone_number FROM Users WHERE phone_number REGEXP '^\\+7'
    ```

    **PostgreSQL**

    ```sql
    SELECT name, phone_number FROM Users WHERE phone_number ~ '^\+7'
    ```

    | name           | phone_number    |
    | -------------- | --------------- |
    | Hideo Kojima   | +7 401 452 0052 |
    | ClINT Eastwood | +7 401 722 0912 |
    | Brad Pitt      | +7 401 741 3797 |
    | Johnny Depp    | +7 401 195 7363 |
    | Pierce Brosnan | +7 401 749 3620 |
    | Sean Connery   | +7 401 511 6783 |

    En este ejemplo, `^` significa el principio de la cadena. Es decir, buscamos cadenas que empiezan por un patrón concreto.

    **MySQL**

    Como `+` es un carácter especial en las expresiones regulares, hay que escaparlo con una barra invertida doble (`\\`)
    para que se interprete como un `+` normal. Así, `\\+` corresponde al signo `+` de la cadena.

    **PostgreSQL**

    Como `+` es un carácter especial en las expresiones regulares, hay que escaparlo con una barra invertida simple (`\`)
    para que se interprete como un `+` normal. Así, `\+` corresponde al signo `+` de la cadena.
