---
meta:
    title: "Introducción a SQL"
    description: "Definición del lenguaje SQL. Dialectos (extensiones) de SQL. Diferencias entre T-SQL, PL/SQL y PL/pgSQL."
---

# Introducción a SQL

> SQL (Structured Query Language, lenguaje de consulta estructurado) es un lenguaje que se usa como forma eficaz de guardar datos,
> buscar partes de ellos, actualizarlos, extraerlos y eliminarlos de una base de datos.

Con los sistemas de gestión de bases de datos relacionales te comunicas precisamente en SQL. Con él se realizan todas las operaciones básicas con bases de datos:

**Datos**

- `SELECT` — Extraer datos de una base de datos
- `INSERT` — Insertar registros en una base de datos
- `UPDATE` — Actualizar registros de una base de datos
- `DELETE` — Eliminar registros de una base de datos

**Estructura**

- `CREATE DATABASE` — Crear nuevas bases de datos
- `CREATE TABLE` — Crear nuevas tablas en una base de datos

**Lógica y acceso**

- `CREATE PROCEDURE` — Crear procedimientos almacenados
- `CREATE VIEW` — Crear vistas
- `GRANT` — Conceder permisos sobre tablas, procedimientos y vistas

## Dialectos de SQL (extensiones de SQL)

SQL es un lenguaje universal para todos los sistemas de gestión de bases de datos relacionales, pero muchos SGBD introducen
sus propios cambios en el lenguaje y, con ello, se apartan del estándar. Estas variantes se llaman dialectos o extensiones del lenguaje.

Aquí tienes algunos de ellos. Como ejemplo, veamos cómo se seleccionan las 3 primeras filas en cada uno de estos SGBD.

| Dialecto | SGBD                 | Ejemplo             |
| -------- | -------------------- | ------------------- |
| T-SQL    | Microsoft SQL Server | `SELECT TOP 3 name` |
| PL/SQL   | Oracle Database      | `WHERE ROWNUM <= 3` |
| MySQL    | MySQL                | `name LIMIT 3`      |
| PL/pgSQL | PostgreSQL           | `name LIMIT 3`      |

### ¿Qué dialecto aprender?

Si solo sabes que necesitas aprender SQL, empieza por el SQL estándar.
Pero si ya sabes con qué base de datos concreta vas a trabajar, probablemente lo mejor sea aprender directamente su dialecto y tener presente
que las distintas bases de datos pueden usar una sintaxis ligeramente diferente.

En nuestro curso puedes elegir entre MySQL y PostgreSQL, las dos soluciones más populares.
Elige una de ellas ahora mismo y todos los ejemplos y tareas del curso se adaptarán a tu elección:

**MySQL**

- El clásico de la web: fácil para empezar y presente en todas partes
- El SGBD de código abierto más extendido del mundo
- Lo usan WordPress, YouTube y Booking.com

**PostgreSQL**

- Potencia y rigor: el SGBD favorito de las startups
- Sintaxis rica y fiel al estándar SQL
- Lo eligen Instagram, Spotify y Reddit

Puedes cambiar de SGBD en cualquier momento: aquí mismo, en el menú que se abre con el engranaje de la cabecera del sitio o en el editor de código.
