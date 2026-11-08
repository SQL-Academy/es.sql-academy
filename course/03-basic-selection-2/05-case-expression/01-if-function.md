---
meta:
    title: "Lógica condicional en SQL: funciones IFNULL y NULLIF"
    description: "Lógica condicional en SQL: la función IF en MySQL y funciones adicionales en PostgreSQL (COALESCE, NULLIF)"
---

**MySQL**

# La función condicional IF

En la lección anterior vimos la expresión `CASE` para implementar lógica condicional en SQL.
Sin embargo, no es el único mecanismo con el que puedes crear ramificaciones en una consulta.
Ha llegado el momento de fijarnos en la función `IF`.

## Sintaxis de IF

```sql
IF(condicion, valor_si_verdadero, valor_si_falso)
```

- `condicion` — la expresión lógica que se comprueba, por ejemplo `price > 100`.
- `valor_si_verdadero` — el valor que devuelve `IF` si la condición es verdadera.
- `valor_si_falso` — el valor que devuelve `IF` si la condición es falsa o `NULL`.

**PostgreSQL**

# Funciones adicionales de lógica condicional

En la lección anterior estudiamos la expresión `CASE` para implementar lógica condicional en SQL.
PostgreSQL ofrece funciones adicionales que simplifican el trabajo con la lógica condicional en casos especiales.
Estas funciones son especialmente útiles para trabajar con valores `NULL` y escribir código más legible.

## Funciones de lógica condicional

Además de la expresión universal `CASE`, PostgreSQL ofrece:

1. **Función COALESCE**: para trabajar con valores `NULL`
2. **Función NULLIF**: para casos especiales con `NULL`

Estas funciones forman parte del estándar SQL y hacen el código más legible en determinadas situaciones.

### Ejemplos

**MySQL**

- Una comparación sencilla de dos números. Como 10 no es mayor que 20, la función devuelve 'FALSE'.

    ```sql
    SELECT IF(10 > 20, 'TRUE', 'FALSE');
    ```

    | IF(10 > 20, "TRUE", "FALSE") |
    | ---------------------------- |
    | FALSE                        |

**PostgreSQL**

- Un ejemplo sencillo de lógica condicional con la expresión `CASE` de la lección anterior:

    ```sql
    SELECT CASE WHEN 10 > 20 THEN 'TRUE' ELSE 'FALSE' END;
    ```

    | case  |
    | ----- |
    | FALSE |

**MySQL**

- Un ejemplo con una base de datos real. Hay que determinar, según el precio, a cuál de dos clases pertenece el alojamiento: «Clase confort» o «Clase económica».
  Si el precio es mayor o igual que `150`, el alojamiento pertenece a la «Clase confort».

    Diagrama ER de la base de datos Airbnb: [abrir en SQL Academy](https://sql-academy.org/es/guide/if-function).

    ```sql
    SELECT id, price,
        IF(price >= 150, 'Clase confort', 'Clase económica') AS category
        FROM Rooms
    ```

    | id  | price | category        |
    | --- | ----- | --------------- |
    | 1   | 149   | Clase económica |
    | 2   | 225   | Clase confort   |
    | 3   | 150   | Clase confort   |
    | 4   | 89    | Clase económica |
    | 5   | 80    | Clase económica |
    | 6   | 200   | Clase confort   |
    | 7   | 60    | Clase económica |
    | 8   | 79    | Clase económica |
    | 9   | 79    | Clase económica |
    | 10  | 150   | Clase confort   |
    | 11  | 135   | Clase económica |
    | 12  | 85    | Clase económica |
    | 13  | 89    | Clase económica |
    | 14  | 85    | Clase económica |
    | 15  | 120   | Clase económica |
    | 16  | 140   | Clase económica |
    | 17  | 215   | Clase confort   |
    | 18  | 140   | Clase económica |
    | 19  | 99    | Clase económica |
    | 20  | 190   | Clase confort   |
    | 21  | 299   | Clase confort   |
    | 22  | 130   | Clase económica |
    | 23  | 80    | Clase económica |
    | 24  | 110   | Clase económica |
    | 25  | 120   | Clase económica |
    | 26  | 60    | Clase económica |
    | 27  | 80    | Clase económica |
    | 28  | 150   | Clase confort   |
    | 29  | 44    | Clase económica |
    | 30  | 180   | Clase confort   |
    | 31  | 50    | Clase económica |
    | 32  | 52    | Clase económica |
    | 33  | 55    | Clase económica |
    | 34  | 50    | Clase económica |
    | 35  | 70    | Clase económica |
    | 36  | 89    | Clase económica |
    | 37  | 35    | Clase económica |
    | 38  | 85    | Clase económica |
    | 39  | 150   | Clase confort   |
    | 40  | 40    | Clase económica |
    | 41  | 68    | Clase económica |
    | 42  | 120   | Clase económica |
    | 43  | 120   | Clase económica |
    | 44  | 135   | Clase económica |
    | 45  | 150   | Clase confort   |
    | 46  | 150   | Clase confort   |
    | 47  | 130   | Clase económica |
    | 48  | 110   | Clase económica |
    | 49  | 115   | Clase económica |
    | 50  | 80    | Clase económica |

**PostgreSQL**

- Un ejemplo con datos reales. La expresión `CASE` ayuda a clasificar los alojamientos por precio:

    Diagrama ER de la base de datos Airbnb: [abrir en SQL Academy](https://sql-academy.org/es/guide/if-function).

    ```sql
    SELECT id, price,
        CASE WHEN price >= 150 THEN 'Clase confort' ELSE 'Clase económica' END AS category
        FROM Rooms
    ```

    | id  | price | category        |
    | --- | ----- | --------------- |
    | 1   | 149   | Clase económica |
    | 2   | 225   | Clase confort   |
    | 3   | 150   | Clase confort   |
    | 4   | 89    | Clase económica |
    | 5   | 80    | Clase económica |
    | 6   | 200   | Clase confort   |
    | 7   | 60    | Clase económica |
    | 8   | 79    | Clase económica |
    | 9   | 79    | Clase económica |
    | 10  | 150   | Clase confort   |
    | 11  | 135   | Clase económica |
    | 12  | 85    | Clase económica |
    | 13  | 89    | Clase económica |
    | 14  | 85    | Clase económica |
    | 15  | 120   | Clase económica |
    | 16  | 140   | Clase económica |
    | 17  | 215   | Clase confort   |
    | 18  | 140   | Clase económica |
    | 19  | 99    | Clase económica |
    | 20  | 190   | Clase confort   |
    | 21  | 299   | Clase confort   |
    | 22  | 130   | Clase económica |
    | 23  | 80    | Clase económica |
    | 24  | 110   | Clase económica |
    | 25  | 120   | Clase económica |
    | 26  | 60    | Clase económica |
    | 27  | 80    | Clase económica |
    | 28  | 150   | Clase confort   |
    | 29  | 44    | Clase económica |
    | 30  | 180   | Clase confort   |
    | 31  | 50    | Clase económica |
    | 32  | 52    | Clase económica |
    | 33  | 55    | Clase económica |
    | 34  | 50    | Clase económica |
    | 35  | 70    | Clase económica |
    | 36  | 89    | Clase económica |
    | 37  | 35    | Clase económica |
    | 38  | 85    | Clase económica |
    | 39  | 150   | Clase confort   |
    | 40  | 40    | Clase económica |
    | 41  | 68    | Clase económica |
    | 42  | 120   | Clase económica |
    | 43  | 120   | Clase económica |
    | 44  | 135   | Clase económica |
    | 45  | 150   | Clase confort   |
    | 46  | 150   | Clase confort   |
    | 47  | 130   | Clase económica |
    | 48  | 110   | Clase económica |
    | 49  | 115   | Clase económica |
    | 50  | 80    | Clase económica |

**MySQL**

- Las funciones `IF` también se pueden anidar unas dentro de otras, emulando la expresión `CASE`.

    ```sql
    SELECT id, price,
        IF(price >= 200, 'Clase business',
            IF(price >= 150,
                'Clase confort', 'Clase económica')) AS category
        FROM Rooms
    ```

    | id  | price | category        |
    | --- | ----- | --------------- |
    | 1   | 149   | Clase económica |
    | 2   | 225   | Clase business  |
    | 3   | 150   | Clase confort   |
    | 4   | 89    | Clase económica |
    | 5   | 80    | Clase económica |
    | 6   | 200   | Clase business  |
    | 7   | 60    | Clase económica |
    | 8   | 79    | Clase económica |
    | 9   | 79    | Clase económica |
    | 10  | 150   | Clase confort   |
    | 11  | 135   | Clase económica |
    | 12  | 85    | Clase económica |
    | 13  | 89    | Clase económica |
    | 14  | 85    | Clase económica |
    | 15  | 120   | Clase económica |
    | 16  | 140   | Clase económica |
    | 17  | 215   | Clase business  |
    | 18  | 140   | Clase económica |
    | 19  | 99    | Clase económica |
    | 20  | 190   | Clase confort   |
    | 21  | 299   | Clase business  |
    | 22  | 130   | Clase económica |
    | 23  | 80    | Clase económica |
    | 24  | 110   | Clase económica |
    | 25  | 120   | Clase económica |
    | 26  | 60    | Clase económica |
    | 27  | 80    | Clase económica |
    | 28  | 150   | Clase confort   |
    | 29  | 44    | Clase económica |
    | 30  | 180   | Clase confort   |
    | 31  | 50    | Clase económica |
    | 32  | 52    | Clase económica |
    | 33  | 55    | Clase económica |
    | 34  | 50    | Clase económica |
    | 35  | 70    | Clase económica |
    | 36  | 89    | Clase económica |
    | 37  | 35    | Clase económica |
    | 38  | 85    | Clase económica |
    | 39  | 150   | Clase confort   |
    | 40  | 40    | Clase económica |
    | 41  | 68    | Clase económica |
    | 42  | 120   | Clase económica |
    | 43  | 120   | Clase económica |
    | 44  | 135   | Clase económica |
    | 45  | 150   | Clase confort   |
    | 46  | 150   | Clase confort   |
    | 47  | 130   | Clase económica |
    | 48  | 110   | Clase económica |
    | 49  | 115   | Clase económica |
    | 50  | 80    | Clase económica |

**PostgreSQL**

- `CASE` es ideal para varias condiciones:

    ```sql
    SELECT id, price,
        CASE
            WHEN price >= 200 THEN 'Clase business'
            WHEN price >= 150 THEN 'Clase confort'
            ELSE 'Clase económica'
        END AS category
        FROM Rooms
    ```

    | id  | price | category        |
    | --- | ----- | --------------- |
    | 1   | 149   | Clase económica |
    | 2   | 225   | Clase business  |
    | 3   | 150   | Clase confort   |
    | 4   | 89    | Clase económica |
    | 5   | 80    | Clase económica |
    | 6   | 200   | Clase business  |
    | 7   | 60    | Clase económica |
    | 8   | 79    | Clase económica |
    | 9   | 79    | Clase económica |
    | 10  | 150   | Clase confort   |
    | 11  | 135   | Clase económica |
    | 12  | 85    | Clase económica |
    | 13  | 89    | Clase económica |
    | 14  | 85    | Clase económica |
    | 15  | 120   | Clase económica |
    | 16  | 140   | Clase económica |
    | 17  | 215   | Clase business  |
    | 18  | 140   | Clase económica |
    | 19  | 99    | Clase económica |
    | 20  | 190   | Clase confort   |
    | 21  | 299   | Clase business  |
    | 22  | 130   | Clase económica |
    | 23  | 80    | Clase económica |
    | 24  | 110   | Clase económica |
    | 25  | 120   | Clase económica |
    | 26  | 60    | Clase económica |
    | 27  | 80    | Clase económica |
    | 28  | 150   | Clase confort   |
    | 29  | 44    | Clase económica |
    | 30  | 180   | Clase confort   |
    | 31  | 50    | Clase económica |
    | 32  | 52    | Clase económica |
    | 33  | 55    | Clase económica |
    | 34  | 50    | Clase económica |
    | 35  | 70    | Clase económica |
    | 36  | 89    | Clase económica |
    | 37  | 35    | Clase económica |
    | 38  | 85    | Clase económica |
    | 39  | 150   | Clase confort   |
    | 40  | 40    | Clase económica |
    | 41  | 68    | Clase económica |
    | 42  | 120   | Clase económica |
    | 43  | 120   | Clase económica |
    | 44  | 135   | Clase económica |
    | 45  | 150   | Clase confort   |
    | 46  | 150   | Clase confort   |
    | 47  | 130   | Clase económica |
    | 48  | 110   | Clase económica |
    | 49  | 115   | Clase económica |
    | 50  | 80    | Clase económica |

Sin embargo, para casos especiales PostgreSQL ofrece funciones más especializadas.

**MySQL**

## Las funciones IFNULL y NULLIF

Además de la función `IF`, MySQL también tiene las funciones `IFNULL` y `NULLIF`, más sencillas pero menos universales,
pensadas para tratar valores `NULL`.

### Sintaxis de IFNULL

```sql
IFNULL(valor, valor_alternativo)
```

- `valor` — el valor que se comprueba, por ejemplo una columna que puede contener `NULL`. Si no es
  `NULL`, la función lo devuelve.
- `valor_alternativo` — el valor que devuelve la función si `valor` es `NULL`.

**PostgreSQL**

## La función COALESCE

La función `COALESCE` es una solución elegante para trabajar con valores `NULL`.
Devuelve el primer valor no `NULL` de la lista de argumentos.

### Sintaxis

```sql
COALESCE(valor [, ...])
```

- `valor` — valores separados por comas, por ejemplo columnas de la tabla. Se comprueban de
  izquierda a derecha, y en último lugar puedes indicar un valor de reserva.

Es mucho más cómodo que escribir largas expresiones `CASE` para tratar los `NULL`.

### Comparación de enfoques

Con CASE:

```sql
CASE
    WHEN valor1 IS NOT NULL THEN valor1
    WHEN valor2 IS NOT NULL THEN valor2
    ELSE valor3
END
```

Con COALESCE (mucho más sencillo):

```sql
COALESCE(valor1, valor2, valor3)
```

**MySQL**

### Ejemplos con la función IFNULL

- Si el primer argumento no es `NULL`, se devuelve precisamente ese valor.

    ```sql
    SELECT IFNULL('SQL Academy', 'Alternativa a SQL Academy') AS sql_trainer;
    ```

    | sql_trainer |
    | ----------- |
    | SQL Academy |

**PostgreSQL**

### Ejemplos con la función COALESCE

- Si el primer argumento no es `NULL`, se devuelve precisamente ese valor.

    ```sql
    SELECT COALESCE('SQL Academy', 'Alternativa a SQL Academy') AS sql_trainer;
    ```

    | sql_trainer |
    | ----------- |
    | SQL Academy |

**MySQL**

- Si el primer argumento es `NULL`, se devuelve el valor pasado como segundo argumento.

    ```sql
    SELECT IFNULL(NULL, 'Alternativa a SQL Academy') AS sql_trainer;
    ```

    | sql_trainer               |
    | ------------------------- |
    | Alternativa a SQL Academy |

**PostgreSQL**

- Si el primer argumento es `NULL`, se devuelve el siguiente valor que no sea `NULL`.

    ```sql
    SELECT COALESCE(NULL, 'Alternativa a SQL Academy') AS sql_trainer;
    ```

    | sql_trainer               |
    | ------------------------- |
    | Alternativa a SQL Academy |

- `COALESCE` puede recibir muchos argumentos, lo que hace el código muy legible:

    ```sql
    SELECT COALESCE(NULL, NULL, 'SQL Academy', 'Opción de reserva') AS sql_trainer;
    ```

    | sql_trainer |
    | ----------- |
    | SQL Academy |

## La función NULLIF

La función `NULLIF` resulta útil cuando necesitas sustituir un valor concreto por `NULL`.
Puede servir para filtrar o para tratar valores «vacíos».

### Sintaxis de NULLIF

```sql
NULLIF(valor_1, valor_2)
```

- `valor_1` — el valor que devuelve la función si no es igual a `valor_2`.
- `valor_2` — el valor de comparación. Si `valor_1` es igual a él, la función devuelve `NULL`.

### Ejemplos con la función NULLIF

**MySQL**

- Si el valor del primer argumento es igual al del segundo, se devuelve `NULL`.

    ```sql
    SELECT NULLIF('SQL Academy', 'SQL Academy') AS sql_trainer;
    ```

    | sql_trainer |
    | ----------- |
    | null        |

**PostgreSQL**

- Si el valor del primer argumento es igual al del segundo, se devuelve `NULL`.

    ```sql
    SELECT NULLIF('SQL Academy', 'SQL Academy') AS sql_trainer;
    ```

    | sql_trainer |
    | ----------- |
    | null        |

**MySQL**

- Si los valores del primer y del segundo argumento son distintos, se devuelve el valor del primer argumento.

    ```sql
    SELECT NULLIF('SQL Academy', 'Alternativa a SQL Academy') AS sql_trainer;
    ```

    | sql_trainer |
    | ----------- |
    | SQL Academy |

**PostgreSQL**

- Si los valores del primer y del segundo argumento son distintos, se devuelve el valor del primer argumento.

    ```sql
    SELECT NULLIF('SQL Academy', 'Alternativa a SQL Academy') AS sql_trainer;
    ```

    | sql_trainer |
    | ----------- |
    | SQL Academy |

**PostgreSQL**

### Cuándo usar cada función:

- **CASE**: cuando necesitas una lógica condicional compleja con varias condiciones
- **COALESCE**: cuando necesitas sustituir valores `NULL` por valores por defecto
- **NULLIF**: cuando necesitas convertir determinados valores en `NULL`

Estas funciones hacen el código más legible y forman parte del estándar SQL.
