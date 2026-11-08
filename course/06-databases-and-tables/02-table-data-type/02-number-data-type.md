---
meta:
    title: "Tipos de datos numéricos en SQL: INT, DECIMAL, FLOAT y sus diferencias"
    description: "Los tipos de datos numéricos de SQL y sus diferencias: enteros INT y BIGINT, exactos DECIMAL y NUMERIC, aproximados FLOAT y DOUBLE. Qué tipo elegir para importes de dinero, contadores y mediciones en MySQL y PostgreSQL."
---

# Tipo de datos numérico

Los datos numéricos se dividen en exactos y aproximados, y en enteros y reales. En una categoría aparte se pueden incluir los valores de bits.

**MySQL**

## Números enteros exactos

| Tipo                                      | Memoria | Rango                                                                                                      |
| :---------------------------------------- | :------ | :--------------------------------------------------------------------------------------------------------- |
| `TINYINT`                                 | 1 byte  | de -128 a 127 (de -2<sup>7</sup> a 2<sup>7</sup>-1) <br /> de 0 a 255 (de 0 a 2<sup>8</sup>-1)             |
| `SMALLINT`                                | 2 bytes | de -32.768 a 32.767 (de -2<sup>15</sup> a 2<sup>15</sup>-1) <br /> de 0 a 65.535 (de 0 a 2<sup>16</sup>-1) |
| `MEDIUMINT`                               | 3 bytes | de -2<sup>23</sup> a 2<sup>23</sup>-1 <br /> de 0 a 2<sup>24</sup>-1                                       |
| `INT` <br /> `INTEGER` <br /> (sinónimos) | 4 bytes | de -2<sup>31</sup> a 2<sup>31</sup>-1 <br /> de 0 a 2<sup>32</sup>-1                                       |
| `BIGINT`                                  | 8 bytes | de -2<sup>63</sup> a 2<sup>63</sup>-1 <br /> de 0 a 2<sup>64</sup>-1                                       |

Los números enteros se pueden declarar con la palabra clave `UNSIGNED`. En ese caso, a los elementos de esa columna no se les pueden asignar valores negativos,
y el rango positivo que admite el tipo se duplica. Así, el tipo `TINYINT` admite valores de -128 a 127, mientras que `TINYINT UNSIGNED` admite de 0 a 255.

## Números reales exactos

| Tipo                                                    | Rango                           |
| :------------------------------------------------------ | :------------------------------ |
| `DEC[(M,D)]` <br /> `DECIMAL[(M,D)]` <br /> (sinónimos) | Depende de los parámetros M y D |

El tipo `DECIMAL` guarda el valor real exacto. Se usa cuando la precisión es crítica, por ejemplo, al guardar datos financieros.

Ejemplo de uso:

```sql
CREATE TABLE Users (
    ...
    salary DECIMAL(5,2)
);
```

En este ejemplo se declara que en la columna `salary` se guardarán números de 5 cifras como máximo, 2 de las cuales corresponden a la parte decimal.
Es decir, esta columna admitirá valores entre -999,99 y 999,99.

La sintaxis `DECIMAL` equivale a `DECIMAL(M)` y `DECIMAL(M,0)`. Por defecto, el parámetro `M` vale 10.

La parte entera y la parte decimal se guardan como 2 números enteros independientes.
A partir de esto, es fácil calcular la memoria que ocupa. Así, en `DECIMAL(5,2)` la parte entera tiene 3 cifras y ocupa 2 bytes,
y para las 2 cifras de la parte decimal basta con 1 byte. En total, se necesitan 3 bytes.

## Valores de bits

| Tipo                                       | Memoria | Rango                               |
| :----------------------------------------- | :------ | :---------------------------------- |
| `BIT[(M)]`                                 | M bits  | De 1 a 64 bits, según el valor de M |
| `BOOL` <br /> `BOOLEAN` <br /> (sinónimos) | 1 bit   | 0 o 1                               |

El tipo de datos `BIT(M)` guarda una secuencia de bits de longitud fija. Por defecto, la longitud es de 8 bits.
Si el valor asignado a una columna de este tipo usa menos de M bits, se rellena con ceros por la izquierda.
Por ejemplo, si intentas guardar el valor `b'101'` en `BIT(6)`, al final se guardará `b'000101'`.

## Números aproximados

| Tipo                                                      | Memoria | Rango                                                                           |
| :-------------------------------------------------------- | :------ | :------------------------------------------------------------------------------ |
| `FLOAT[(M, D)]`                                           | 4 bytes | Valor mínimo ±1,17·10<sup>-39</sup> <br /> Valor máximo ±3,4·10<sup>38</sup>    |
| `REAL[(M, D)]` <br /> `DOUBLE[(M, D)]` <br /> (sinónimos) | 8 bytes | Valor mínimo ±2,22·10<sup>-308</sup> <br /> Valor máximo ±1,79·10<sup>308</sup> |

Los tipos de datos numéricos de coma flotante también pueden llevar el parámetro `UNSIGNED`.
Igual que en los tipos enteros, este atributo impide guardar valores negativos en la columna marcada, pero,
a diferencia de los tipos enteros, el intervalo máximo de valores de la columna no cambia.

**PostgreSQL**

## Números enteros

| Tipo                                      | Memoria | Rango                                                     |
| :---------------------------------------- | :------ | :-------------------------------------------------------- |
| `SMALLINT`                                | 2 bytes | de -32.768 a 32.767                                       |
| `INT` <br /> `INTEGER` <br /> (sinónimos) | 4 bytes | de -2.147.483.648 a 2.147.483.647                         |
| `BIGINT`                                  | 8 bytes | de -9.223.372.036.854.775.808 a 9.223.372.036.854.775.807 |

## Tipos autoincrementales

| Tipo          | Memoria | Rango                            |
| :------------ | :------ | :------------------------------- |
| `SMALLSERIAL` | 2 bytes | de 1 a 32.767                    |
| `SERIAL`      | 4 bytes | de 1 a 2.147.483.647             |
| `BIGSERIAL`   | 8 bytes | de 1 a 9.223.372.036.854.775.807 |

Los tipos `SERIAL` son pseudotipos para crear columnas autoincrementales. `SERIAL` equivale a `INTEGER` con una secuencia que se crea automáticamente.

## Números reales exactos

| Tipo                                                                                  | Precisión               | Rango                                                               |
| :------------------------------------------------------------------------------------ | :---------------------- | :------------------------------------------------------------------ |
| `DECIMAL[(precision, scale)]` <br /> `NUMERIC[(precision, scale)]` <br /> (sinónimos) | Definida por el usuario | Hasta 131.072 cifras antes del punto decimal y hasta 16.383 después |

El tipo `NUMERIC` guarda el valor real exacto. Se usa cuando la precisión es crítica, por ejemplo, al guardar datos financieros.

Ejemplo de uso:

```sql
CREATE TABLE Users (
    ...
    salary NUMERIC(10,2)
);
```

En este ejemplo se declara que en la columna `salary` se guardarán números de 10 cifras como máximo, 2 de las cuales corresponden a la parte decimal.
Es decir, esta columna admitirá valores entre -99.999.999,99 y 99.999.999,99.

## Números aproximados

| Tipo               | Memoria | Precisión | Rango              |
| :----------------- | :------ | :-------- | :----------------- |
| `REAL`             | 4 bytes | 6 cifras  | de 1E-37 a 1E+37   |
| `DOUBLE PRECISION` | 8 bytes | 15 cifras | de 1E-307 a 1E+308 |

Los tipos de coma flotante se usan para cálculos aproximados. PostgreSQL también admite los valores especiales `Infinity`, `-Infinity` y `NaN` (no es un número).
