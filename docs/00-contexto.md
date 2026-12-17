# El problema, sin jerga

## Qué es una proteína, para este proyecto

Una proteína es una cadena de piezas llamadas aminoácidos. Hay 20 tipos de pieza, así
que una proteína se escribe como una palabra larga en un alfabeto de 20 letras:
`MKTAYIAKQRQISFVK...`. Esa cadena no se queda estirada: se pliega sola en una forma
tridimensional específica, y **esa forma es lo que determina lo que hace**.

## Qué significa "binder"

Casi todo lo que hace un medicamento es pegarse a algo. Una proteína concreta en la
superficie de una célula enferma, por ejemplo. Si logras fabricar una molécula que se
pegue justo ahí y en ningún otro lado, tienes la base de un fármaco.

Un **binder** es eso: una proteína diseñada para pegarse a otra proteína, el **blanco**
(target). La metáfora estándar es llave y cerradura, pero es engañosa porque ambas son
blandas y se deforman al encajar. Mejor metáfora: dos manos que se dan un apretón. Lo
que importa es cuánta superficie se toca y si las cargas y la grasa calzan.

## Por qué esto era casi imposible

El problema inverso. Dada una forma que quieres, ¿qué cadena de letras se pliega así
y además encaja con tu blanco? El espacio de búsqueda es absurdo: una proteína chica de
60 aminoácidos tiene 20^60 secuencias posibles. Hasta hace poco esto se hacía con
simulación física costosa y tasas de éxito muy bajas, en campañas de años.

## Qué cambió

Tres piezas, todas con software abierto y todas de los últimos dos años:

1. **Predecir la forma** a partir de la secuencia dejó de ser el cuello de botella
   (AlphaFold y sus reimplementaciones abiertas).
2. **Invertir esa predicción** para diseñar: en vez de preguntar "¿qué forma tiene esta
   secuencia?", se pregunta "¿qué secuencia tendría la forma que necesito?". Eso es lo
   que hacen BindCraft y BoltzDesign1, empujando gradientes hacia atrás a través de la
   red de predicción hasta que la secuencia propuesta encaja con el blanco.
3. **Predecir la fuerza de la unión**, no solo la forma. Boltz-2 (licencia MIT)
   predice estructura y afinidad en un solo modelo, acercándose a la precisión de los
   métodos de simulación física a una fracción del tiempo. Antes del 2025 podías
   predecir la forma pero no qué tan bien se pegaba, así que filtrabas casi a ciegas.

## Y la pieza que vuelve esto un proyecto de portafolio

Validación experimental gratis. Existen competencias públicas (Adaptyv Bio, en la
plataforma Proteinbase) donde mandas secuencias por un formulario, un laboratorio
automatizado las sintetiza y las mide, y **cada medición se publica, fracasos
incluidos**. La edición Anthropic × Adaptyv puso más de un millón de dólares en
validación para testear más de 5.000 diseños, abierta y gratuita.

Eso es lo que convierte este proyecto en otra cosa. No es un repo con un notebook: es
un número medido por un tercero sobre una molécula que no existía antes de que la
diseñaras.

## Expectativa realista

La tasa de éxito es baja aunque todo esté bien hecho. BindCraft reporta éxito
experimental de entre 10% y 100% según el blanco — ese rango tan ancho es el dato
honesto. Un blanco difícil puede darte cero de veinte. El entregable no es "funcionó",
es "esto hice, así filtré, esto midió el laboratorio, esto aprendí".
