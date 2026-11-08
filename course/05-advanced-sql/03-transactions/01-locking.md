---
meta:
    title: "Bloqueos en el SGBD: MySQL y PostgreSQL"
    description: "Entiende los bloqueos en MySQL y PostgreSQL: cómo los distintos tipos de bloqueo controlan el acceso simultáneo a los datos y garantizan que las transacciones se procesen correctamente. Conoce los distintos niveles de granularidad de los bloqueos, de tablas a filas, y su impacto en el rendimiento y la consistencia de los datos de tu base de datos."
---

# Bloqueos en el SGBD

Los sistemas de gestión de bases de datos permiten a un usuario obtener y modificar datos.
Sin embargo, hoy en día miles de personas pueden hacer cambios en una base de datos al mismo tiempo.
Si los usuarios se dedican sobre todo a leer datos, esa carga no supone un gran problema para el servidor de base de datos.
Pero si algunos usuarios añaden o modifican datos a la vez, el servidor tiene que resolver tareas
mucho más complejas.

Imagina que estás preparando un informe financiero que resume las ventas diarias de una tienda durante una semana.
Mientras trabajas en el informe, ocurren a la vez estas operaciones:

- Un cliente compra un artículo.
- Otro cliente devuelve un artículo defectuoso y recibe el reembolso.
- La tienda recibe un nuevo lote de mercancía.

Es decir, mientras elaboras tu informe, varios usuarios están modificando la información de la base de datos.
Entonces, ¿qué cifras deberían aparecer en el informe?

La respuesta depende de cómo gestione los bloqueos tu servidor.

## Bloqueo

Un bloqueo es un mecanismo que restringe el acceso a los datos para garantizar que las transacciones se procesen correctamente.

Los servidores de bases de datos usan bloqueos para controlar el acceso simultáneo a los datos: mientras una transacción trabaja con unos datos,
las demás transacciones no pueden modificarlos.

Cuando unos datos de la base están bloqueados, los demás usuarios que quieran leerlos o modificarlos
tienen que esperar a que se libere el bloqueo.

### Granularidad de los bloqueos

Hay varias estrategias sobre cómo bloquear exactamente un recurso.
El servidor puede aplicar el bloqueo en uno de tres niveles distintos, o granularidades.

- **Bloqueo de tabla.** Mientras dura el cambio, toda la tabla queda bloqueada para los demás
- **Bloqueo de página.** Solo esperan quienes caen en el mismo segmento de memoria (de 2 a 16 KB)
- **Bloqueo de fila.** Solo espera quien modifica esa misma fila

Cada uno de estos enfoques tiene sus ventajas e inconvenientes.
Bloquear una tabla entera lleva poco tiempo, pero cuando hay muchos usuarios puede provocar esperas largas.
Bloquear filas exige más trabajo adicional,
pero a cambio permite que varios usuarios modifiquen la misma tabla a la vez,
siempre que trabajen con filas distintas.

**MySQL**

MySQL puede usar bloqueos de tabla, de página o de fila según el motor de almacenamiento que elijas.
Por defecto, MySQL usa el motor de almacenamiento InnoDB, que admite bloqueos de fila.

**PostgreSQL**

PostgreSQL usa el control de concurrencia multiversión (MVCC) y trabaja por defecto con bloqueos de fila.

Antes de pasar al siguiente artículo, sobre las transacciones, comprobemos qué tal has entendido esta lección.

**¿Para qué sirven los bloqueos en un SGBD?**

1. **Respuesta correcta:** Los bloqueos en un SGBD sirven para controlar el acceso simultáneo a los recursos de datos. — El objetivo principal de los bloqueos en las bases de datos es evitar conflictos de acceso y garantizar la integridad de los datos bloqueando temporalmente el acceso a ellos.

2. Los bloqueos en un SGBD sirven para que el servidor de base de datos funcione más rápido. — Esta respuesta es incorrecta, porque los bloqueos añaden cierto retraso al acceso a los datos en lugar de acelerarlo. Son necesarios para evitar conflictos y mantener la integridad de los datos, lo que a veces puede provocar retrasos en el procesamiento de las consultas.

3. Los bloqueos en un SGBD sirven para ejecutar muchas sentencias SQL como una sola operación lógica. — Esta respuesta es incorrecta, porque los bloqueos no están necesariamente relacionados con ejecutar varias sentencias SQL como una sola operación. Más bien garantizan un acceso coherente a los datos cuando varios usuarios los modifican a la vez.
