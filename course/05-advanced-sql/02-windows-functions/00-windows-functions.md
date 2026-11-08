---
meta:
    title: "Funciones de ventana en SQL: MySQL y PostgreSQL"
    description: "Funciones de ventana de SQL en MySQL y PostgreSQL, sintaxis de OVER, ventana de datos, ejemplo de uso de una función de ventana y orden de ejecución de las funciones de ventana en una consulta SELECT"
---

# Funciones de ventana en SQL

Las funciones de ventana son una herramienta potente del lenguaje SQL que permite hacer cálculos complejos sobre grupos de filas relacionadas con la fila actual.

## Cómo funcionan

Quizá te preguntes: «¿Qué significa eso de ventana?».

En una consulta SQL estándar, todos los conjuntos de filas se tratan como un único bloque continuo de datos sobre el que se calculan los valores agregados.

En cambio, cuando se usan funciones de ventana, para cada fila se determina un grupo de filas relacionadas con ella (o «ventana»), y sobre ese grupo se calcula un valor agregado propio.

Este conjunto de filas puede ser:

- toda la tabla;
- una partición de la tabla, es decir, un grupo de filas con los mismos valores en una o varias columnas;
- o un marco de ventana, es decir, un rango concreto de filas dentro de la tabla o de la partición.

Por ejemplo, podemos definir el marco de ventana que se pasará a la función de ventana como la fila anterior + la fila actual de la tabla. Entonces, para cada fila, el valor de la función de agregación se calculará de forma distinta, porque los datos que llegan a la función cambian dinámicamente de una fila a otra. Es como si el marco «se deslizara» por la tabla.

### Visualización

Las funciones de ventana siempre reciben como entrada una ventana de datos que indica el usuario y devuelven el resultado en una columna aparte.

Veamos cómo puede quedar. Para ello, tomamos la función de ventana `AVG`, que calcula la media, y esta pequeña tabla:

![Tabla inicial](https://sql-academy.org/static/guidePage/windows-functions/schema_table_es.png "Tabla inicial")

Y ahora veamos cómo funciona la función de ventana con distintas ventanas:

- Si como ventana se indica toda la tabla, la ventana será la misma para todas las filas, a la función `AVG` le llegará siempre el mismo conjunto de datos y, por tanto, el resultado será el mismo.

    ![Esquema de la división en particiones](https://sql-academy.org/static/guidePage/windows-functions/2_es.png "Esquema de la división en particiones")

- Si como ventana se indica una partición por la columna `home_type`, a la función `AVG` le llegará el conjunto de viviendas del mismo tipo y, por tanto, en la nueva columna se mostrará el precio medio de las viviendas cuyo tipo coincide con el de la fila actual de la tabla.

    ![Esquema de la división en particiones](https://sql-academy.org/static/guidePage/windows-functions/3_es.png "Esquema de la división en particiones")

- Como marco de ventana también se puede indicar un conjunto de filas más específico. Por ejemplo, el marco se puede definir como «fila anterior + fila actual» de la tabla. Entonces quedará así:

    ![Esquema de la formación de los marcos de ventana](https://sql-academy.org/static/guidePage/windows-functions/4_es.png "Esquema de la formación de los marcos de ventana")

    Ten en cuenta que, para la primera fila, el marco solo contiene esa misma fila, porque no hay fila anterior.

## Sintaxis de una función de ventana

```sql
SELECT funcion_ventana(campo_tabla)
OVER (
    [PARTITION BY columna_particion [, ...]]
    [ORDER BY columna_orden [, ...]]
    [{ROWS | RANGE} marco_ventana]
)
```

- `funcion_ventana` — la función que se calcula sobre la ventana, por ejemplo `AVG` o `SUM`.
- `campo_tabla` — la columna cuyos valores se pasan a la función, por ejemplo `price` en `AVG(price)`.
- `columna_particion` (opcional) — divide el resultado en particiones que no se solapan: en cada una entran las filas con
  los mismos valores en estas columnas.
- `columna_orden` (opcional) — define el orden de las filas dentro de la ventana. Es especialmente importante en las
  funciones de ventana de ranking.
- `marco_ventana` (opcional) — define el marco de la ventana: cuántas filas tomar antes y después de la fila actual.

`OVER` define la ventana (el grupo de filas) que se pasará a la función de ventana. Si dejas la cláusula `OVER ()` sin parámetros, la ventana estará formada por todas las filas del resultado de la consulta.

Dentro de `OVER` van 3 parámetros opcionales con los que se puede configurar la ventana de forma flexible.
Nos detendremos en cada uno de ellos con más detalle en los próximos artículos.

## Ejemplo de uso de una función de ventana

Vamos a intentar obtener, con funciones de ventana, la lista de nombres de los alumnos y cuántas personas hay en su clase.

Diagrama ER de la base de datos Schedule: [abrir en SQL Academy](https://sql-academy.org/es/guide/windows-functions).

Para empezar, obtengamos la lista de alumnos y el identificador de la clase en la que estudian:

```sql
SELECT
    Student.first_name,
    Student.last_name,
    Student_in_class.class
FROM
    Student_in_class
JOIN
    Student ON Student_in_class.student = Student.id;
```

| first_name | last_name    | class |
| ---------- | ------------ | ----- |
| Nikolaj    | Sokolov      | 9     |
| Vyacheslav | Eliseev      | 9     |
| Ivan       | Efremov      | 9     |
| Anatolij   | ZHdanov      | 9     |
| Georgij    | Noskov       | 9     |
| Artyom     | Sergeev      | 9     |
| Arina      | Evseeva      | 9     |
| Angelina   | Voroncova    | 9     |
| Ekaterina  | Ustinova     | 9     |
| Raisa      | Lapina       | 9     |
| Leonid     | Ignatov      | 9     |
| Snezhana   | Seliverstova | 9     |
| Semyon     | Biryukov     | 9     |
| Georgij    | Baranov      | 8     |
| YUliya     | Vishnyakova  | 8     |
| Valentina  | Bolshakova   | 8     |
| Leonid     | Kryukov      | 8     |
| Vladislav  | Cvetkov      | 8     |
| Snezhana   | Morozova     | 8     |
| Lyubov     | Borisova     | 8     |
| Anfisa     | Kalashnikova | 8     |
| Anna       | Osipova      | 8     |
| Kristina   | Myasnikova   | 8     |
| Kristina   | Smirnova     | 8     |
| Boris      | Simonov      | 7     |
| Dmitrij    | Trofimov     | 7     |
| YAkov      | Rozhkov      | 7     |
| Fyodor     | Drozdov      | 7     |
| Gleb       | Strelkov     | 7     |
| Angelina   | Lukina       | 7     |
| Nina       | Odincova     | 7     |
| Valeriya   | Novikova     | 7     |
| Grigorij   | Kapustin     | 7     |
| Vitalij    | Panfilov     | 7     |
| Svyatoslav | Tarasov      | 6     |
| Matvej     | YAkushev     | 6     |
| Ilya       | Alekseev     | 6     |
| Lyubov     | Zaharova     | 6     |
| Polina     | Sidorova     | 6     |
| Elizaveta  | Samojlova    | 6     |
| YUliya     | Avdeeva      | 6     |
| Matvej     | Bogdanov     | 6     |
| Ilya       | Filippov     | 6     |
| Denis      | Mel          | 6     |
| Svyatoslav | Muravyov     | 6     |
| Anna       | Kulagina     | 5     |
| ZHanna     | Fokina       | 5     |
| Valeriya   | Lapina       | 5     |
| Valentina  | Sazonova     | 5     |
| Nataliya   | Myasnikova   | 5     |
| Viktoriya  | Makarova     | 5     |
| Stanislav  | Lazarev      | 5     |
| Gennadij   | Ovchinnikov  | 5     |
| Roman      | SHilov       | 4     |
| Timur      | Subbotin     | 4     |
| Danila     | Osipov       | 4     |
| Arina      | Silina       | 4     |
| Nadezhda   | Zaharova     | 4     |
| Larisa     | SHCHerbakova | 4     |
| Aleksandra | Belozyorova  | 4     |
| Natalya    | Davydova     | 4     |
| Mariya     | Fadeeva      | 4     |
| YUrij      | Markov       | 3     |
| Kirill     | SHubin       | 3     |
| Grigorij   | Kolobov      | 3     |
| Semyon     | Trofimov     | 3     |
| Vasilij    | Ustinov      | 3     |
| Valentina  | SHarova      | 3     |
| Larisa     | Savina       | 3     |
| Galina     | Orekhova     | 3     |
| Arina      | SHarapova    | 2     |
| Viktoriya  | Sergeeva     | 2     |
| Vasilij    | Krasilnikov  | 2     |
| Timur      | Rusakov      | 2     |
| Gleb       | Nesterov     | 2     |
| Denis      | Makarov      | 2     |
| Elizaveta  | SHilova      | 2     |
| Vera       | Evseeva      | 1     |
| Margarita  | Kabanova     | 1     |
| Angelina   | Lazareva     | 1     |
| Semyon     | Voronov      | 1     |
| Innokentij | Nekrasov     | 1     |
| Artyom     | Nikitin      | 1     |
| Egor       | Belyakov     | 1     |

Y ahora, para calcular cuántos alumnos estudian en cada clase y mostrar esa información en una nueva columna, podemos usar una función de ventana:

```sql
SELECT
    Student.first_name,
    Student.last_name,
    Student_in_class.class,
    COUNT(*) OVER (PARTITION BY Student_in_class.class) AS student_count_in_class
FROM
    Student_in_class
JOIN
    Student ON Student_in_class.student = Student.id;
```

| first_name | last_name    | class | student_count_in_class |
| ---------- | ------------ | ----- | ---------------------- |
| Egor       | Belyakov     | 1     | 7                      |
| Artyom     | Nikitin      | 1     | 7                      |
| Innokentij | Nekrasov     | 1     | 7                      |
| Semyon     | Voronov      | 1     | 7                      |
| Angelina   | Lazareva     | 1     | 7                      |
| Margarita  | Kabanova     | 1     | 7                      |
| Vera       | Evseeva      | 1     | 7                      |
| Denis      | Makarov      | 2     | 7                      |
| Arina      | SHarapova    | 2     | 7                      |
| Viktoriya  | Sergeeva     | 2     | 7                      |
| Vasilij    | Krasilnikov  | 2     | 7                      |
| Timur      | Rusakov      | 2     | 7                      |
| Gleb       | Nesterov     | 2     | 7                      |
| Elizaveta  | SHilova      | 2     | 7                      |
| Kirill     | SHubin       | 3     | 8                      |
| YUrij      | Markov       | 3     | 8                      |
| Grigorij   | Kolobov      | 3     | 8                      |
| Semyon     | Trofimov     | 3     | 8                      |
| Valentina  | SHarova      | 3     | 8                      |
| Larisa     | Savina       | 3     | 8                      |
| Galina     | Orekhova     | 3     | 8                      |
| Vasilij    | Ustinov      | 3     | 8                      |
| Timur      | Subbotin     | 4     | 9                      |
| Roman      | SHilov       | 4     | 9                      |
| Danila     | Osipov       | 4     | 9                      |
| Arina      | Silina       | 4     | 9                      |
| Nadezhda   | Zaharova     | 4     | 9                      |
| Larisa     | SHCHerbakova | 4     | 9                      |
| Aleksandra | Belozyorova  | 4     | 9                      |
| Natalya    | Davydova     | 4     | 9                      |
| Mariya     | Fadeeva      | 4     | 9                      |
| Gennadij   | Ovchinnikov  | 5     | 8                      |
| Stanislav  | Lazarev      | 5     | 8                      |
| Viktoriya  | Makarova     | 5     | 8                      |
| Nataliya   | Myasnikova   | 5     | 8                      |
| Valentina  | Sazonova     | 5     | 8                      |
| Valeriya   | Lapina       | 5     | 8                      |
| ZHanna     | Fokina       | 5     | 8                      |
| Anna       | Kulagina     | 5     | 8                      |
| Ilya       | Filippov     | 6     | 11                     |
| Svyatoslav | Muravyov     | 6     | 11                     |
| Denis      | Mel          | 6     | 11                     |
| Matvej     | Bogdanov     | 6     | 11                     |
| YUliya     | Avdeeva      | 6     | 11                     |
| Elizaveta  | Samojlova    | 6     | 11                     |
| Polina     | Sidorova     | 6     | 11                     |
| Lyubov     | Zaharova     | 6     | 11                     |
| Ilya       | Alekseev     | 6     | 11                     |
| Matvej     | YAkushev     | 6     | 11                     |
| Svyatoslav | Tarasov      | 6     | 11                     |
| Nina       | Odincova     | 7     | 10                     |
| Boris      | Simonov      | 7     | 10                     |
| Dmitrij    | Trofimov     | 7     | 10                     |
| YAkov      | Rozhkov      | 7     | 10                     |
| Fyodor     | Drozdov      | 7     | 10                     |
| Gleb       | Strelkov     | 7     | 10                     |
| Angelina   | Lukina       | 7     | 10                     |
| Valeriya   | Novikova     | 7     | 10                     |
| Grigorij   | Kapustin     | 7     | 10                     |
| Vitalij    | Panfilov     | 7     | 10                     |
| Anna       | Osipova      | 8     | 11                     |
| Georgij    | Baranov      | 8     | 11                     |
| YUliya     | Vishnyakova  | 8     | 11                     |
| Valentina  | Bolshakova   | 8     | 11                     |
| Leonid     | Kryukov      | 8     | 11                     |
| Vladislav  | Cvetkov      | 8     | 11                     |
| Lyubov     | Borisova     | 8     | 11                     |
| Anfisa     | Kalashnikova | 8     | 11                     |
| Snezhana   | Morozova     | 8     | 11                     |
| Kristina   | Myasnikova   | 8     | 11                     |
| Kristina   | Smirnova     | 8     | 11                     |
| Vyacheslav | Eliseev      | 9     | 13                     |
| Ivan       | Efremov      | 9     | 13                     |
| Anatolij   | ZHdanov      | 9     | 13                     |
| Georgij    | Noskov       | 9     | 13                     |
| Artyom     | Sergeev      | 9     | 13                     |
| Arina      | Evseeva      | 9     | 13                     |
| Angelina   | Voroncova    | 9     | 13                     |
| Ekaterina  | Ustinova     | 9     | 13                     |
| Raisa      | Lapina       | 9     | 13                     |
| Leonid     | Ignatov      | 9     | 13                     |
| Snezhana   | Seliverstova | 9     | 13                     |
| Semyon     | Biryukov     | 9     | 13                     |
| Nikolaj    | Sokolov      | 9     | 13                     |

### Qué hace nuestra función de ventana

La expresión `PARTITION BY Student_in_class.class` divide todas las filas de la tabla en particiones según la columna `class`. Así, para cada fila, a la función de ventana solo le llegarán las filas de la tabla en las que el valor de `class` coincide con el de la fila actual.

La función `COUNT`, por su parte, devuelve el número de filas que recibe, y así obtenemos cuántos alumnos estudian en cada clase.

## Orden de ejecución de las funciones de ventana en SELECT

Al usar funciones de ventana es importante entender en qué orden se ejecutan. Como puedes ver en el esquema de abajo, las funciones de ventana se ejecutan en el penúltimo paso, después del filtrado y la agrupación, pero antes de la ordenación final de los resultados.

![Orden de ejecución de la función de ventana en una consulta SELECT](https://sql-academy.org/static/guidePage/windows-functions/query-order_es.png "Orden de ejecución de la función de ventana en una consulta SELECT")

## Conclusión

En este artículo hemos visto brevemente el concepto de funciones de ventana, sus posibilidades y su utilidad práctica. En los próximos artículos veremos con más detalle cada aspecto de las funciones de ventana.

Y, para terminar, comprobemos si lo hemos entendido todo:

**¿Cuál es la diferencia clave entre las funciones de ventana y las funciones de agregación con agrupación en SQL?**

1. Las funciones de ventana y las funciones de agregación con agrupación hacen los mismos cálculos, pero con una sintaxis distinta. — Las funciones de ventana y las funciones de agregación con agrupación tienen funcionalidades distintas y no se pueden usar indistintamente.

2. **Respuesta correcta:** Las funciones de ventana se calculan para cada fila de forma independiente y devuelven el resultado en una columna aparte. Las funciones de agregación con agrupación, en cambio, agrupan las filas y se aplican a los grupos formados. — Las funciones de ventana hacen cálculos para cada fila teniendo en cuenta un conjunto de filas (ventana) relacionado con la fila actual, mientras que las funciones de agregación con agrupación dan un único resultado para cada grupo creado según el criterio de agrupación.

3. En las funciones de ventana se usa PARTITION BY y en las funciones de agregación con agrupación, no. — Aunque PARTITION BY es, efectivamente, una particularidad de las funciones de ventana, la diferencia clave está en cómo se aplican las funciones a los datos (por filas frente a por grupos).
