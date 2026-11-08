---
meta:
    title: "Vistas (VIEW) en SQL: MySQL y PostgreSQL"
    description: "Sintaxis para crear vistas en MySQL y PostgreSQL, cómo funcionan las vistas y para qué sirven."
---

# Vistas, VIEW

Las aplicaciones bien diseñadas suelen ofrecer una interfaz pública y ocultar los detalles de implementación, lo que permite cambiar el diseño sin afectar a los usuarios finales.

Al diseñar tu base de datos puedes conseguir un resultado parecido: cierras el acceso a las tablas y das acceso a los datos solo a través de un conjunto de vistas.

En este artículo veremos qué son las vistas, cómo se crean y para qué pueden ser útiles.

## Qué es una vista

> Una vista es un objeto de la base de datos que representa el resultado de una consulta a la base de datos, definida con la sentencia `SELECT`, en el momento en que se accede a la vista.

A las vistas a veces se las llama «tablas virtuales». Esto se debe a que, para el usuario, una vista parece una tabla, pero en realidad no almacena datos, sino que los extrae de otras tablas en el momento del acceso.

Si los datos de la tabla base cambian, el usuario obtiene los datos actualizados al acceder a la vista que usa esa tabla. Además, las vistas no guardan en caché los resultados que obtienen de las tablas.

## Ejemplo de creación de una vista

Como ejemplo sencillo, supongamos que quieres ocultar parcialmente las direcciones de correo electrónico de la tabla de usuarios (`Users`).

Diagrama ER de la base de datos Airbnb: [abrir en SQL Academy](https://sql-academy.org/es/guide/view).

Esto puede ser útil, por ejemplo, si la política de tu empresa no permite que todo el mundo use la información confidencial de los usuarios. Así que, en lugar de permitir el acceso directo a la tabla de usuarios (`Users`), defines una vista llamada `ViewUsers` y exiges que todos la usen para acceder a los datos de los usuarios.

**MySQL**

Este es un ejemplo de definición de esa vista:

```sql
CREATE VIEW ViewUsers AS
    SELECT id,
           name,
           CONCAT(SUBSTR(email, 1, 2), '****', SUBSTR(email, -4)) AS email
FROM Users;
```

**PostgreSQL**

Este es un ejemplo de definición de esa vista:

```sql
CREATE VIEW ViewUsers AS
    SELECT id,
           name,
           CONCAT(SUBSTR(email, 1, 2), '****', RIGHT(email, 4)) AS email
FROM Users;
```

En una consulta SQL, una vista tiene el mismo aspecto y se usa igual que una tabla normal:

```sql
SELECT * FROM ViewUsers;
```

| id  | name                 | email          |
| --- | -------------------- | -------------- |
| 1   | Bruce Willis         | ba\*\*\*\*.com |
| 2   | George Clooney       | te\*\*\*\*.com |
| 3   | Kevin Costner        | me\*\*\*\*.com |
| 4   | Donald Sutherland    | ra\*\*\*\*.net |
| 5   | Jennifer Lopez       | ba\*\*\*\*.com |
| 6   | Ray Liotta           | jd\*\*\*\*.net |
| 7   | Samuel L. Jackson    | mo\*\*\*\*.com |
| 8   | Nikole Kidman        | ok\*\*\*\*.com |
| 9   | Alan Rickman         | ka\*\*\*\*.net |
| 10  | Kurt Russell         | ga\*\*\*\*.com |
| 11  | Harrison Ford        | ko\*\*\*\*.com |
| 12  | Russell Crowe        | gl\*\*\*\*.net |
| 13  | Steve Martin         | ne\*\*\*\*.com |
| 14  | Michael Caine        | dm\*\*\*\*.com |
| 15  | Angelina Jolie       | ch\*\*\*\*.net |
| 16  | Mel Gibson           | ro\*\*\*\*o.ca |
| 17  | Michael Douglas      | ti\*\*\*\*.com |
| 18  | John Travolta        | wa\*\*\*\*.com |
| 19  | Sylvester Stallone   | ko\*\*\*\*.com |
| 20  | Tommy Lee Jones      | sz\*\*\*\*.com |
| 21  | Catherine Zeta-Jones | fl\*\*\*\*.com |
| 22  | Antonio Banderas     | sa\*\*\*\*.net |
| 23  | Kim Basinger         | ja\*\*\*\*.net |
| 24  | Sam Neill            | cl\*\*\*\*.com |
| 25  | Hideo Kojima         | ad\*\*\*\*.org |
| 26  | ClINT Eastwood       | fr\*\*\*\*.net |
| 27  | Brad Pitt            | ke\*\*\*\*.net |
| 28  | Johnny Depp          | cg\*\*\*\*o.ca |
| 29  | Pierce Brosnan       | tr\*\*\*\*.com |
| 30  | Sean Connery         | js\*\*\*\*.com |
| 31  | Bruce Willis         | ke\*\*\*\*.com |
| 32  | Mullah Omar          | jg\*\*\*\*.com |
| 33  | Vasanta Roberta      | ro\*\*\*\*.com |

**MySQL**

Si quieres saber qué columnas hay disponibles en la vista, puedes usar la sentencia `DESCRIBE`:

```sql
DESCRIBE ViewUsers;
```

| Field | Type        | Null | Key | Default | Extra |
| ----- | ----------- | ---- | --- | ------- | ----- |
| id    | int         | NO   |     | \<NULL> |       |
| name  | varchar(32) | NO   |     | \<NULL> |       |
| email | varchar(38) | YES  |     | \<NULL> |       |

**PostgreSQL**

Si quieres saber qué columnas hay disponibles en la vista, puedes hacer una consulta a `information_schema`:

```sql
SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_name = 'viewusers';
```

## Sintaxis general de una vista

**MySQL**

```sql
CREATE [OR REPLACE]
VIEW nombre_vista [(campo_vista [, ...])]
AS expresion_select;
```

- `OR REPLACE` (palabra clave, opcional) — si ya existe una vista con ese nombre, se sustituye por la nueva. Sin `OR REPLACE`,
  intentar crear una vista con un nombre ya ocupado termina con un error.
- `nombre_vista` — el nombre de la nueva vista. Con él te refieres a la vista en las consultas, igual que
  a una tabla.
- `campo_vista` (opcional) — los nombres de las columnas de la vista. Si no los indicas, las columnas toman los
  nombres de la consulta `SELECT`.
- `expresion_select` (subconsulta) — la consulta `SELECT` cuyo resultado muestra la vista.

**PostgreSQL**

```sql
CREATE [OR REPLACE] VIEW nombre_vista [(campo_vista [, ...])]
AS expresion_select;
```

- `OR REPLACE` (palabra clave, opcional) — si ya existe una vista con ese nombre, se sustituye por la nueva. Sin `OR REPLACE`,
  intentar crear una vista con un nombre ya ocupado termina con un error. La nueva
  consulta debe devolver las mismas columnas en el mismo orden; solo puedes añadir
  columnas nuevas al final.
- `nombre_vista` — el nombre de la nueva vista. Con él te refieres a la vista en las consultas, igual que
  a una tabla.
- `campo_vista` (opcional) — los nombres de las columnas de la vista. Si no los indicas, las columnas toman los
  nombres de la consulta `SELECT`.
- `expresion_select` (subconsulta) — la consulta `SELECT` cuyo resultado muestra la vista.

## Para qué sirven las vistas

### Simplificar consultas complejas

Las vistas se usan para simplificar consultas complejas y crear una capa de abstracción entre el usuario y la base de datos. Pueden ocultar la complejidad de la estructura de datos y ofrecer una interfaz simplificada para acceder a los datos.

### Mejorar el rendimiento

**MySQL**

Crear vistas que encapsulan consultas complejas puede ayudar a optimizar la ejecución de esas consultas. Esto puede hacer que las consultas se ejecuten más rápido y mejorar el rendimiento general de la base de datos.

**PostgreSQL**

Crear vistas que encapsulan consultas complejas puede ayudar a optimizar la ejecución de esas consultas. PostgreSQL admite vistas materializadas (`MATERIALIZED VIEW`), que almacenan físicamente los resultados de la consulta y se actualizan periódicamente, lo que puede mejorar mucho el rendimiento de las consultas complejas.

### Garantizar la seguridad

Las vistas se pueden usar para proteger los datos confidenciales. Al crear vistas que limitan el acceso a determinadas columnas o filas, los administradores pueden restringir el acceso a la información sensible. Esto ayuda a garantizar que solo los usuarios autorizados tengan acceso a los datos confidenciales.

## Conclusiones

Las vistas son una herramienta importante de SQL que permite simplificar consultas complejas, estandarizar el acceso a los datos, mejorar el rendimiento y garantizar la seguridad de los datos.

Vamos a comprobar si has asimilado el tema: elige la afirmación correcta para la pregunta «¿Qué es una vista en una base de datos?»

1. **Respuesta correcta:** Una tabla virtual que no almacena datos, sino que los extrae de otras tablas al acceder a ella. — Efectivamente, una vista en una base de datos es una tabla virtual que no almacena datos por sí misma, sino que los extrae de otras tablas al acceder a ella.

2. Una tabla física que almacena datos de forma permanente. — No, una vista no es una tabla física que almacena datos de forma permanente. Es una tabla virtual que extrae los datos de otras tablas al acceder a ella. Las vistas no almacenan datos por sí mismas, sino que dan acceso a datos que ya están guardados en otras tablas.

3. Una interfaz para que los usuarios accedan directamente a la base de datos. — No, una vista no es una interfaz para que los usuarios accedan directamente a la base de datos. Oculta los detalles de implementación y ofrece una interfaz simplificada para acceder a los datos. Los usuarios acceden a la vista, no directamente a la base de datos.

4. Una tabla temporal que se usa para manipular datos. — No, una vista no es una tabla temporal que se usa para manipular datos. Es una tabla virtual que extrae los datos de otras tablas al acceder a ella. Las vistas no se usan para modificar datos, sino para ofrecer un acceso cómodo a ellos.
