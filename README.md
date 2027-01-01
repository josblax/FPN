# FPN
Curso Fundamentos de Programación nueva metodología 

# Sesión 2. Del problema a la especificación

Fundamentos de Programación · 2 horas · Papel y lápiz, sin programar todavía · FPSE02AL, versión 00.00

**Enlace con la sesión 1:** los acuerdos del grupo y el mapa del curso ya están claros. Hoy se da el primer paso de todo programa, entender el problema, y al final se resuelve el examen semanal 1.

## 1. Apertura: por qué importa

Una computadora no adivina lo que se quiso decir: hace exactamente lo que se le pide. Si el problema se entendió mal, el programa estará mal aunque el código no tenga un solo error. Por eso, antes de escribir en PSeInt o en C++, se escribe una **especificación**: qué datos entran, qué se hace con ellos y qué debe salir.

**Al terminar la sesión, el alumno será capaz de:**

- Diferenciar la lógica humana de la lógica computacional.
- Especificar un problema con el modelo IPO: entrada, proceso y salida.
- Distinguir un dato de entrada de un dato fijo.
- Elegir datos de prueba normales, límite y no válidos.

**Requisitos:** cuaderno y calculadora. No se necesita computadora.

**Teoría de apoyo:** documento FPSE02TE. Conviene leer las secciones 1 y 2 antes de la clase.

**Tiempo: 2 horas**

- Abrir y enlazar con la sesión 1: 10 min
- Bloque 1, lógica humana y computacional: 15 min
- Bloque 2, el modelo IPO, guiado: 20 min
- Bloque 3, el modelo IPO, individual: 15 min
- Probar: 15 min
- Resumir: 10 min
- Examen semanal 1: 30 min
- Explicar el problema nuevo: 5 min

## 2. Mapa de progreso

```text
Sesión 2: Del problema a la especificación
├── Bloque 1. Lógica humana y computacional
│   └── Una instrucción se cumple al pie de la letra
├── Bloque 2. Modelo IPO, con el grupo
│   └── Especificación de "Cuenta dividida"
├── Bloque 3. Modelo IPO, individual
│   └── Especificación de "Gasolina del viaje"
├── Probar: datos normales, límite y no válidos
└── Resumir y examen semanal 1

Antes: encuadre y acuerdos (sesión 1)
Después: algoritmo del cajero automático (sesión 3)
```

## 3. Práctica por bloques

Cada bloque tiene los mismos cuatro momentos: **explicar**, **predecir** sin consultar, **construir** y **comprobar**. Una predicción equivocada no es un error: señala qué conviene repasar.

### Bloque 1. Lógica humana y lógica computacional (15 min)

**Explicar.** Una persona completa lo que falta con su experiencia. Una computadora solo cuenta con los datos y las instrucciones que recibe.

**Predecir.** A un robot se le dice: *"Trae un litro de leche. Si hay huevos, trae doce"*. En la tienda sí hay huevos. ¿Con qué regresa el robot?

**Construir.** En parejas, escribir instrucciones para que un robot sirva un vaso de agua de una jarra. El robot:

- Conoce las palabras tomar, mover, inclinar, enderezar y soltar.
- No sabe cuándo detenerse si nadie se lo dice.
- No supone nada: si falta un paso, no lo hace.

**Comprobar.** Otra pareja actúa las instrucciones **al pie de la letra**. Anotar el primer punto en el que algo sale mal y corregir esa instrucción.

> ℹ️ **Concepto clave:** "sirve suficiente agua" funciona con una persona. El robot necesita una condición que se pueda revisar: "inclina la jarra hasta que el agua llegue a la marca y enderézala".

### Bloque 2. Modelo IPO, con el grupo (20 min)

**Explicar.** Toda especificación responde tres preguntas:

- **Entrada:** ¿qué datos cambian cada vez y hay que pedir?
- **Proceso:** ¿qué operaciones se hacen y con qué reglas?
- **Salida:** ¿qué necesita ver la persona al final?

Un **dato fijo** vale lo mismo en todos los casos. Forma parte del proceso y no se pide.

**El problema: Cuenta dividida.** Un grupo de amigos come en un restaurante. Quieren agregar 10% de propina y dividir el total en partes iguales. Necesitan saber cuánto paga cada quien.

**Predecir.** Antes de seguir, anotar: ¿cuántos datos hay que pedir? ¿El 10% es una entrada?

**Construir.** Copiar en el cuaderno y **completar las líneas vacías**:

```text
PROBLEMA: Cuenta dividida

ENTRADA
  cuenta      número con decimales, mayor que 0
  personas    ______________________________

DATO FIJO
  tasa de propina = 0.10

PROCESO
  1. Revisar que los datos sean válidos. Si no, avisar y terminar.
  2. propina = cuenta × 0.10
  3. total = ______________________________
  4. pago por persona = ______________________________

SALIDA
  ______________________________
```

**Comprobar.** Con cuenta 600 y 4 personas: propina $ 60.00, total $ 660.00 y pago por persona $ 165.00.

> ⚠️ **Error común:** escribir en el proceso "calcular lo que paga cada quien". Eso es el objetivo, no la operación. El proceso debe decir **cómo** se calcula.

### Bloque 3. Modelo IPO, individual (15 min)

**El problema: Gasolina del viaje.** Una persona viajará en auto y quiere saber cuántos litros de gasolina usará y cuánto dinero gastará. Conoce la distancia del viaje y cuántos kilómetros recorre su auto con un litro. El precio del litro cambia según la gasolinera.

**Predecir.** ¿El precio del litro es entrada o dato fijo? ¿Por qué es distinto del 10% de propina?

**Construir.** Sin ayuda, escribir la especificación completa: entrada (con el tipo de número y los valores permitidos), proceso numerado y salida.

**Comprobar.** Con 240 km, 12 km por litro y $ 24.00 por litro, la especificación debe dar 20 litros y $ 480.00. Después, intercambiar con un compañero: ¿podría calcularlo siguiendo solo lo que está escrito?

## 4. Probar (15 min)

Una especificación se prueba con tres clases de datos:

- **Normales:** los de todos los días.
- **Límite:** los que están justo en el borde de lo permitido.
- **No válidos:** los que no se deben aceptar.

**Cuenta dividida.** Calcular a mano siguiendo el proceso paso a paso:

1. **Cuenta 600, personas 4** (normal) → pago por persona: $ 165.00
2. **Cuenta 250, personas 2** (normal) → pago por persona: $ 137.50
3. **Cuenta 600, personas 1** (límite) → pago por persona: $ 660.00
4. **Cuenta 600, personas 0** (no válido) → aviso
5. **Cuenta -50, personas 3** (no válido) → aviso
6. **Cuenta 600, personas 2.5** (no válido) → aviso

**Gasolina del viaje.** Clasificar cada caso y escribir el resultado esperado:

7. **Distancia 90, rendimiento 15, precio 23.50** → ______________
8. **Distancia 240, rendimiento 0, precio 24** → ______________
9. Proponer un caso límite propio → ______________

**Para pensar:** con una cuenta de $ 100.00 y 3 personas, cada quien paga $ 36.67. ¿Cuánto se junta entre los tres? ¿Es un error?

## 5. Resumen (10 min)

- La computadora cumple lo que dice la instrucción, no lo que se quiso decir.
- La entrada se pide, el dato fijo ya se conoce y la salida es lo que se quería saber.
- El proceso dice **cómo** se obtiene la salida, paso a paso.
- Una división obliga a preguntarse qué pasa si el divisor es cero.
- Probar solo con datos normales no alcanza.

**Dudas:** este es el momento de resolverlas, antes del examen.

## 6. Examen semanal 1 (30 min)

En el aula, individual, sin IA ni computadora. Se permite calculadora sencilla.

- **Opción múltiple (15 min):** 6 preguntas sobre situaciones parecidas a las de hoy.
- **Seguimiento a mano (15 min):** clasificar datos, seguir un proceso y encontrar qué le falta a una especificación.

## 7. Entregables

- **Hoy:** el examen semanal 1.
- **En la segunda sesión de la próxima semana (28 de enero):** el **problema nuevo 1**, individual. Las instrucciones están en el documento FPSE02PN.

**Siguiente sesión (25 de enero):** se dividirá un cajero automático en partes pequeñas y se escribirá su algoritmo paso a paso.

*Material creado con Claude con supervisión y revisión del docente.*
