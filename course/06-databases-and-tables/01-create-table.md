---
meta:
    title: "Crear y eliminar tablas: MySQL y PostgreSQL"
    description: "Crear y eliminar tablas con SQL en MySQL y PostgreSQL. Sentencias para describir tablas."
---

# Crear y eliminar tablas

## Crear una tabla

**MySQL**

Antes de crear una tabla, tienes que elegir la base de datos en la que se guardará. Esto se hace con la sentencia `USE`:

```sql
USE nombre_base_datos;
```

- `nombre_base_datos` — la base de datos en la que se crearán las tablas.

Para crear una tabla se usa la sentencia `CREATE TABLE`. Su sintaxis básica es la siguiente:

```sql
CREATE TABLE [IF NOT EXISTS] nombre_tabla (
    columna tipo_dato [, ...]
);
```

- `IF NOT EXISTS` (palabra clave, opcional) — no crea la tabla si ya existe una tabla con ese nombre. Sin esta parte, en ese caso la
  consulta da error.
- `nombre_tabla` — el nombre de la nueva tabla.
- `columna` — el nombre de la columna. Puede haber varios pares `columna tipo_dato`, separados por
  comas.
- `tipo_dato` — qué valores guarda la columna, por ejemplo `INTEGER` para números o `VARCHAR(255)`
  para cadenas.

Por ejemplo, vamos a crear una tabla de usuarios.

**MySQL**

```sql
CREATE TABLE Users (
    id INTEGER,
    name VARCHAR(255),
    age INTEGER
);
```

**PostgreSQL**

```sql
CREATE TABLE Users (
    id INTEGER,
    name VARCHAR(255),
    age INTEGER
);
```

**MySQL**

`INTEGER` y `VARCHAR(255)` son tipos de datos: numérico y de cadena, respectivamente. Hablaremos de ellos con más detalle en los próximos artículos.

**PostgreSQL**

`INTEGER` y `VARCHAR(255)` son tipos de datos: numérico y de cadena, respectivamente. Hablaremos de ellos con más detalle en los próximos artículos.

## Parámetros adicionales en la definición de columnas

La definición de columnas que hemos visto arriba es simplificada.
Además del nombre de la columna y de su tipo, a veces hay que añadir a la definición los siguientes parámetros opcionales:

- `PRIMARY KEY`

    Indica que una columna o un conjunto de columnas es la clave primaria.

**MySQL**

- `AUTO_INCREMENT`

    Indica que el valor de esta columna se incrementará automáticamente al añadir registros nuevos a la tabla. Cada tabla puede tener como máximo una columna `AUTO_INCREMENT`.
    Cabe señalar que este parámetro solo se puede aplicar a tipos enteros y de coma flotante.

**PostgreSQL**

- `SERIAL` o `GENERATED ALWAYS AS IDENTITY`

    Indica que el valor de esta columna se incrementará automáticamente al añadir registros nuevos a la tabla. `SERIAL` es una forma abreviada de crear una columna autoincremental.

* `UNIQUE`

    Indica que los valores de esta columna deben ser distintos entre sí en todos los registros.

* `NOT NULL`

    Indica que los valores de esta columna deben ser distintos de `NULL`.

* `DEFAULT`

    Indica el valor por defecto.

Para nuestra tabla de usuarios podemos indicar los siguientes parámetros:

**MySQL**

```sql
CREATE TABLE Users (
    id INTEGER PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    age INTEGER NOT NULL DEFAULT 18
);
```

**PostgreSQL**

```sql
CREATE TABLE Users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    age INTEGER NOT NULL DEFAULT 18
);
```

Así, en este ejemplo:

**MySQL**

- `id` es una columna numérica que es la clave primaria con autoincremento;

**PostgreSQL**

- `id` es una columna de tipo SERIAL (entero autoincremental) que es la clave primaria;

* `name` es una columna de cadena, obligatoria, con una longitud máxima de 255 caracteres;
* `age` es una columna numérica con un valor por defecto de 18.

## CURRENT_TIMESTAMP como valor por defecto

`CURRENT_TIMESTAMP` resulta útil cuando quieres guardar automáticamente la hora en que se creó una fila. Por ejemplo, se puede usar junto con el tipo `TIMESTAMP`.

**MySQL**

```sql
CREATE TABLE Users (
    id INTEGER PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**PostgreSQL**

```sql
CREATE TABLE Users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Descripción de una tabla

**MySQL**

Para ver la descripción de la tabla creada, puedes usar la sentencia `DESCRIBE`.

```sql
DESCRIBE Users;
```

| Field | Type         | Null | Key | Default | Extra          |
| ----- | ------------ | ---- | --- | ------- | -------------- |
| id    | int          | NO   | PRI | NULL    | auto_increment |
| name  | varchar(255) | NO   |     | NULL    |                |
| age   | int          | NO   |     | 18      |                |

**PostgreSQL**

Para ver la descripción de la tabla creada, puedes consultar el esquema de información:

```sql
SELECT column_name, data_type, is_nullable, column_default
FROM information_schema.columns
WHERE table_schema = current_schema() AND table_name = 'users';
```

| column_name | data_type         | is_nullable | column_default                    |
| ----------- | ----------------- | ----------- | --------------------------------- |
| id          | integer           | NO          | nextval('users_id_seq'::regclass) |
| name        | character varying | NO          | null                              |
| age         | integer           | NO          | 18                                |

## Parámetros adicionales en la definición de la tabla

Además de la descripción de las columnas, al crear una tabla puedes indicar los siguientes parámetros:

**MySQL**

**Clave primaria**

Si no has definido la clave primaria en los parámetros de la columna, puedes hacerlo con los parámetros adicionales de la tabla, añadiendo `PRIMARY KEY (columna [, ...])` después de la lista de columnas:

```sql
CREATE TABLE Users (
    id INTEGER,
    name VARCHAR(255) NOT NULL,
    age INTEGER NOT NULL DEFAULT 18,
    PRIMARY KEY (id)
);
```

**PostgreSQL**

**Clave primaria**

Si no has definido la clave primaria en los parámetros de la columna, puedes hacerlo con los parámetros adicionales de la tabla, añadiendo `PRIMARY KEY (columna [, ...])` después de la lista de columnas:

```sql
CREATE TABLE Users (
    id INTEGER,
    name VARCHAR(255) NOT NULL,
    age INTEGER NOT NULL DEFAULT 18,
    PRIMARY KEY (id)
);
```

**MySQL**

**Claves foráneas**

Supongamos que queremos guardar datos sobre la empresa en la que trabajan nuestros usuarios. Vamos a crear una pequeña tabla `Companies`, en la que guardaremos el identificador único y el nombre de la empresa:

```sql
CREATE TABLE Companies (
    id INTEGER,
    name VARCHAR(255) NOT NULL,
    PRIMARY KEY (id)
);
```

A continuación, hay que añadir a la tabla `Users` la columna `company`, el lugar de trabajo de nuestro usuario, que hará referencia a un registro de la tabla `Companies`. La consulta completa para crear la tabla quedará así:

```sql
CREATE TABLE Users (
    id INTEGER,
    name VARCHAR(255) NOT NULL,
    age INTEGER NOT NULL DEFAULT 18,
    company INTEGER,
    PRIMARY KEY (id)
);
```

Para garantizar, al añadir registros nuevos a la tabla `Users`, que la columna `company` contenga un identificador existente en la tabla `Companies`,
se usa una clave foránea. Su sintaxis es la siguiente:

```sql
FOREIGN KEY (columna [, ...])
REFERENCES tabla_externa (columna_tabla_externa [, ...])
[ON DELETE accion]
[ON UPDATE accion]
```

- `columna` — la columna de esta tabla que hace referencia a otra tabla. En una clave compuesta, las
  columnas se enumeran separadas por comas.
- `tabla_externa` — la tabla a cuyos registros hace referencia la clave foránea.
- `columna_tabla_externa` — la columna de la tabla externa con la que se cotejan los valores, normalmente su clave
  primaria. Debe haber el mismo número de columnas que en `FOREIGN KEY`, y en el mismo
  orden.
- `ON DELETE accion` (opcional) — qué hacer con los registros de esta tabla cuando se elimina el registro al que hacen
  referencia. Valores: `RESTRICT`, `CASCADE`, `SET NULL`, `NO ACTION`.
- `ON UPDATE accion` (opcional) — qué hacer con los registros de esta tabla cuando cambia el valor al que hacen
  referencia. Valores: `RESTRICT`, `CASCADE`, `SET NULL`, `NO ACTION`.

La consulta completa para crear la tabla con una clave foránea será esta:

```sql
CREATE TABLE Users (
    id INTEGER,
    name VARCHAR(255) NOT NULL,
    age INTEGER NOT NULL DEFAULT 18,
    company INTEGER,
    PRIMARY KEY (id),
    FOREIGN KEY (company) REFERENCES Companies (id)
);
```

Cuando hay claves foráneas, puedes definir cómo se comporta el registro actual cuando se modifica o se elimina el registro al que hace referencia.

```sql
CREATE TABLE Users (
    id INTEGER,
    name VARCHAR(255) NOT NULL,
    age INTEGER NOT NULL DEFAULT 18,
    company INTEGER,
    PRIMARY KEY (id),
    FOREIGN KEY (company) REFERENCES Companies (id)
    ON DELETE RESTRICT ON UPDATE CASCADE
);
```

`ON DELETE RESTRICT` significa que, si intentas eliminar una empresa que tiene datos en la tabla `Users`, la base de datos no te dejará hacerlo:

```sql
Cannot delete or update a parent row: a foreign key constraint fails
```

Si se hubiera indicado `ON DELETE CASCADE`, al eliminar la empresa se eliminarían todos los usuarios que hacen referencia a ella.

Hay otra opción más: `ON DELETE SET NULL`. Con ella, la base de datos escribirá `NULL` en la columna `company` de todos los usuarios que trabajaban en la empresa eliminada.

`ON UPDATE CASCADE` significa que, si una empresa cambia su identificador, todos los usuarios (`Users`) recibirán el nuevo identificador en la columna `company`.

**PostgreSQL**

**Claves foráneas**

Supongamos que queremos guardar datos sobre la empresa en la que trabajan nuestros usuarios. Vamos a crear una pequeña tabla `Companies`, en la que guardaremos el identificador único y el nombre de la empresa:

```sql
CREATE TABLE Companies (
    id INTEGER,
    name VARCHAR(255) NOT NULL,
    PRIMARY KEY (id)
);
```

A continuación, hay que añadir a la tabla `Users` la columna `company`, el lugar de trabajo de nuestro usuario, que hará referencia a un registro de la tabla `Companies`. La consulta completa para crear la tabla quedará así:

```sql
CREATE TABLE Users (
    id INTEGER,
    name VARCHAR(255) NOT NULL,
    age INTEGER NOT NULL DEFAULT 18,
    company INTEGER,
    PRIMARY KEY (id)
);
```

Para garantizar, al añadir registros nuevos a la tabla `Users`, que la columna `company` contenga un identificador existente en la tabla `Companies`,
se usa una clave foránea. Su sintaxis es la siguiente:

```sql
FOREIGN KEY (columna [, ...])
REFERENCES tabla_externa (columna_tabla_externa [, ...])
[ON DELETE accion]
[ON UPDATE accion]
```

- `columna` — la columna de esta tabla que hace referencia a otra tabla. En una clave compuesta, las
  columnas se enumeran separadas por comas.
- `tabla_externa` — la tabla a cuyos registros hace referencia la clave foránea.
- `columna_tabla_externa` — la columna de la tabla externa con la que se cotejan los valores, normalmente su clave
  primaria. Debe haber el mismo número de columnas que en `FOREIGN KEY`, y en el mismo
  orden.
- `ON DELETE accion` (opcional) — qué hacer con los registros de esta tabla cuando se elimina el registro al que hacen
  referencia. Valores: `RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT`, `NO ACTION`.
- `ON UPDATE accion` (opcional) — qué hacer con los registros de esta tabla cuando cambia el valor al que hacen
  referencia. Valores: `RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT`, `NO ACTION`.

La consulta completa para crear la tabla con una clave foránea será esta:

```sql
CREATE TABLE Users (
    id INTEGER,
    name VARCHAR(255) NOT NULL,
    age INTEGER NOT NULL DEFAULT 18,
    company INTEGER,
    PRIMARY KEY (id),
    FOREIGN KEY (company) REFERENCES Companies (id)
);
```

Cuando hay claves foráneas, puedes definir cómo se comporta el registro actual cuando se modifica o se elimina el registro al que hace referencia.

```sql
CREATE TABLE Users (
    id INTEGER,
    name VARCHAR(255) NOT NULL,
    age INTEGER NOT NULL DEFAULT 18,
    company INTEGER,
    PRIMARY KEY (id),
    FOREIGN KEY (company) REFERENCES Companies (id)
    ON DELETE RESTRICT ON UPDATE CASCADE
);
```

`ON DELETE RESTRICT` significa que, si intentas eliminar una empresa que tiene datos en la tabla `Users`, la base de datos no te dejará hacerlo:

```sql
ERROR:  update or delete on table "companies" violates foreign key constraint "users_company_fkey" on table "users"
DETAIL:  Key (id)=(1) is still referenced from table "users".
```

Si se hubiera indicado `ON DELETE CASCADE`, al eliminar la empresa se eliminarían todos los usuarios que hacen referencia a ella.

Hay otra opción más: `ON DELETE SET NULL`. Con ella, la base de datos escribirá `NULL` en la columna `company` de todos los usuarios que trabajaban en la empresa eliminada.

`ON UPDATE CASCADE` significa que, si una empresa cambia su identificador, todos los usuarios (`Users`) recibirán el nuevo identificador en la columna `company`.

## Eliminar una tabla

Una tabla se elimina con la sentencia `DROP TABLE`.

```sql
DROP TABLE [IF EXISTS] nombre_tabla;
```

- `IF EXISTS` (palabra clave, opcional) — no devuelve un error si no existe ninguna tabla con ese nombre.
- `nombre_tabla` — la tabla que hay que eliminar junto con todos sus datos.

## Tarea interactiva

Ahora que conoces los fundamentos de la creación de tablas, intenta afianzar lo aprendido con esta tarea interactiva:

La demostración interactiva está disponible [en la lección de SQL Academy](https://sql-academy.org/es/guide/create-table).
