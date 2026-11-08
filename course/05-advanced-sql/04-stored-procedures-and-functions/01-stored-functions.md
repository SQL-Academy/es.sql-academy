---
meta:
    title: "Funciones almacenadas en SQL"
    description: "Cómo crear y usar funciones almacenadas en SQL. Sintaxis, parámetros, tipos de valor devuelto y ejemplos prácticos."
---

# Funciones almacenadas en SQL

Las funciones almacenadas son una herramienta muy potente de SQL que permite crear bloques de código reutilizables para hacer cálculos y transformar datos.
A diferencia de las funciones integradas, las funciones almacenadas las crean los propios desarrolladores para resolver tareas específicas.

> **Una función almacenada** es un bloque de código SQL con nombre que recibe parámetros, realiza cálculos y siempre devuelve un único valor de un tipo determinado.

## Estructura general de una función almacenada

**MySQL**

```sql
CREATE FUNCTION nombre_funcion([parametro tipo [, ...]])
RETURNS tipo_resultado
BEGIN
    -- lógica de la función
    RETURN resultado;
END;
```

- `nombre_funcion` — el nombre con el que se llama a la función en las consultas, por ejemplo `is_adult`.
- `parametro` (opcional) — el nombre con el que el valor de entrada está disponible dentro de la función. Puede
  haber varios parámetros separados por comas y, si no hacen falta, los paréntesis se
  dejan vacíos.
- `tipo` — el tipo de datos del parámetro: `INT`, `DATE`, `VARCHAR(50)`, etc.
- `tipo_resultado` — el tipo del valor que devuelve la función, por ejemplo `BOOLEAN` o `INT`.
- `resultado` — el valor o la expresión que devolverá la función. Se convierte al tipo indicado
  después de `RETURNS`.

**PostgreSQL**

```sql
CREATE OR REPLACE FUNCTION nombre_funcion([parametro tipo [, ...]])
RETURNS tipo_resultado
LANGUAGE plpgsql
AS $$
BEGIN
    -- lógica de la función
    RETURN resultado;
END;
$$;
```

- `nombre_funcion` — el nombre con el que se llama a la función en las consultas, por ejemplo `is_adult`.
- `parametro` (opcional) — el nombre con el que el valor de entrada está disponible dentro de la función. Puede
  haber varios parámetros separados por comas y, si no hacen falta, los paréntesis se
  dejan vacíos.
- `tipo` — el tipo de datos del parámetro: `INT`, `DATE`, `VARCHAR(50)`, etc.
- `tipo_resultado` — el tipo del valor que devuelve la función, por ejemplo `BOOLEAN` o `INT`.
- `resultado` — el valor o la expresión que devolverá la función. Se convierte al tipo indicado
  después de `RETURNS`.

`LANGUAGE plpgsql` indica que la función está escrita en **PL/pgSQL** (el lenguaje procedimental de PostgreSQL).

`AS $$ ... $$` es el **entrecomillado con dólar**, una forma especial de delimitar el cuerpo de la función. Evita tener que escapar caracteres dentro de la función.

## Ejemplo sencillo de función

Vamos a crear una función que determine si una persona es mayor de edad a partir de su fecha de nacimiento:

**MySQL**

```sql
CREATE FUNCTION is_adult(birth_date DATE)
RETURNS BOOLEAN
BEGIN
    RETURN TIMESTAMPDIFF(YEAR, birth_date, CURDATE()) >= 18;
END;
```

**PostgreSQL**

```sql
CREATE OR REPLACE FUNCTION is_adult(birth_date DATE)
RETURNS BOOLEAN
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN EXTRACT(YEAR FROM AGE(CURRENT_DATE, birth_date)) >= 18;
END;
$$;
```

Ahora puedes usar esta función en cualquier consulta:

**MySQL**

```sql
-- Creamos la función
CREATE FUNCTION is_adult(birth_date DATE)
RETURNS BOOLEAN
BEGIN
    RETURN TIMESTAMPDIFF(YEAR, birth_date, CURDATE()) >= 18;
END;

-- Usamos la función
SELECT
    is_adult('2010-05-15') AS child_status,
    is_adult('2000-03-20') AS adult_status;
```

**PostgreSQL**

```sql
-- Creamos la función
CREATE OR REPLACE FUNCTION is_adult(birth_date DATE)
RETURNS BOOLEAN
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN EXTRACT(YEAR FROM AGE(CURRENT_DATE, birth_date)) >= 18;
END;
$$;

-- Usamos la función
SELECT
    is_adult('2010-05-15') AS child_status,
    is_adult('2000-03-20') AS adult_status;
```

**MySQL**

| child_status | adult_status |
| ------------ | ------------ |
| 0            | 1            |

**PostgreSQL**

| child_status | adult_status |
| ------------ | ------------ |
| false        | true         |

## Uso de funciones en consultas a tablas

Las funciones almacenadas son especialmente útiles al trabajar con datos reales. Por ejemplo, podemos usar nuestra función para filtrar a los estudiantes por edad:

**MySQL**

```sql
-- Creamos la función
CREATE FUNCTION is_adult(birth_date DATE)
RETURNS BOOLEAN
BEGIN
    RETURN TIMESTAMPDIFF(YEAR, birth_date, CURDATE()) >= 18;
END;

-- Usamos la función en una consulta a una tabla
SELECT
    first_name,
    last_name,
    birthday,
    is_adult(birthday) AS is_adult
FROM Student
WHERE is_adult(birthday) = true
LIMIT 5;
```

**PostgreSQL**

```sql
-- Creamos la función
CREATE OR REPLACE FUNCTION is_adult(birth_date DATE)
RETURNS BOOLEAN
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN EXTRACT(YEAR FROM AGE(CURRENT_DATE, birth_date)) >= 18;
END;
$$;

-- Usamos la función en una consulta a una tabla
SELECT
    first_name,
    last_name,
    birthday,
    is_adult(birthday) AS is_adult
FROM Student
WHERE is_adult(birthday) = true
LIMIT 5;
```

**MySQL**

| first_name | last_name | birthday                 | is_adult |
| ---------- | --------- | ------------------------ | -------- |
| Nikolaj    | Sokolov   | 2000-10-01T00:00:00.000Z | 1        |
| Vyacheslav | Eliseev   | 2000-11-21T00:00:00.000Z | 1        |
| Ivan       | Efremov   | 2000-09-19T00:00:00.000Z | 1        |
| Anatolij   | ZHdanov   | 2007-07-15T00:00:00.000Z | 1        |
| Georgij    | Noskov    | 2000-03-03T00:00:00.000Z | 1        |

**PostgreSQL**

| first_name | last_name | birthday                 | is_adult |
| ---------- | --------- | ------------------------ | -------- |
| Nikolaj    | Sokolov   | 2000-10-01T00:00:00.000Z | true     |
| Vyacheslav | Eliseev   | 2000-11-21T00:00:00.000Z | true     |
| Ivan       | Efremov   | 2000-09-19T00:00:00.000Z | true     |
| Anatolij   | ZHdanov   | 2007-07-15T00:00:00.000Z | true     |
| Georgij    | Noskov    | 2000-03-03T00:00:00.000Z | true     |

## Funciones con consultas a la base de datos

Las funciones almacenadas pueden ejecutar consultas SQL en su interior para obtener los datos que necesitan:

**MySQL**

```sql
CREATE FUNCTION get_student_lessons_count(student_id INT, target_date DATE)
RETURNS INT
BEGIN
    DECLARE lessons_count INT;

    SELECT COUNT(*) INTO lessons_count
    FROM Schedule s
    INNER JOIN Student_in_class sic ON s.class = sic.class
    WHERE sic.student = student_id
      AND s.date = target_date;

    RETURN lessons_count;
END;
```

**PostgreSQL**

```sql
CREATE OR REPLACE FUNCTION get_student_lessons_count(student_id INT, target_date DATE)
RETURNS INT
LANGUAGE plpgsql
AS $$
DECLARE
    lessons_count INT;
BEGIN
    SELECT COUNT(*) INTO lessons_count
    FROM Schedule s
    INNER JOIN Student_in_class sic ON s.class = sic.class
    WHERE sic.student = student_id
      AND s.date = target_date;

    RETURN lessons_count;
END;
$$;
```

Esta función cuenta el número de clases que tiene un estudiante concreto en un día determinado:

**MySQL**

```sql
SELECT get_student_lessons_count(1, '2019-09-01') AS lessons_today;
```

**PostgreSQL**

```sql
SELECT get_student_lessons_count(1, '2019-09-01') AS lessons_today;
```

| lessons_today |
| ------------- |
| 3             |

## Análisis del ejemplo con variables

Hasta ahora no habíamos trabajado con variables en SQL, pero son un concepto importante a la hora de crear funciones y procedimientos almacenados.
Así que vamos a analizar el ejemplo anterior paso a paso:

```sql
DECLARE lessons_count INT;
```

Esta línea **declara la variable** `lessons_count` de tipo `INT`. La variable guardará el resultado de nuestra consulta.

**PostgreSQL**

> **Importante en PostgreSQL:** Todas las variables deben declararse en el bloque `DECLARE` antes del cuerpo de la función (antes de `BEGIN`). No se pueden declarar variables dentro del cuerpo de la función.

```sql
SELECT COUNT(*) INTO lessons_count
FROM Schedule s
INNER JOIN Student_in_class sic ON s.class = sic.class
WHERE sic.student = student_id
  AND s.date = target_date;
```

Aquí se **guarda el resultado de la consulta en la variable**:

- `SELECT COUNT(*)`: cuenta el número de registros
- `INTO lessons_count`: guarda el resultado en la variable `lessons_count`
- El resto es una consulta SQL normal con JOIN y condiciones

```sql
RETURN lessons_count;
```

**Devolvemos el valor** de la variable como resultado de la función.

> **Importante:** La cláusula `INTO` permite guardar el resultado de una consulta SELECT en una variable. Es la base para trabajar con datos dentro de las funciones almacenadas.

## Gestión de funciones almacenadas

- **Ver las funciones existentes**

    **MySQL**

    ```sql
    SHOW FUNCTION STATUS WHERE Db = 'your_database_name';
    ```

    **PostgreSQL**

    ```sql
    SELECT routine_name, routine_type
    FROM information_schema.routines
    WHERE routine_type = 'FUNCTION' AND routine_schema = 'public';
    ```

- **Eliminar una función**

    **MySQL**

    ```sql
    DROP FUNCTION IF EXISTS is_adult;
    ```

    **PostgreSQL**

    ```sql
    DROP FUNCTION IF EXISTS is_adult(DATE);
    ```

- **Modificar una función**

    **MySQL**

    Para modificar una función en MySQL, primero hay que eliminar la versión antigua y después crear una nueva:

    ```sql
    DROP FUNCTION IF EXISTS is_adult;
    -- Crear la nueva versión de la función
    CREATE FUNCTION is_adult(birth_date DATE) ...
    ```

    **PostgreSQL**

    En PostgreSQL puedes usar `CREATE OR REPLACE FUNCTION`:

    ```sql
    CREATE OR REPLACE FUNCTION is_adult(birth_date DATE)
    RETURNS BOOLEAN
    -- nueva implementación
    ```

Las funciones almacenadas son una herramienta muy potente para crear lógica de negocio reutilizable directamente en la base de datos. ¡Ayudan a centralizar los cálculos y a garantizar la coherencia de los datos en toda la aplicación! 🚀
