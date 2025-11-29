# Resolución practica 2 - Normalización

## 6. SUSCRIPCION

SUSCRIPCION (#suscripcion, email, nombre_usuario, #plan, nombre_plan,
texto_condiciones, precio, email_adicional, nombre_adicional, #contenido, titulo, sinopsis,
duracion, fecha_adicional)

Donde:
● Cada suscripción es realizada por un único usuario (identificado por el email) y un plan,
pero además hay usuarios adicionales que la utilizan (email_adicional). De cada usuario
adicional que se suma a la suscripción, se guarda la fecha.
● Un plan de suscripción tiene un nombre (que no puede garantizarse que sea único en el
sistema), condiciones, y un precio mensual.
● Cada contenido tiene un título, sinopsis y duración. El #contenido es único en el
sistema, pero del título no puede garantizarse que lo sea.
● De cada suscripción se sabe qué contenidos fueron reproducidos, sin distinción sobre
qué usuario (titular o adicionales) reprodujo cada uno.

1. Dependencias funcionales:

df1: #suscripcion -> email, #plan
df2: #plan -> nombre_plan, texto_condiciones, precio
df3: #contenido -> titulo, sinopsis, duracion
df4: email_adicional, #suscripcion -> fecha_adicional
df5: email -> nombre_usuario
df6: email_adicional -> nombre_adicional

2. Claves candidatas:

cc1: {#suscripcion, email_adicional, #contenido}

3. Determinar si SUSCRIPCION cumple con BCNF:

No cumple con BCNF, ya que en la df1, A no es superclave.

4. Particionar segun df1:

R1=(#suscripcion, email, #plan) // X∪Y
R2=(#suscripcion, nombre_usuario, nombre_plan, texto_condiciones, precio, email_adicional, nombre_adicional, #contenido, titulo, sinopsis, duracion, fecha_adicional) // R-Y

5. Analizamos si se pierde información:

No se pierde información, ya que R1 ∩ R2 = #suscripcion, que es clave en R1.

6. Analizamos si se pierden dependencias funcionales:

No podemos determinar por validación simple si las df 2 y 5 se mantienen en las nuevas relaciones, por lo tanto utilizamos el algoritmo de pérdida de dependencias funcionales.

Analizar df2:

```txt
res = {#plan}
// For r1
res = {#plan} ∪ ({#plan, nombre_plan, texto_condiciones, precio} ∩ {#suscripcion, email, #plan}) = {#plan}
// For r2
res = {#plan} ∪ r2 = vacio
// res no cambia
```

Calculo de {#plan}+:

```txt
res = {#plan}
res = {#plan, nombre_plan, texto_condiciones, precio}
```

Segun el algoritmo, df2 se pierde. Por lo tanto no podemos seguir con BCNF. Optamos por dejar la relacion en 3NF.

7. Creamos una relacion por cada dependencia funcional:
   R1=(#suscripcion, email, #plan) // df1
   R2=(#plan, nombre_plan, texto_condiciones, precio) // df2
   R3=(#contenido, titulo, sinopsis, duracion) // df3
   R4=(email_adicional, #suscripcion, fecha_adicional) // df4
   R5=(email, nombre_usuario) // df5
   R6=(email_adicional, nombre_adicional) // df6

8. Verificamos si la clave candidata de la relacion original está incluida en alguna de las nuevas relaciones:
   No, por lo tanto creamos una relacion adicional que contenga la clave candidata completa:
   R7=(#suscripcion, email_adicional, #contenido) // clave candidata completa

9. Relaciones finales:
   R1=(#suscripcion, email, #plan)
   R2=(#plan, nombre_plan, texto_condiciones, precio)
   R3=(#contenido, titulo, sinopsis, duracion)
   R4=(email_adicional, #suscripcion, fecha_adicional)
   R5=(email, nombre_usuario)
   R6=(email_adicional, nombre_adicional)
   R7=(#suscripcion, email_adicional, #contenido)

## 7. MEDICION_AMBIENTAL

MEDICION_AMBIENTAL(#medicion, #pozo, valor_medicion, #parametro, fecha_medicion,
cuil_operario, #instrumento, nombre_parametro, valor_ref, descripcion_pozo,
fecha_perforacion, apellido_operario, nombre_operario, fecha_nacimiento, marca_instrumento,
modelo_instrumento, dominio_vehiculo, fecha_adquisicion)

Donde:
● Cada medición es realizada por un operario en un pozo, en una fecha determinada. En
ella se miden varios parámetros, y para cada uno se obtiene un valor. Notar que un
mismo parámetro (#parametro) puede ser medido en diferentes mediciones.
Independientemente de las mediciones, todo parámetro tiene un nombre y valor de
referencia, y el #parametro es único en el sistema.
● En cada medición se utilizan varios instrumentos, independientemente de los
parámetros medidos. De cada instrumento se conoce la marca y modelo.
● De cada operario se conoce su cuit, nombre, apellido y fecha de nacimiento.
● La empresa cuenta con vehículos, y de cada uno se conoce la fecha en la que fue
adquirido. El dominio (patente) de cada vehículo es único en el sistema.
● Un pozo tiene una descripción y una fecha de perforación. El identificador #pozo es
único en el sistema.

1. Dependencias funcionales:

df1: #medicion -> cuil_operario, #pozo, fecha_medicion
df2: #parametro -> nombre_parametro, valor_ref
df3: cuil_operario -> apellido_operario, nombre_operario, fecha_nacimiento
df4: #pozo -> descripcion_pozo, fecha_perforacion
df5: #instrumento -> marca_instrumento, modelo_instrumento
df6: #medicion, #parametro -> valor_medicion
df7: dominio_vehiculo -> fecha_adquisicion

2. Claves candidatas:

cc1: {#medicion, #parametro, #instrumento, dominio_vehiculo}

3. Determinar si MEDICION_AMBIENTAL cumple con BCNF:

No cumple con BCNF, ya que en la df1, A no es superclave. Por lo tanto, procedemos a particionar segun df1.

4. Particionar segun df1:

R1={#medicion, cuil_operario, #pozo, fecha_medicion} // X∪Y
R2={#medicion, valor_medicion, #parametro, #instrumento, nombre_parametro, valor_ref, descripcion_pozo, fecha_perforacion, apellido_operario, nombre_operario, fecha_nacimiento, marca_instrumento, modelo_instrumento, dominio_vehiculo, fecha_adquisicion} // R-Y

5. Analizamos si se pierde información:

No se pierde información, ya que R1 ∩ R2 = #medicion, que es clave en R1.

6. Analizamos si se pierden dependencias funcionales:

df1 es valida en R1.
df2 es valida en R2.
df3 ?
df4 ?
df5 es valida en R2.
df6 es valida en R2.
df7 es valida en R2.

No podemos determinar por validación simple si las df 3 y 4 se mantienen en las nuevas relaciones, por lo tanto utilizamos el algoritmo de pérdida de dependencias funcionales.
