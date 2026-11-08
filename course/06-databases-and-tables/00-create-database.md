---
meta:
    title: "Crear y eliminar bases de datos: MySQL y PostgreSQL"
    description: "Sintaxis SQL para crear y eliminar bases de datos en MySQL y PostgreSQL: CREATE DATABASE, DROP DATABASE, IF EXISTS e IF NOT EXISTS."
---

# Crear y eliminar bases de datos

Al escribir consultas SQL trabajamos constantemente con tablas. Las tablas, a su vez, se guardan dentro de bases de datos concretas, y de ellas trata este artículo.

## Crear una base de datos

Para crear una base de datos se usa la siguiente sintaxis:

```sql
CREATE DATABASE nombre_base_datos;
```

- `nombre_base_datos` — el nombre de la nueva base de datos.

**MySQL**

En el nombre de una base de datos se suelen usar letras, dígitos y los símbolos «\_» y «$». La longitud máxima del nombre es de 64 caracteres.

Puedes comprobar que la base de datos se ha creado con la sentencia `SHOW DATABASES`.

```sql
SHOW DATABASES;
```

| Database           |
| ------------------ |
| user_table_1       |
| user_table_2       |
| information_schema |
| mysql              |
| performance_schema |
| sys                |

> Ten en cuenta que `SHOW DATABASES`, además de las bases de datos de usuario, muestra también las de sistema: information_schema, mysql, performance_schema, sys.

**PostgreSQL**

Si el nombre de la base de datos se escribe sin comillas dobles, debe empezar por una letra o por el símbolo «\_». A continuación se pueden usar letras, dígitos y los símbolos «\_» y «$». La longitud máxima del nombre es de 63 caracteres.

Puedes comprobar que la base de datos se ha creado con esta consulta SQL:

```sql
SELECT datname FROM pg_database WHERE datistemplate = false;
```

| datname         |
| --------------- |
| user_database_1 |
| user_database_2 |
| postgres        |

> Ten en cuenta que, además de las bases de datos de usuario, PostgreSQL contiene también bases de datos de sistema: postgres, template0, template1.

## Eliminar una base de datos

Una base de datos se elimina con la sentencia `DROP DATABASE`:

```sql
DROP DATABASE nombre_base_datos;
```

- `nombre_base_datos` — la base de datos que hay que eliminar junto con todas sus tablas.

**PostgreSQL**

> No puedes eliminar la base de datos a la que está conectada la sesión actual. La eliminación también fallará si hay otras sesiones activas conectadas a esa base de datos.

**MySQL**

## IF EXISTS e IF NOT EXISTS

Al crear o eliminar una base de datos puede producirse un error: por ejemplo, si ya existe una base de datos con ese nombre o, al contrario, si todavía no se ha creado. Para estos casos se usan las cláusulas `IF EXISTS` e `IF NOT EXISTS`.

Es decir, si queremos crear una base de datos solo en caso de que todavía no exista, se usa la siguiente sintaxis:

```sql
CREATE DATABASE IF NOT EXISTS nombre_base_datos;
```

- `IF NOT EXISTS` (palabra clave) — crea la base de datos solo si todavía no existe ninguna con ese nombre. Si existe, la
  consulta no hace nada y no da error.
- `nombre_base_datos` — el nombre de la nueva base de datos.

Si queremos eliminar una base de datos solo en caso de que exista, se usa la siguiente sintaxis:

```sql
DROP DATABASE IF EXISTS nombre_base_datos;
```

- `IF EXISTS` (palabra clave) — elimina la base de datos solo si existe. Si no, la consulta no hace nada y no da
  error.
- `nombre_base_datos` — la base de datos que hay que eliminar.

**PostgreSQL**

## IF EXISTS

Al eliminar una base de datos puede producirse un error si esa base de datos no existe. En este caso puedes usar la cláusula `IF EXISTS`.

Para eliminar una base de datos puedes usar la cláusula `IF EXISTS`:

```sql
DROP DATABASE IF EXISTS nombre_base_datos;
```

- `IF EXISTS` (palabra clave) — elimina la base de datos solo si existe. Si no, la consulta no hace nada y no da
  error.
- `nombre_base_datos` — la base de datos que hay que eliminar.

## Ponte a prueba

En la base de datos `shop` hay tablas con datos. ¿Qué pasará al ejecutar esta consulta?

```sql
DROP DATABASE shop;
```

1. La consulta terminará con un error: primero hay que eliminar las tablas — No hace falta vaciar la base de datos antes: DROP DATABASE la elimina junto con todas sus tablas.

2. **Respuesta correcta:** La base de datos se eliminará con todas sus tablas y datos — DROP DATABASE elimina la base de datos entera. Después, las tablas y los datos solo se pueden recuperar de una copia de seguridad.

3. Se eliminarán las tablas, pero la base de datos seguirá ahí, vacía — DROP DATABASE no elimina solo el contenido, sino también la propia base de datos: después de la consulta ya no aparecerá en la lista de bases de datos.

En el servidor no existe ninguna base de datos `shop`. ¿Qué pasará al ejecutar esta consulta?

```sql
DROP DATABASE IF EXISTS shop;
```

1. La consulta terminará con un error porque la base de datos no existe — Así se comporta DROP DATABASE sin IF EXISTS. La cláusula IF EXISTS sirve precisamente para evitar este error.

2. **Respuesta correcta:** La consulta no hará nada ni dará error — IF EXISTS elimina la base de datos solo si existe; si no, se salta la eliminación sin dar error.

3. Se creará una base de datos shop vacía — DROP DATABASE nunca crea bases de datos, e IF EXISTS solo comprueba si la base de datos existe antes de eliminarla.
