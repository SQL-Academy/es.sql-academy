---
meta:
    title: "Programador de eventos en SQL: MySQL EVENT y PostgreSQL pg_cron"
    description: "Guía completa para crear eventos en MySQL y tareas de pg_cron en PostgreSQL. Aprende a usar el programador de eventos de MySQL (EVENT) y pg_cron para limpiar datos, actualizar estadísticas y generar informes de forma programada. Ejemplos de código y consejos prácticos."
---

# Programador de eventos

En las aplicaciones reales es habitual tener que ejecutar ciertas acciones de forma automática y según un horario: limpiar registros antiguos, actualizar estadísticas, generar informes.

**MySQL**

Para este tipo de tareas, MySQL ofrece el mecanismo de **eventos programados**.

> **Un evento** es una tarea que la propia base de datos lanza según un horario. Tú lo configuras y funciona solo.

Los eventos de MySQL se parecen al programador de tareas del sistema operativo: creas la tarea una vez y la base de datos la ejecuta automáticamente según el horario.

**PostgreSQL**

Para este tipo de tareas, en PostgreSQL se usa la extensión **pg_cron**. Permite crear tareas programadas con la sintaxis de cron (como en los sistemas Unix).

## Cuándo resulta útil

**MySQL**

Los eventos programados ayudan a automatizar tareas como estas:

**PostgreSQL**

Con pg_cron puedes automatizar:

- **Limpieza de datos**: eliminar registros de log obsoletos o datos temporales
- **Actualización de estadísticas**: recalcular datos agregados para la analítica
- **Generación de informes**: crear automáticamente informes periódicos
- **Mantenimiento de datos**: mover registros a tablas de archivo y otras operaciones rutinarias

## Cómo activar el programador

**MySQL**

Antes de crear eventos, tienes que asegurarte de que el programador de eventos está activado:

```sql
SHOW VARIABLES LIKE 'event_scheduler';
```

Si el programador está desactivado, actívalo:

```sql
SET GLOBAL event_scheduler = ON;
```

Este comando cambia el ajuste hasta el siguiente reinicio del servidor y requiere permiso para modificar variables globales del sistema. Para activar el programador de forma permanente se usa la configuración del servidor o `SET PERSIST`, si el comando está disponible en tu versión de MySQL.

**PostgreSQL**

Primero hay que instalar pg_cron en el servidor, añadirlo a `shared_preload_libraries` y reiniciar PostgreSQL. Después, la extensión se crea en la base de datos:

```sql
CREATE EXTENSION IF NOT EXISTS pg_cron;
```

> **Importante:** De la instalación y la creación de la extensión suele encargarse el administrador. A los usuarios normales se les puede permitir crear tareas con el comando `GRANT USAGE ON SCHEMA cron TO user_name;`. En los servicios en la nube, la forma de activar pg_cron depende del proveedor.

## Ejecución única

**MySQL**

Empecemos por lo más sencillo: un evento que se ejecutará una sola vez en un momento determinado:

**PostgreSQL**

Empecemos por lo más sencillo: una tarea que se ejecutará una sola vez en un momento determinado:

**MySQL**

```sql
CREATE EVENT cleanup_old_logs
ON SCHEDULE AT CURRENT_TIMESTAMP + INTERVAL 1 DAY
DO
    DELETE FROM logs WHERE created_at < NOW() - INTERVAL 30 DAY;
```

24 horas después de crearse, este evento eliminará los registros de log con más de 30 días de antigüedad.

**Analicemos la sintaxis:**

- `CREATE EVENT cleanup_old_logs`: creamos un evento llamado `cleanup_old_logs`
- `ON SCHEDULE AT`: indicamos cuándo debe ejecutarse el evento
- `CURRENT_TIMESTAMP + INTERVAL 1 DAY`: momento de ejecución (dentro de 1 día)
- `DO`: cuerpo del evento, que puede ser una sentencia SQL simple o una sentencia compuesta `BEGIN ... END`

**PostgreSQL**

pg_cron no tiene un tipo de horario específico para una ejecución única. Para eso se usa un programador externo de la aplicación o se crea una tarea temporal que se elimina después de ejecutarse.

Por ejemplo, esta tarea borrará los registros de log antiguos la próxima vez que lleguen las 3:00 y después se eliminará a sí misma:

```sql
SELECT cron.schedule(
    'cleanup_old_logs_once',
    '0 3 * * *',
    $command$
    DO $$
    BEGIN
        DELETE FROM logs WHERE created_at < NOW() - INTERVAL '30 days';
        PERFORM cron.unschedule('cleanup_old_logs_once');
    END;
    $$;
    $command$
);
```

Normalmente, el horario `'0 3 * * *'` lanza la tarea todos los días a las 3:00. Pero tras la primera ejecución la tarea llama a `cron.unschedule()` con su propio nombre, así que no volverá a ejecutarse.

## Ejecución periódica

**MySQL**

Lo más habitual es que los eventos tengan que ejecutarse periódicamente: cada día, cada hora o cada minuto:

**PostgreSQL**

Lo más habitual es que las tareas tengan que ejecutarse periódicamente: cada día, cada hora o cada minuto:

**MySQL**

```sql
CREATE EVENT update_statistics
ON SCHEDULE EVERY 1 HOUR
DO
BEGIN
    UPDATE product_stats SET
        total_sales = (SELECT SUM(amount) FROM orders WHERE product_id = product_stats.product_id),
        last_updated = NOW();
END;
```

Este evento actualizará las estadísticas de ventas cada hora.

**Analicemos la sintaxis:**

- `ON SCHEDULE EVERY 1 HOUR`: ejecutar cada hora
- `BEGIN ... END`: sentencia compuesta a la que puedes añadir varias sentencias SQL si hace falta

**Opciones de intervalo:**

- `EVERY 1 MINUTE`: cada minuto
- `EVERY 1 HOUR`: cada hora
- `EVERY 1 DAY`: cada día
- `EVERY 1 WEEK`: cada semana
- `EVERY 1 MONTH`: cada mes
- `EVERY 30 SECOND`: cada 30 segundos

**PostgreSQL**

```sql
SELECT cron.schedule(
    'cleanup_old_logs',
    '0 3 * * *',
    'DELETE FROM logs WHERE created_at < NOW() - INTERVAL ''30 days'''
);
```

Esta tarea se ejecutará todos los días a las 3:00 y eliminará los registros de log con más de 30 días de antigüedad.

**Analicemos la sintaxis:**

- `cron.schedule()`: función para crear una tarea programada
- `'cleanup_old_logs'`: nombre de la tarea
- `'0 3 * * *'`: horario en formato cron (minuto, hora, día del mes, mes, día de la semana)
- el último parámetro: el comando SQL que se ejecutará

**Formato del horario cron:**

![Formato del horario cron](https://sql-academy.org/static/guidePage/scheduled-events/cron_schedule_es.png "Formato del horario cron")

```sql
SELECT cron.schedule(
    'update_statistics_hourly',
    '0 * * * *',
    $$
    UPDATE product_stats SET
        total_sales = (SELECT SUM(amount) FROM orders WHERE product_id = product_stats.product_id),
        last_updated = NOW()
    $$
);
```

Esta tarea actualizará las estadísticas de ventas cada hora (al principio de cada hora).

**Ejemplos de horarios:**

- `'*/5 * * * *'`: cada 5 minutos
- `'0 * * * *'`: cada hora (en punto)
- `'0 0 * * *'`: todos los días a medianoche
- `'0 0 * * 0'`: todos los domingos a medianoche
- `'0 9 1 * *'`: el día 1 de cada mes a las 9:00
- `'30 seconds'`: cada 30 segundos en pg_cron 1.5 y posteriores

El intervalo en segundos se indica como una cadena aparte, no como un sexto campo de la expresión cron. pg_cron admite valores de 1 a 59 segundos.

## Limitar el periodo de ejecución

**MySQL**

A veces necesitas que un evento funcione solo durante un periodo determinado.

**PostgreSQL**

A veces necesitas que una tarea funcione solo durante un periodo determinado.

**MySQL**

```sql
CREATE EVENT temporary_log_cleanup
ON SCHEDULE EVERY 1 DAY
STARTS CURRENT_TIMESTAMP
ENDS CURRENT_TIMESTAMP + INTERVAL 30 DAY
DO
    DELETE FROM logs WHERE created_at < NOW() - INTERVAL 30 DAY;
```

Este evento eliminará los logs obsoletos una vez al día durante 30 días.

**Elementos nuevos:**

- `STARTS`: inicio del periodo de vigencia del evento
- `ENDS`: fin del periodo de vigencia del evento

Después de `ENDS`, el evento dejará de ejecutarse y, por defecto, se eliminará. Para conservar su definición, hay que añadir `ON COMPLETION PRESERVE` al crearlo.

**PostgreSQL**

En el horario de pg_cron no se puede indicar una fecha en la que la tarea termine automáticamente. Por ejemplo, una tarea que limpie los logs a diario durante los próximos 30 días se crea con un horario normal:

```sql
SELECT cron.schedule(
    'temporary_log_cleanup',
    '0 0 * * *',
    $$DELETE FROM logs WHERE created_at < NOW() - INTERVAL '30 days'$$
);
```

Para que la tarea se detenga sola, se usa el mismo truco que en el ejemplo de ejecución única: se crea la tarea `stop_temporary_log_cleanup` para una fecha dentro de 30 días. Su comando tiene este aspecto:

```sql
DO $$
BEGIN
    PERFORM cron.unschedule('temporary_log_cleanup');
    PERFORM cron.unschedule('stop_temporary_log_cleanup');
END;
$$;
```

La primera llamada elimina la tarea de limpieza y la segunda, la tarea auxiliar. En el horario de la tarea auxiliar se indican el minuto, la hora, el día y el mes de la fecha que llegará dentro de 30 días.

## Ver el horario

**MySQL**

Para ver todos los eventos creados:

```sql
SHOW EVENTS;
```

Para ver los eventos de una base de datos concreta:

```sql
SHOW EVENTS FROM your_database_name;
```

**PostgreSQL**

Para ver las tareas programadas a las que tiene acceso el usuario actual:

```sql
SELECT * FROM cron.job;
```

Un usuario normal solo ve sus propias tareas. Un superusuario o un rol con el atributo `BYPASSRLS` puede ver también las tareas de otros usuarios.

Para ver el historial de ejecución de las tareas:

```sql
SELECT * FROM cron.job_run_details
ORDER BY start_time DESC
LIMIT 10;
```

## Gestionar el horario

**MySQL**

**Desactivar un evento temporalmente:**

```sql
ALTER EVENT cleanup_old_logs DISABLE;
```

**Activar un evento:**

```sql
ALTER EVENT cleanup_old_logs ENABLE;
```

**Cambiar el horario de un evento:**

```sql
ALTER EVENT cleanup_old_logs
ON SCHEDULE EVERY 2 HOUR;
```

**Eliminar un evento:**

```sql
DROP EVENT IF EXISTS cleanup_old_logs;
```

**PostgreSQL**

**Eliminar una tarea programada:**

```sql
SELECT cron.unschedule('cleanup_old_logs');
```

O por el ID de la tarea:

```sql
SELECT cron.unschedule(42);  -- donde 42 es el jobid de la tabla cron.job
```

**Modificar una tarea:**

El horario, el comando y el estado de actividad de una tarea existente se pueden cambiar con `cron.alter_job()`:

```sql
SELECT cron.alter_job(
    42,
    schedule := '0 */2 * * *'
);
```

Aquí `42` es el `jobid` de la tarea en la tabla `cron.job`.

**MySQL**

## Aspectos importantes al trabajar con eventos

**PostgreSQL**

## Aspectos importantes al trabajar con tareas de pg_cron

**MySQL**

1. **Permisos**: para crear eventos necesitas el privilegio `EVENT`.

2. **Zona horaria**: el horario se interpreta según el valor de `time_zone` de la sesión actual en el momento de crear o modificar el evento. MySQL guarda esa zona horaria junto con el evento.

3. **Ejecuciones simultáneas**: si un evento tarda más que su intervalo, MySQL puede lanzar varias instancias a la vez. Si hace falta evitarlo, usa un bloqueo u otra protección contra la ejecución en paralelo.

4. **Rendimiento**: la frecuencia adecuada depende del coste de la operación y de la carga de la base de datos, no de un intervalo mínimo universal.

**PostgreSQL**

1. **Permisos**: normalmente un superusuario instala la extensión y, después, a los usuarios normales se les puede conceder `USAGE` sobre el esquema `cron`. La tarea se ejecuta con los permisos del usuario que la creó.

2. **Zona horaria**: las expresiones cron usan el ajuste `cron.timezone`, que por defecto es `GMT`. Puedes comprobar el valor actual con el comando `SHOW cron.timezone;`.

3. **Intervalos**: pg_cron 1.5 y posteriores admiten intervalos de 1 a 59 segundos. La frecuencia debe elegirse teniendo en cuenta el coste de la tarea y la carga.

4. **Ejecuciones simultáneas**: pg_cron no lanza a la vez varias instancias de la misma tarea. Si llega la hora de la siguiente ejecución mientras la tarea sigue en marcha, esa nueva ejecución se pone en cola.

5. **Registro de ejecuciones**: con el ajuste `cron.log_run` activado, la información sobre las ejecuciones se guarda en la tabla `cron.job_run_details`. Por defecto, este registro está activado.

## Autoevaluación

**MySQL**

¿Cuál es el intervalo mínimo que puedes usar para eventos recurrentes?

1. **Respuesta correcta:** Los eventos se pueden ejecutar cada segundo — MySQL permite indicar \`EVERY 1 SECOND\`. En la práctica, la frecuencia se elige según la duración de la operación y la carga de la base de datos.

2. El intervalo mínimo es de 1 minuto — En la práctica se usa a menudo un intervalo de un minuto, pero técnicamente MySQL permite ejecutar eventos cada segundo.

3. El intervalo mínimo es de 1 hora — Para algunas tareas basta con ejecutarlas una vez por hora, pero es una recomendación para un caso concreto, no una limitación del programador.

**PostgreSQL**

¿Cuál es el intervalo mínimo que puedes usar para tareas recurrentes?

1. **Respuesta correcta:** Las tareas se pueden ejecutar cada segundo — pg_cron 1.5 y posteriores aceptan intervalos como \`1 second\`. En la práctica, la frecuencia se elige según la duración de la tarea y la carga de la base de datos.

2. El intervalo mínimo es de 1 minuto — Una expresión cron normal de cinco campos tiene precisión de minutos, pero pg_cron 1.5 y posteriores admiten además intervalos en segundos.

3. El intervalo mínimo es de 1 hora — Para algunas tareas basta con ejecutarlas una vez por hora, pero es una recomendación para un caso concreto, no una limitación de pg_cron.

**MySQL**

Los eventos programados son una herramienta muy potente para automatizar tareas rutinarias en la base de datos. Ayudan a mantener los datos limpios, actualizar estadísticas y realizar operaciones de mantenimiento sin intervención de los desarrolladores. 🚀

**PostgreSQL**

Las tareas programadas son una herramienta muy potente para automatizar tareas rutinarias en la base de datos. Ayudan a mantener los datos limpios, actualizar estadísticas y realizar operaciones de mantenimiento sin intervención de los desarrolladores. 🚀
