---
meta:
    title: "Lógica condicional: la expresión CASE"
    description: "Lógica condicional en SQL: uso de la expresión CASE WHEN THEN END"
---

# Lógica condicional: la expresión CASE

SQL, como muchos lenguajes de programación, te permite escribir lógica condicional para devolver uno de varios valores posibles en función de un conjunto de condiciones. En este artículo veremos cómo se hace en SQL con
la expresión `CASE`.

## ¿Qué es la lógica condicional?

La lógica condicional significa que un programa tiene varios caminos de ejecución según se cumplan unas u otras condiciones.

Por ejemplo, en la base de datos «Schedule» hay una tabla `Student` con la columna `birthday`, que guarda la fecha de nacimiento del estudiante. Supongamos
que en el resultado no queremos mostrar la fecha de nacimiento en sí, sino el texto «Mayor de edad» o «Menor de edad», según
si el estudiante ya ha cumplido 18 años. Esto es un ejemplo de lógica condicional: se debe mostrar un valor u otro
en función de una condición concreta.

Diagrama ER de la base de datos Schedule: [abrir en SQL Academy](https://sql-academy.org/es/guide/case-expression).

Una consulta así con `CASE` podría tener este aspecto:

**MySQL**

```sql
SELECT first_name, last_name,
CASE
  WHEN TIMESTAMPDIFF(YEAR, birthday, NOW()) >= 18 THEN 'Mayor de edad'
  ELSE 'Menor de edad'
END AS status
FROM Student
```

**PostgreSQL**

```sql
SELECT first_name, last_name,
CASE
  WHEN EXTRACT(YEAR FROM AGE(NOW(), birthday)) >= 18 THEN 'Mayor de edad'
  ELSE 'Menor de edad'
END AS status
FROM Student
```

| first_name | last_name    | status        |
| ---------- | ------------ | ------------- |
| Nikolaj    | Sokolov      | Mayor de edad |
| Vyacheslav | Eliseev      | Mayor de edad |
| Ivan       | Efremov      | Mayor de edad |
| Anatolij   | ZHdanov      | Menor de edad |
| Georgij    | Noskov       | Mayor de edad |
| Artyom     | Sergeev      | Menor de edad |
| Arina      | Evseeva      | Mayor de edad |
| Angelina   | Voroncova    | Mayor de edad |
| Ekaterina  | Ustinova     | Mayor de edad |
| Raisa      | Lapina       | Mayor de edad |
| Leonid     | Ignatov      | Menor de edad |
| Snezhana   | Seliverstova | Mayor de edad |
| Semyon     | Biryukov     | Mayor de edad |
| Georgij    | Baranov      | Mayor de edad |
| YUliya     | Vishnyakova  | Mayor de edad |
| Valentina  | Bolshakova   | Mayor de edad |
| Leonid     | Kryukov      | Mayor de edad |
| Vladislav  | Cvetkov      | Mayor de edad |
| Snezhana   | Morozova     | Mayor de edad |
| Lyubov     | Borisova     | Mayor de edad |
| Anfisa     | Kalashnikova | Mayor de edad |
| Anna       | Osipova      | Mayor de edad |

## Sintaxis de la expresión CASE de búsqueda

```sql
CASE
    WHEN condicion THEN resultado
    [WHEN ...]
    [ELSE resultado_por_defecto]
END
```

- `condicion` — expresión lógica de la rama `WHEN`, por ejemplo `price > 100`.
- `resultado` — el valor que devolverá `CASE` si la condición de la rama es verdadera.
- `resultado_por_defecto` (opcional) — el valor para el caso en que no se cumpla ninguna condición. Sin `ELSE` se devuelve
  `NULL`.

Las ramas `WHEN` se comprueban por orden: si la `condicion` de la primera rama es verdadera, la expresión `CASE` devuelve su `resultado`; si no, se comprueba la siguiente rama, y así sucesivamente.

### Ejemplo

Veamos la expresión `CASE` con un ejemplo: determinar la etapa educativa de cada curso escolar.

![Etapas de la educación escolar](https://sql-academy.org/static/guidePage/case-expression/es_school_education_stages.png "Etapas de la educación escolar")

**MySQL**

```sql
SELECT name,
CASE
  WHEN SUBSTRING(name, 1, INSTR(name, ' ')) IN (10, 11) THEN 'Bachillerato'
  WHEN SUBSTRING(name, 1, INSTR(name, ' ')) IN (5, 6, 7, 8, 9) THEN 'Secundaria'
  ELSE 'Primaria'
END AS stage
FROM Class
```

**PostgreSQL**

```sql
SELECT name,
CASE
  WHEN SUBSTRING(name, 1, POSITION(' ' IN name) - 1) IN ('10', '11') THEN 'Bachillerato'
  WHEN SUBSTRING(name, 1, POSITION(' ' IN name) - 1) IN ('5', '6', '7', '8', '9') THEN 'Secundaria'
  ELSE 'Primaria'
END AS stage
FROM Class
```

| name | stage        |
| ---- | ------------ |
| 8 A  | Secundaria   |
| 8 B  | Secundaria   |
| 9 C  | Secundaria   |
| 9 B  | Secundaria   |
| 9 A  | Secundaria   |
| 10 B | Bachillerato |
| 10 A | Bachillerato |
| 11 B | Bachillerato |
| 11 A | Bachillerato |
| 7 A  | Secundaria   |
| 7 B  | Secundaria   |
| 6 A  | Secundaria   |
| 6 B  | Secundaria   |
| 5 A  | Secundaria   |
| 5 B  | Secundaria   |
| 4 A  | Primaria     |

**MySQL**

- Primero extraemos el número del curso a partir de su nombre:
    ```sql
    SUBSTRING(name, 1, INSTR(name, ' '))
    ```

**PostgreSQL**

- Primero extraemos el número del curso a partir de su nombre:
    ```sql
    SUBSTRING(name, 1, POSITION(' ' IN name) - 1)
    ```

* Después comprobamos si ese número está en la lista de cursos de «Bachillerato» o de «Secundaria».
* Si el número del curso no está en el rango 5–11, mostramos «Primaria».

## Sintaxis de la expresión CASE simple

`CASE` también tiene una sintaxis más sencilla, parecida a la de la expresión `CASE` de búsqueda, pero
menos flexible. En términos generales, tiene este aspecto:

```sql
CASE valor
    WHEN valor_comparado THEN resultado
    [WHEN ...]
    [ELSE resultado_por_defecto]
END
```

- `valor` — la expresión que se comprueba, por ejemplo una columna de la tabla.
- `valor_comparado` — un valor concreto de la rama `WHEN`, por ejemplo un número o una cadena.
- `resultado` — el valor que devolverá `CASE` si `valor` coincide con el valor de la rama.
- `resultado_por_defecto` (opcional) — el valor para el caso en que no haya coincidencias. Sin `ELSE` se devuelve `NULL`.

Con esta sintaxis, el `valor` de `CASE` se compara uno a uno con los valores indicados en `WHEN` y, si coincide con alguno, se devuelve el valor que sigue a `THEN`.

Con esta sintaxis podemos reescribir nuestro ejemplo anterior así:

**MySQL**

```sql
SELECT name,
CASE SUBSTRING(name, 1, INSTR(name, ' '))
  WHEN 11 THEN 'Bachillerato'
  WHEN 10 THEN 'Bachillerato'
  WHEN 9 THEN 'Secundaria'
  WHEN 8 THEN 'Secundaria'
  WHEN 7 THEN 'Secundaria'
  WHEN 6 THEN 'Secundaria'
  WHEN 5 THEN 'Secundaria'
  ELSE 'Primaria'
END AS stage
FROM Class
```

**PostgreSQL**

```sql
SELECT name,
CASE SUBSTRING(name, 1, POSITION(' ' IN name) - 1)
  WHEN '11' THEN 'Bachillerato'
  WHEN '10' THEN 'Bachillerato'
  WHEN '9' THEN 'Secundaria'
  WHEN '8' THEN 'Secundaria'
  WHEN '7' THEN 'Secundaria'
  WHEN '6' THEN 'Secundaria'
  WHEN '5' THEN 'Secundaria'
  ELSE 'Primaria'
END AS stage
FROM Class
```

| name | stage        |
| ---- | ------------ |
| 8 A  | Secundaria   |
| 8 B  | Secundaria   |
| 9 C  | Secundaria   |
| 9 B  | Secundaria   |
| 9 A  | Secundaria   |
| 10 B | Bachillerato |
| 10 A | Bachillerato |
| 11 B | Bachillerato |
| 11 A | Bachillerato |
| 7 A  | Secundaria   |
| 7 B  | Secundaria   |
| 6 A  | Secundaria   |
| 6 B  | Secundaria   |
| 5 A  | Secundaria   |
| 5 B  | Secundaria   |
| 4 A  | Primaria     |

### Ponte a prueba

¿Qué valor devolverá la expresión `CASE` en este caso?

```sql
CASE 2
  WHEN 0 THEN 'Cero'
  WHEN 1 THEN 'Uno'
  ELSE 'Muchos'
END
```

1. Cero — La expresión CASE no puede devolver «Cero», porque los valores 2 y 0 no son iguales.

2. Uno — La expresión CASE no puede devolver «Uno», porque los valores 2 y 1 no son iguales.

3. **Respuesta correcta:** Muchos — ¡Correcto! La expresión CASE devolverá «Muchos», porque ninguno de los valores indicados en WHEN coincide con 2.
