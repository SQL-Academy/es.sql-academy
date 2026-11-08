---
meta:
    title: "Transacciones: MySQL y PostgreSQL"
    description: "Descubre la importancia de las transacciones en la gestión de bases de datos MySQL y PostgreSQL y cómo garantizan que las aplicaciones funcionen de forma fiable. Aprende por qué las transacciones son imprescindibles para mantener la integridad de los datos y cómo ayudan a evitar errores cuando muchos usuarios acceden a la vez."
---

# Transacciones

Si los servidores de bases de datos funcionaran sin fallos el 100 % del tiempo, si los usuarios siempre dejaran que los programas terminaran de ejecutarse y si las aplicaciones siempre acabaran sin errores fatales que detuvieran su ejecución, no habría nada que comentar sobre el acceso simultáneo a una base de datos.

Sin embargo, una situación tan ideal no es realista, así que tenemos que ver los mecanismos que permiten que muchos usuarios trabajen con los mismos datos. Uno de los elementos clave para resolver este problema es la transacción.

> Una transacción es una secuencia de operaciones con la base de datos que se ejecutan como una sola unidad.

En este bloque hablaremos de las transacciones, que permiten agrupar varias sentencias SQL y garantizan que, o bien todas las sentencias se ejecutan correctamente, o bien no se ejecuta ninguna.

## Ponte a prueba

¿Qué garantiza una transacción?

1. Las consultas dentro de una transacción no pueden fallar — Una transacción no evita los errores. Si una consulta falla, la transacción se puede deshacer entera para que en la base de datos no quede solo una parte de sus cambios.

2. **Respuesta correcta:** Los cambios de la transacción se guardan todos juntos o no se guarda ninguno — Una transacción ejecuta sus operaciones como una sola unidad, así que en la base de datos no puede quedar solo una parte de sus cambios.

3. Hasta que la transacción termine, los demás usuarios no pueden leer las tablas — Una transacción, por sí sola, no impide el acceso a tablas enteras. Cómo trabajan los demás usuarios con los datos que modifica una transacción depende de los bloqueos, que veremos en la siguiente lección.
