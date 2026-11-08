---
meta:
    title: "Qué es una base de datos: conceptos básicos explicados de forma sencilla"
    description: "Qué son una base de datos y un SGBD, explicado de forma sencilla: cómo se almacenan los datos, en qué se diferencia una base de datos de su sistema de gestión y qué pinta aquí el lenguaje SQL. Primera lección del curso gratuito."
---

# Qué es una base de datos y qué es un SGBD

Antes de empezar a estudiar SQL, vamos a conocer los conceptos básicos de las bases de datos. Así entenderás para qué se usa SQL y en qué entorno se ejecuta.

> Una base de datos es un conjunto de datos almacenados de forma estructurada.

En el fondo, no es más que un almacén de cierta información. Por sí solas, las bases de datos no tendrían mucho interés si no existieran los sistemas de gestión de bases de datos.

> Un sistema de gestión de bases de datos es un conjunto de herramientas de lenguaje y de software que
> da acceso a los datos, permite crearlos, modificarlos y eliminarlos, garantiza
> su seguridad, etc.

Dicho de forma más sencilla, un SGBD es un sistema que te permite crear
bases de datos y manipular la información que contienen.

Este es el esquema más sencillo de trabajo con una base de datos:

![Esquema de trabajo con una base de datos](https://sql-academy.org/static/guidePage/basic-database-concepts/es_schema_of_db_work.png "title")

## Ranking de SGBD

Actualmente, el ranking de sistemas de gestión de bases de datos es el siguiente:

- `Oracle`: SGBD relacional
- `MySQL`: SGBD relacional
- `Microsoft SQL Server`: SGBD relacional
- `PostgreSQL`: SGBD relacional
- `MongoDB`: SGBD orientado a documentos
- `Redis`: almacén de tipo «clave-valor»
- `Snowflake`: SGBD relacional en la nube
- `Elasticsearch`: motor de búsqueda
- `IBM Db2`: SGBD relacional
- `SQLite`: SGBD relacional

Fíjate en que 7 de los 10 SGBD más populares son relacionales. Has hecho bien en elegir precisamente estos para aprender 😉.

Vamos a comprobar si has asimilado el tema. Elige la afirmación correcta:

1. El SGBD no interactúa de ningún modo con la base de datos — Los sistemas de gestión de bases de datos (SGBD) permiten gestionar, modificar y eliminar bases de datos. Así que el SGBD sí interactúa con la base de datos: el esquema de arriba muestra precisamente cómo trabajan juntos.

2. **Respuesta correcta:** El SGBD gestiona los datos almacenados en la base de datos — Una base de datos no es más que un conjunto de datos. Para gestionarlos, efectivamente, hace falta un sistema de gestión de bases de datos.

3. El lenguaje SQL sirve para trabajar con cualquier SGBD — Hay distintos tipos de SGBD y no todos usan el lenguaje de consultas SQL. SQL es el estándar de los SGBD relacionales.
