---
meta:
    title: "El operador LIKE"
    description: "Sintaxis de los operadores SQL LIKE e ILIKE para buscar registros según una cadena patrón."
---

# El operador LIKE

El operador `LIKE` se usa en las condiciones de una consulta cuando quieres saber si una cadena se ajusta a un patrón determinado.

Por ejemplo, tenemos la tabla `Users`, que tiene la columna `email`:

```sql
SELECT name, email FROM Users;
```

| name              | email                  |
| ----------------- | ---------------------- |
| Bruce Willis      | barjam\@hotmail.com    |
| George Clooney    | tellis\@me.com         |
| Kevin Costner     | metzzo\@hotmail.com    |
| Samuel L. Jackson | moonlapse\@outlook.com |
| Kurt Russell      | gator\@live.com        |

Supongamos que queremos encontrar a todos los usuarios cuyo correo está en el dominio de segundo nivel «hotmail». Es decir, hay que seleccionar solo los registros que
cumplen esta condición:

- después del símbolo «@» viene «hotmail»
- después de «hotmail» viene el símbolo «.» y, a continuación, cualquier secuencia de caracteres

Para este tipo de búsquedas no triviales en columnas de texto existe precisamente el operador `LIKE`.

## Sintaxis

```sql
WHERE campo_tabla [NOT] LIKE patron_cadena
```

- `campo_tabla` — la columna de texto cuyos valores se comparan con el patrón.
- `NOT` (palabra clave, opcional) — invierte la condición: se quedan las filas que no se ajustan al patrón.
- `patron_cadena` — una cadena entre comillas a la que debe parecerse el valor, por ejemplo
  `'%@hotmail.%'`.

El patrón puede incluir dos caracteres especiales: `%` y `_`. Esto es lo que significa cada uno:

| Carácter | Descripción                                                                    |
| -------- | ------------------------------------------------------------------------------ |
| `%`      | Cualquier secuencia de caracteres: 0 caracteres, 1 carácter, Muchos caracteres |
| `_`      | Exactamente un carácter                                                        |

Así, nuestra consulta para buscar a los usuarios del dominio «hotmail» puede quedar de esta forma:

```sql
SELECT name, email FROM Users
WHERE email LIKE '%@hotmail.%'
```

| name                 | email                 |
| -------------------- | --------------------- |
| Bruce Willis         | barjam\@hotmail.com   |
| Kevin Costner        | metzzo\@hotmail.com   |
| Jennifer Lopez       | barjam\@hotmail.com   |
| Harrison Ford        | kostas\@hotmail.com   |
| Michael Douglas      | timtroyr\@hotmail.com |
| Catherine Zeta-Jones | flakeg\@hotmail.com   |

## Ejemplos

- ```sql
  ... WHERE campo_tabla LIKE 'text%'
  ```

    Coincide con cualquier cadena que empiece por «text».

- ```sql
  ... WHERE campo_tabla LIKE '%text'
  ```

    Coincide con cualquier cadena que termine en «text».

- ```sql
  ... WHERE campo_tabla LIKE '_ext'
  ```

    Coincide con las cadenas de 4 caracteres cuyos 3 últimos sean obligatoriamente «ext». Por ejemplo, las palabras «text» y «next».

- ```sql
  ... WHERE campo_tabla LIKE 'begin%end'
  ```
    Coincide con las cadenas que empiezan por «begin» y terminan en «end».

**MySQL**

> En MySQL, por defecto, los patrones no distinguen entre mayúsculas y minúsculas.

**PostgreSQL**

> En PostgreSQL, los patrones distinguen entre mayúsculas y minúsculas. Para buscar sin tenerlas en cuenta, usa el operador `ILIKE`.

## Escapar caracteres especiales

A veces necesitas encontrar cadenas en las que los caracteres `%` y `_` forman parte del propio texto y no del patrón. En esos casos hay que escapar estos caracteres.

En los patrones de `LIKE`, el carácter de escape por defecto es `\`. Por ejemplo, si necesitas obtener los identificadores de las tareas cuyo progreso es `3%`, puedes escribir:

```sql
SELECT job_id FROM Jobs
WHERE progress LIKE '3\%';
```

### Carácter ESCAPE

Si en lugar del carácter por defecto quieres usar otro carácter de escape, puedes indicarlo de forma explícita con `ESCAPE`.

### Sintaxis con ESCAPE

```sql
WHERE campo_tabla LIKE patron_cadena ESCAPE caracter_escape
```

- `campo_tabla` — la columna de texto cuyos valores se comparan con el patrón.
- `patron_cadena` — el patrón de búsqueda. El carácter de escape delante de `%` o `_` los convierte en
  caracteres normales.
- `caracter_escape` — un único carácter que, en este patrón, escapa `%` y `_` en lugar de `\`, por ejemplo
  `'!'`.

La misma consulta se puede escribir indicando explícitamente el carácter de escape:

```sql
SELECT job_id FROM Jobs
WHERE progress LIKE '3!%' ESCAPE '!';
```

Aquí el carácter `!` cumple la misma función que `\` en el ejemplo anterior.

## Ejercicio interactivo

¡Ahora vamos a afianzar lo aprendido con la práctica!\
En el ejercicio de abajo tienes que repartir las direcciones de email entre los patrones LIKE, arrastrándolas a la zona que corresponda.

La demostración interactiva está disponible [en la lección de SQL Academy](https://sql-academy.org/es/guide/operator-like).
