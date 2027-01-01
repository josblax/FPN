# FPN
Curso Fundamentos de Programación nueva metodología 

## Árbol del contenido del curso

Fundamentos de Programación (DAA04A) · Ciclo 27-2 · PSeInt y C++ · Versión 01.00, basada en la carta descriptiva 27-2

- **[S2]:** sesión en la que se ve el tema. El curso tiene 26; los días de suspensión no se cuentan.
- **Asterisco (*) al final:** ya se usó en una práctica anterior.
- **//:** aclaración, excepto en el ejemplo de comentarios de la Parte IV.

```text
Fundamentos de Programación 27-2
│
├── PARTE I: Introducción y lógica de programación (Unidad 1)
│   ├── Conocer la Universidad y el curso [S1]
│   │   ├── Misión, visión y valores de la Universidad
│   │   ├── Encuadre: objetivo, temario y reglas
│   │   ├── Evaluación: bimestral 40%, final 50%, participación y tareas 10%
│   │   ├── Fechas de examen y entregas
│   │   └── Instalación de PSeInt y del entorno de C++
│   ├── Lógica [S2]
│   │   ├── Concepto y objetivos de la lógica
│   │   ├── Lógica humana y lógica computacional
│   │   └── Especificación del programa: modelo IPO
│   │       ├── Entrada
│   │       ├── Proceso
│   │       └── Salida
│   └── Lógica de programación y algoritmo [S3]
│       ├── Diseño top-down: divide y vencerás
│       ├── Secuencialidad
│       ├── Características de un algoritmo
│       │   ├── Finitud
│       │   ├── Precisión
│       │   └── Definición
│       └── Prueba de escritorio
│
├── PARTE II: Pseudocódigo en PSeInt (Unidad 2)
│   ├── Concepto de pseudocódigo [S4]
│   ├── Entrada y salida [S4]
│   │   ├── Leer
│   │   └── Escribir
│   ├── Decisión [S4 y S5]
│   │   ├── Si-Entonces // Decisión simple, S4
│   │   └── Según // Decisión múltiple, S5
│   └── Repetición [S5]
│       ├── Mientras // Revisa la condición antes de repetir
│       ├── Repetir // Revisa la condición después de repetir
│       └── Para // Número conocido de repeticiones
│
├── PARTE III: Elementos del lenguaje C++ (Unidad 3)
│   ├── Tipos de datos [S6]
│   │   ├── Enteros: short, int, long
│   │   ├── Decimales: float, double
│   │   ├── Texto: char // Un solo carácter
│   │   └── Lógicos: bool
│   ├── Variables [S6 y S7]
│   │   ├── Declaración y asignación
│   │   ├── Reglas de los identificadores
│   │   └── Variables locales y globales
│   │       ├── Alcance
│   │       └── Tiempo de vida
│   ├── Constantes: const [S7]
│   ├── Directivas del preprocesador: #include [S8]
│   └── Bibliotecas de funciones [S8]
│       ├── iostream // Entrada y salida
│       └── iomanip // Formato de salida, se usa en S9
│
├── PARTE IV: Programación básica en C++ (Unidad 4)
│   ├── Estructura de un programa [S8]
│   │   ├── Directivas: #include <iostream>
│   │   ├── Espacio de nombres: using namespace std;
│   │   ├── Función principal: int main()
│   │   │   ├── Declaración de variables y constantes
│   │   │   ├── Entrada, proceso y salida
│   │   │   └── return 0;
│   │   └── Comentarios
│   │       ├── // Comentario de una línea
│   │       └── /* Comentario de varias líneas */
│   ├── Entrada y salida estándar [S9]
│   │   ├── Entrada: cin
│   │   ├── Salida: cout
│   │   └── Formato de salida
│   ├── Operadores [S10]
│   │   ├── Aritméticos: suma, resta, multiplicación, división y módulo
│   │   ├── Precedencia y uso de paréntesis
│   │   ├── División entera y división decimal
│   │   ├── Relacionales: ==, !=, <, >, <= y >=
│   │   ├── Lógicos: &&, || y !
│   │   └── Tablas de verdad
│   └── Compilación, prueba y depuración
│       ├── Error de compilación: leer el mensaje del compilador
│       ├── Error de ejecución: el programa falla al usarse
│       └── Error lógico: datos de prueba y seguimiento a mano
│
├── PARTE V: Estructuras de decisión (Unidad 5)
│   ├── if [S13]
│   ├── if-else [S13]
│   ├── if-else anidados [S14]
│   └── switch [S14]
│       ├── case
│       ├── break
│       ├── default
│       └── Omisión de break: "fall-through"
│
├── PARTE VI: Estructuras de repetición (Unidad 6)
│   ├── Repetición finita [S15]
│   │   └── for
│   ├── Repetición condicionante [S15]
│   │   ├── while
│   │   └── do-while
│   ├── Contadores y acumuladores [S15 y S17]
│   ├── Errores frecuentes [S15]
│   │   ├── Una repetición de más o de menos: "off-by-one"
│   │   └── Bucle infinito
│   └── Ciclos anidados [S16]
│       ├── Ciclo externo: filas
│       ├── Ciclo interno: columnas
│       └── Aplicaciones: patrones ASCII y tablas
│
├── PARTE VII: Arreglos (Unidad 7)
│   ├── Arreglos unidimensionales [S18]
│   │   ├── Definición: datos del mismo tipo
│   │   ├── Declaración y tamaño
│   │   ├── Indexación: el primer elemento es el 0
│   │   ├── Recorrido con for
│   │   └── Índice fuera de rango
│   └── Arreglos bidimensionales [S19 y S20]
│       ├── Filas y columnas
│       ├── Declaración de matrices [S19]
│       ├── Indexación con dos coordenadas [S20]
│       └── Recorrido con ciclos anidados [S20]
│
├── PARTE VIII: Prácticas
│   ├── Práctica #1 Especificación de un problema simple [S2]
│   │   ├── Modelo IPO
│   │   │   ├── Entrada
│   │   │   ├── Proceso
│   │   │   └── Salida
│   │   ├── Datos de prueba
│   │   │   ├── Normales
│   │   │   ├── Límite
│   │   │   └── No válidos
│   │   └── Problema nuevo 1: especificar con IPO otro problema cotidiano
│   ├── Práctica #2 Cajero automático en pseudocódigo [S3 y S4]
│   │   ├── Lenguaje natural [S3]
│   │   │   ├── División en fases
│   │   │   ├── Algoritmo paso a paso
│   │   │   └── Prueba de escritorio
│   │   ├── PSeInt [S4]
│   │   │   ├── Algoritmo ... FinAlgoritmo
│   │   │   ├── Definir // Declarar variables
│   │   │   ├── Leer
│   │   │   ├── Escribir
│   │   │   └── Si-Entonces
│   │   └── Problema nuevo 2: entrada, decisión y salida en PSeInt
│   ├── Práctica #3 Menú con decisión múltiple y ciclos [S5]
│   │   ├── PSeInt
│   │   │   ├── Según
│   │   │   ├── Mientras
│   │   │   ├── Repetir
│   │   │   ├── Para
│   │   │   ├── Leer*
│   │   │   └── Escribir*
│   │   └── Problema nuevo 3: menú que se repite hasta elegir salir
│   ├── Práctica #4 Variables y constantes [S6 y S7]
│   │   ├── C++
│   │   │   ├── #include <iostream> // Ya escrito en el programa base
│   │   │   ├── int main() // Ya escrito en el programa base
│   │   │   ├── int
│   │   │   ├── double
│   │   │   ├── char
│   │   │   ├── bool
│   │   │   ├── Variable local // S7
│   │   │   ├── Variable global // S7
│   │   │   └── const // S7, sustituye valores fijos
│   │   └── Problema nuevo 4: corregir errores de alcance y agregar constantes
│   ├── Práctica #5 Hola Mundo y suma con formato [S8 y S9]
│   │   ├── Hola Mundo documentado [S8]
│   │   │   ├── #include <iostream>*
│   │   │   ├── using namespace std;
│   │   │   ├── int main()*
│   │   │   ├── cout
│   │   │   ├── Comentarios
│   │   │   └── return 0;
│   │   ├── Suma de datos [S9]
│   │   │   ├── #include <iomanip>
│   │   │   ├── cin
│   │   │   ├── cout
│   │   │   ├── double*
│   │   │   ├── fixed // Mostrar decimales fijos
│   │   │   └── setprecision() // Número de decimales
│   │   ├── Glosario de palabras reservadas de C++ // Tarea independiente, S8
│   │   └── Problema nuevo 5: capturar datos y presentarlos como un recibo
│   ├── Práctica #6 Calculadora de consola [S10 y S11]
│   │   ├── C++
│   │   │   ├── Operadores aritméticos
│   │   │   ├── Operadores relacionales
│   │   │   ├── Operadores lógicos
│   │   │   ├── Paréntesis // Conversión de Fahrenheit a Celsius
│   │   │   ├── cin*
│   │   │   ├── cout*
│   │   │   └── setprecision()*
│   │   └── Problema nuevo 6: IPO, pseudocódigo y C++ de un caso integrador
│   ├── Examen bimestral y revisión [S12 y S13]
│   ├── Práctica #7 Validaciones simples [S13]
│   │   └── C++
│   │       ├── if
│   │       ├── if-else // Positivo o no positivo
│   │       ├── Operadores relacionales*
│   │       ├── cin*
│   │       └── cout*
│   ├── Práctica #8 Cajero automático en C++ [S14]
│   │   └── C++
│   │       ├── switch // Menú
│   │       ├── case
│   │       ├── break
│   │       ├── default // Opción no válida
│   │       ├── if-else* // Validar el saldo
│   │       ├── if-else anidados
│   │       ├── double*
│   │       ├── cin*
│   │       └── cout*
│   ├── Práctica #9 Cuenta regresiva y acumulador [S15]
│   │   ├── C++
│   │   │   ├── for // Cuenta regresiva
│   │   │   ├── while // Acumulador
│   │   │   ├── do-while
│   │   │   ├── Contador
│   │   │   ├── Acumulador
│   │   │   └── cout*
│   │   └── Problema nuevo 7: repetir el menú del cajero hasta elegir salir
│   ├── Práctica #10 Patrones ASCII y tabla de multiplicar [S16]
│   │   ├── C++
│   │   │   ├── for anidado
│   │   │   ├── Contador* // Uno por cada ciclo
│   │   │   └── cout*
│   │   └── Problema nuevo 8: generar un patrón distinto
│   ├── Práctica #11 Inventario de tienda [S17]
│   │   └── C++
│   │       ├── do-while* // Repetir el menú
│   │       ├── switch*
│   │       ├── if-else* // Existencias insuficientes
│   │       ├── Contador*
│   │       ├── Acumulador*
│   │       ├── Operadores aritméticos*
│   │       ├── cin*
│   │       └── cout*
│   ├── Práctica #12 Arreglo unidimensional [S18]
│   │   ├── C++
│   │   │   ├── int arreglo[5] // Declaración
│   │   │   ├── arreglo[i] // Leer o modificar un elemento
│   │   │   ├── for* // Llenar y mostrar
│   │   │   ├── cin*
│   │   │   └── cout*
│   │   └── Problema nuevo 9: promedio y valor mayor de calificaciones
│   ├── Práctica #13 Matrices [S19 y S20]
│   │   ├── Matriz identidad 3x3 [S19]
│   │   │   ├── Tablero de juego en papel // Filas y columnas
│   │   │   └── int matriz[3][3]
│   │   ├── Matriz 5x5 y valor mayor [S20]
│   │   │   ├── int matriz[5][5]
│   │   │   ├── matriz[i][j] // Fila y columna
│   │   │   ├── for anidado*
│   │   │   ├── if* // Comparar con el mayor
│   │   │   └── Prueba de escritorio*
│   │   └── Problema nuevo 10: sumar filas y columnas
│   ├── Práctica #14 Proyecto integrador en equipo [S21 a S23]
│   │   ├── Investigación y especificación [S21]
│   │   │   ├── Caso de aplicación real
│   │   │   ├── Modelo IPO*
│   │   │   ├── Estructuras que se usarán
│   │   │   └── Menú inicial en C++
│   │   ├── Desarrollo en C++ [S22]
│   │   │   ├── Estructuras de decisión
│   │   │   ├── Estructuras de repetición
│   │   │   ├── Arreglos
│   │   │   ├── Validaciones
│   │   │   └── Comentarios*
│   │   ├── Presentación [S23]
│   │   │   ├── Problema y solución
│   │   │   └── Demostración y explicación del código
│   │   └── Problema nuevo 11: agregar y explicar una validación // Individual
│   └── Repaso integrador Unidades 5 a 7 [S24]
│       ├── Ejercicios tipo examen
│       └── Problema nuevo 12: ejercicio integrador
│
└── PARTE IX: Evaluación
    ├── Exámenes semanales: 12 [S2, S4, S5, S7, S9, S11, S15, S16, S18, S20, S22 y S24]
    │   ├── Opción múltiple
    │   └── Seguimiento a mano
    ├── Prácticas institucionales: 4 [S4, S5, S7 y S11]
    ├── Examen bimestral, Unidades 1 a 4 [S12, 1 de marzo]
    ├── Revisión del examen bimestral [S13, 4 de marzo]
    ├── Presentación del proyecto integrador [S23, 19 de abril]
    ├── Repaso general, Unidades 1 a 7 [S25, 26 de abril]
    └── Examen final, Unidades 1 a 7 [S26, 29 de abril]
```

## Fecha de cada sesión

Sin clase: lunes 1 de febrero, lunes 15 de marzo y semana del 22 de marzo.

| Sesión | Fecha | Sesión | Fecha |
|---|---|---|---|
| S1 | 18/01 | S14 | 08/03 |
| S2 | 21/01 | S15 | 11/03 |
| S3 | 25/01 | S16 | 18/03 |
| S4 | 28/01 | S17 | 29/03 |
| S5 | 04/02 | S18 | 01/04 |
| S6 | 08/02 | S19 | 05/04 |
| S7 | 11/02 | S20 | 08/04 |
| S8 | 15/02 | S21 | 12/04 |
| S9 | 18/02 | S22 | 15/04 |
| S10 | 22/02 | S23 | 19/04 |
| S11 | 25/02 | S24 | 22/04 |
| S12 | 01/03 | S25 | 26/04 |
| S13 | 04/03 | S26 | 29/04 |

*Material creado con Claude con supervisión y revisión del docente.*
