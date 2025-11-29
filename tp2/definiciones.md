# Definiciones importantes para la practica 2 - Normalización

## Dependencia funcional

Una dependencia funcional es una relación entre dos conjuntos de atributos en una base de datos relacional. Se dice que un conjunto de atributos A determina funcionalmente a otro conjunto de atributos B (denotado como A -> B) si, para cualquier par de tuplas en la relación, si las tuplas tienen el mismo valor para A, entonces también tienen el mismo valor para B. Esto implica que el valor de A puede ser utilizado para predecir o determinar el valor de B.

Es decir, dado un conjunto de valores A (atr1, atr2, etc), siempre va a retornar el mismo conjunto de valores B (atr3, atr4, etc).

Por ejemplo, en una tabla de empleados, si el atributo "Número de empleado" determina funcionalmente al atributo "Nombre del empleado", entonces para cada valor único de "Número de empleado" habrá un único valor correspondiente de "Nombre del empleado".

## Dependencia funcional trivial y no trivial

- **Dependencia funcional trivial**: Una dependencia funcional A -> B es trivial si el conjunto B es un subconjunto del conjunto A. En otras palabras, los atributos en B ya están incluidos en A, por lo que la dependencia no proporciona información adicional.

- **Dependencia funcional no trivial**: Una dependencia funcional A -> B es no trivial si el conjunto B no es un subconjunto del conjunto A. Esto significa que los atributos en B no están incluidos en A, y la dependencia proporciona información adicional sobre cómo los valores de A determinan los valores de B.

## Dependencia funcional completa y parcial

- **Dependencia funcional completa**: Una dependencia funcional A -> B es completa si no existe un subconjunto propio de A que también determine funcionalmente a B. En otras palabras, todos los atributos en A son necesarios para determinar B.

- **Dependencia funcional parcial**: Una dependencia funcional A -> B es parcial si existe un subconjunto propio de A que también determina funcionalmente a B. Esto significa que algunos atributos en A no son necesarios para determinar B.

## Claves, superclaves y claves candidatas

- **Clave candidata**: Es un conjunto mínimo de atributos que puede identificar de manera única una tupla en una relación. No contiene atributos redundantes, es decir, si se elimina cualquier atributo del conjunto, ya no podrá identificar de manera única las tuplas.

- **Clave primaria**: Es una clave candidata seleccionada para identificar de manera única las tuplas en una relación. Cada relación puede tener solo una clave primaria, y sus valores deben ser únicos y no nulos.

- **Superclave**: Es un conjunto de atributos que contiene una clave candidata y puede identificar de manera única las tuplas en una relación. A diferencia de la clave candidata, una superclave puede contener atributos adicionales que no son necesarios para la identificación única.

Ejemplo: En una tabla de estudiantes, el "Número de estudiante" puede ser una clave primaria, mientras que el conjunto de atributos {"Número de estudiante", "Nombre"} sería una superclave.

## Dependencia multivaluada

Una dependencia multivaluada es una relación entre dos conjuntos de atributos en una base de datos relacional que indica que, para un conjunto de atributos A, existen múltiples valores independientes para otro conjunto de atributos B. Se denota como A ->> B. Esto significa que, para cada valor de A, hay un conjunto de valores posibles para B que no dependen de otros atributos en la relación.

## Axiomas de Armstrong

Los axiomas de Armstrong son un conjunto de reglas utilizadas para inferir todas las dependencias funcionales que se pueden derivar a partir de un conjunto dado de dependencias funcionales.

Axiomas básicos:

1. **Reflexividad**: Si B es un subconjunto de A, entonces A -> B. Un conjunto de atributos siempre determina funcionalmente a sus propios subconjuntos.
2. **Aumento**: Si A -> B, entonces AC -> BC para cualquier conjunto de atributos C. Agregar atributos a ambos lados de una dependencia funcional mantiene la dependencia.
3. **Transitividade**: Si A -> B y B -> C, entonces A -> C. Si un conjunto de atributos A determina funcionalmente a B, y B determina funcionalmente a C, entonces A también determina funcionalmente a C.

Axiomas derivados:

4. **Unión**: Si A -> B y A -> C, entonces A -> BC. Si un conjunto de atributos A determina funcionalmente a B y a C, entonces A también determina funcionalmente a la combinación de B y C.
5. **Descomposición**: Si A -> BC, entonces A -> B y A -> C. Si un conjunto de atributos A determina funcionalmente a la combinación de B y C, entonces A también determina funcionalmente a B y a C por separado.
6. **Pseudotransitividade**: Si A -> B y BC -> D, entonces AC -> D. Si un conjunto de atributos A determina funcionalmente a B, y la combinación de B y C determina funcionalmente a D, entonces la combinación de A y C también determina funcionalmente a D. Es una combinación de los axiomas de aumento y transitividad.

## Formas normales

Las formas normales son un conjunto de reglas y criterios utilizados para diseñar bases de datos relacionales de manera que se minimicen las redundancias y se eviten anomalías en las operaciones de inserción, actualización y eliminación de datos. A continuación, se describen las formas normales más comunes:

- **Primera forma normal (1NF)**: Una relación está en 1NF si todos sus atributos contienen valores atómicos, es decir, no hay atributos multivaluados o repetitivos. Cada celda de la tabla debe contener un solo valor.

- **Segunda forma normal (2NF)**: Una relación está en 2NF si está en 1NF y todos los atributos no clave dependen completamente de la clave primaria. Esto significa que no hay dependencias parciales, es decir, ningún atributo no clave depende solo de una parte de una clave compuesta.

- **Tercera forma normal (3NF)**: Una relación está en 3NF si está en 2NF y para toda dependencia funcional A -> B, al menos una de las siguientes condiciones se cumple:

  1. A es una superclave.
  2. B es un atributo primario (es decir, parte de alguna clave candidata).
  3. B esta incluido en A (dependencia funcional trivial).

- **Forma normal de Boyce-Codd (BCNF)**: Una relación está en BCNF si, para cada dependencia funcional A -> B, A es una superclave. BCNF es una versión más estricta de la 3NF y se utiliza para eliminar ciertas anomalías que pueden ocurrir en la 3NF.

- **Cuarta forma normal (4NF)**: Una relación está en 4NF si está en BCNF y no contiene dependencias multivaluadas no triviales. La 4NF se utiliza para manejar situaciones donde existen dependencias multivaluadas que pueden causar redundancias.

## Proceso de normalización

El proceso de normalización es una serie de pasos utilizados para organizar los datos en una base de datos relacional con el objetivo de reducir la redundancia y mejorar la integridad de los datos. El proceso implica dividir las tablas grandes en tablas más pequeñas y definir relaciones entre ellas utilizando claves primarias y foráneas.

Dada una relacion R, debemos analizar si podemos llevarla a BCNF realizando ciertos pasos. En caso de que no se pueda llegar a BCNF, se debe dejar la relacion en 3NF, o al menos en 2NF. También, vamos a analizar casos donde va a estar en juego la cuarta forma normal (4NF), en cuyo caso debemos analizar si se puede dejar en 4NF o al menos en BCNF.

Pasos para llevar una relacion a BCNF:

1. Identificar todas las dependencias funcionales en la relación.
2. Identificar las claves candidatas de la relación.
3. Verificar si la relación cumple con la definición de BCNF. Una relación está en BCNF si, para cada dependencia funcional A -> B, A es una superclave.

4. Si la relación cumple con BCNF, el proceso de normalización termina aquí.
5. Si la relación no cumple con BCNF, entonces se debe particionar la relacion:

6. Seleccionar una dependencia funcional A -> B que viole BCNF (es decir, A no es una superclave).
7. Crear dos nuevas relaciones: - R1 con los atributos A ∪ B. - R2 con los atributos de R menos los atributos de B.
8. Verificar si no se pierde información. Si R1 ∩ R2 es una clave candidata de al menos una de las dos relaciones, entonces no se pierde información.s
9. Verificar si no se pierden dependencias funcionales. Para verificar esto tenemos 2 opciones:

- Validación simple: Comprobar que las dependencias funcionales originales se mantienen en las nuevas relaciones.
- Validación por algoritmo: Si no se puede comprobar fácilmente, tenemos que demostrar mediante el algoritmo de pérdida de dependencias funcionales que no se pierden dependencias.

En el caso de que el algoritmo demuestre que se pierden dependencias, debemos optar por dejar la relacion en 3NF. Para esto creamos una relacion por cada dependencia funcional X -> Y, y si la clave candidata de la relacion original no está incluida en ninguna de las nuevas relaciones, se crea una relacion adicional que contenga la clave candidata completa. Terminamos el proceso aquí.

Si no se pierden dependencias, seguimos con el proceso.

10. Verificar si las nuevas relaciones R1 y R2 están en BCNF. Si alguna de ellas no está en BCNF, repetir el proceso desde el paso 3 para esa relación. En caso de que las nuevas relaciones cumplan con BCNF, el proceso sigue intentando llevar la relacion a 4NF. Una relacion está en 4NF si está en BCNF y no contiene dependencias multivaluadas no triviales. Debemos hallar todas las dependencias multivaluadas en las relaciones resultantes y verificar si cumplen con 4NF.

11. Si la relación cumple con 4NF, el proceso de normalización termina aquí.
12. Si la relación no cumple con 4NF, entonces se debe particionar la relacion de manera similar a como se hizo para BCNF, pero esta vez utilizando dependencias multivaluadas que violen 4NF.

## Algoritmo para calcular la clausura de un conjunto de atributos

La clausura de un conjunto de atributos A, denotada como A+, es el conjunto de todos los atributos que pueden ser determinados funcionalmente por A utilizando un conjunto dado de dependencias funcionales F.

Algoritmo para calcular X+:

```txt
result:=X
while (result cambia) do
  foreach (Y -> Z) in F do
    if (Y ⊆ result ) then
      result:= result ∪ Z
    fi
  done
done
```

Este algoritmo nos va a servir mas adelante para analizar perdidas de dependencias.

## Algoritmo para analizar la pérdida de dependencias funcionales

Dado un conjunto de particiones {R1, R2, ..., Rn} de una relación R, queremos determinar si una dependencia funcional X -> Y en R se pierde en las particiones.

Algoritmo para analizar la pérdida de dependencias funcionales:

```txt
Res:=X ; siendo X la parte izquierda de la dependencia funcional a analizar
While (Res cambia) do
  foreach Ri en {R1, R2, ..., Rn} do
    Res:= Res ∪ ((Res ∩ Ri)+ ∩ Ri)
  done
done
```

Si al finalizar el algoritmo Y ⊆ Res, entonces la dependencia funcional X -> Y no se pierde en las particiones. Si Y no está contenido en Res, entonces la dependencia funcional se pierde.

MEDICION_AMBIENTAL(#medicion, #pozo, valor_medicion, #parametro, fecha_medicion,
cuil_operario, #instrumento, nombre_parametro, valor_ref, descripcion_pozo,
fecha_perforacion, apellido_operario, nombre_operario, fecha_nacimiento, marca_instrumento,
modelo_instrumento, dominio_vehiculo, fecha_adquisicion)
