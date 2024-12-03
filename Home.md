# Metodo Simpson
## Definición
La integración numérica es una herramienta esencial para estimar áreas bajo curvas.

Este método permite aproximar el valor de una integral definida y se caracteriza por su efectividad al trabajar con funciones no tan complejas y bien definidas. A diferencia de otros métodos, Simpson utiliza segmentos parabólicos en lugar de líneas rectas para representar el área bajo la curva, lo que mejora la precisión de la proximidad.

Aunque se distingue por ser simple y eficiente, su desempeño puede variar dependiendo de las características de la función, por lo que no siempre es la mejor opción para todos los casos.

### Formula

![image](https://github.com/user-attachments/assets/4fac693b-25a0-46b8-9158-814aee39250c)

En donde x̄ es el punto medio entre los limites a y b, se obtiene de la siguiente forma: 

![image](https://github.com/user-attachments/assets/208a65f0-0afd-437d-aa69-b9b0d22f1c0d)

### Ejemplo
Ejemplo de aproximación

![image](https://github.com/user-attachments/assets/70823de9-6b30-4b67-9927-1923b9784332)

## Solución en Scala

Comprendiendo como funciona el método Simpson, se crea una función de orden superior "que pueda recibir una función f(x) como parámetro" con el nombre de `integracion` en donde aplicaremos dicho método para calcular el aproximado de cualquier función f(x).

El tipo de dato que devolverá la función `integracion`es un número real, por lo tanto, para obtener una aproximación más precisa, es importante programar nuestra función `integración` para que devuelva un valor de tipo `Double`. Esto permite calcular con mayor exactitud la diferencia o margen de error entre el resultado obtenido y el valor esperado.

Necesitaremos 3 parámetros para poder realizar cualquier integral, los cuales son los siguientes

**Limites:** dos de estos tres parámetros son los limites del intervalo sobre el cual se calculara la integral, estos vendrían a ser las siguientes variables a y b

```scala
val a = 3 
val b = 5
```
**Función f(x):** se necesita contar con la función que deseamos integrar.

```scala
def f(x: Double): Double = -x * x + 8 * x - 12
```

Otros elementos que se necesita es la media aritmética (x̄), el cálculo de esta variable se estará dentro de la función `integracion` y el resultado se guardará en una variable definida 'xMedio' para poder colocar este valor en la formula general de Simpson

```scala
val xMedio = (a + b) / 2
```
Ahora queda programas la fórmula de Simpson para que se pueda realizar la evaluación de la integral con los parámetros que estamos integrando en la función `integracion` y al resultado de la integración la guardamos en la variable "resultado"

```scala
val resultado = (b - a) * (f(a) + 4 * f(xMedio) + f(b)) / 6
  resultado
```

Con estos conceptos claros, podemos implementar nuestra función `integracion`. Para ello, definimos los parámetros a y b, que son valores de tipo Double, junto con la función que deseamos integrar, la cual recibe un parámetro de tipo Double y devuelve también un valor de tipo Double. Además, es importante que nuestra función integración retorne un valor de tipo Double, ya que esto nos permitirá manejar cálculos con mayor precisión.

Dentro del cuerpo de la función, calcularemos el valor de la media aritmética (x̄) y aplicaremos la fórmula general del método de Simpson 1/3. La implementación quedará estructurada de la siguiente forma:
```scala
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  // Calcular el punto medio
  val xMedio: Double = (a + b) / 2
  // Aplicar la fórmula de Simpson 1/3
  val resultado: Double = (b - a) * (f(a) + 4 * f(xMedio) + f(b)) / 6
  resultado
}
```
Para poder llamar la función `integracion` de la siguiente manera:

`integracion(f, a , b)`
### Cálculo del error que se presenta en cada aproximación
Para poder calcular el error se creó una función llamada `margenerror` que recibe 2 parámetros, el valor deseado, y el valor obtenido con la función `integracion`

El error es igual al valor 

```scala
def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  math.abs(valorEsperado - valorObtenido) // math.abs devuelve el valor absoluto
}
```
Para finalizar, llamaremos a esta función del siguiente modo:

```scala
calcularError(7.33, integracion(a,b,f))
```

### Ejercicio 1

![image](https://github.com/user-attachments/assets/13f62d7d-ddd4-45b6-a3fa-cda8bff02b26)

```scala
// Definición de la función integracion
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  // Calcular el punto medio
  val xMedio: Double = (a + b) / 2
  // Aplicar la fórmula de Simpson 1/3
  val resultado: Double = (b - a) * (f(a) + 4 * f(xMedio) + f(b)) / 6
  resultado
}

def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  math.abs(valorEsperado - valorObtenido)
}
```
```scala
def f(x: Double): Double= -x*x+8*x-12
integracion(f, 3, 5)
calcularError(7.5, integracion(f, 3 , 5))
```

### Ejercicio 2

![image](https://github.com/user-attachments/assets/e822c574-7384-4e1c-afa0-5e43588367ae)

```scala
// Definición de la función integracion
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  // Calcular el punto medio
  val xMedio: Double = (a + b) / 2
  // Aplicar la fórmula de Simpson 1/3
  val resultado: Double = (b - a) * (f(a) + 4 * f(xMedio) + f(b)) / 6
  resultado
}

// Función para calcular el error absoluto
def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  math.abs(valorEsperado - valorObtenido)
}
```
```scala
def f2(x: Double): Double= 3 * Math.pow(x,2)
integracion(f2, 0, 2)
calcularError(8, integracion(f2,0,2))
```
### Ejercicio 3

![image](https://github.com/user-attachments/assets/7f8974c6-6d4f-4d1c-afec-7e06ee5e2140)
```scala
// Definición de la función integracion
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  // Calcular el punto medio
  val xMedio: Double = (a + b) / 2
  // Aplicar la fórmula de Simpson 1/3
  val resultado: Double = (b - a) * (f(a) + 4 * f(xMedio) + f(b)) / 6
  resultado
}

// Función para calcular el error absoluto
def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  math.abs(valorEsperado - valorObtenido)
}
```
```scala
def f3(x: Double): Double= x + (2 * math.pow(x,2)) - (math.pow(x,3)) + (5 *math.pow(x,4))
integracion(f3,-1,1)
calcularError(3.333, integracion(f3,-1,1))
```
### Ejercicio 4

![image](https://github.com/user-attachments/assets/1bc9387b-fe6c-4667-91f6-f53b61e1a9dc)
```scala
// Definición de la función integracion
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  // Calcular el punto medio
  val xMedio: Double = (a + b) / 2
  // Aplicar la fórmula de Simpson 1/3
  val resultado: Double = (b - a) * (f(a) + 4 * f(xMedio) + f(b)) / 6
  resultado
}

// Función para calcular el error absoluto
def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  math.abs(valorEsperado - valorObtenido)
}
```
```scala
def f4(x: Double): Double= (2*x + 1) / (math.pow(x,2)+x)
integracion(f4,1,2)
calcularError(1.09861, integracion(f4,1,2))
```

### Ejercicio 5

![image](https://github.com/user-attachments/assets/c450e198-4795-4389-bd2d-4f5c5fb9863c)
```scala
// Definición de la función integracion
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  // Calcular el punto medio
  val xMedio: Double = (a + b) / 2
  // Aplicar la fórmula de Simpson 1/3
  val resultado: Double = (b - a) * (f(a) + 4 * f(xMedio) + f(b)) / 6
  resultado
}

// Función para calcular el error absoluto
def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  math.abs(valorEsperado - valorObtenido)
}
```
```scala
def f5(x: Double): Double= math.pow(2.71828,x)
integracion(f5,0,1)
calcularError(1.71828, integracion(f5,0,1))

```
### Ejercicio 6

![image](https://github.com/user-attachments/assets/c2a7c1f8-6eaf-4519-8fb0-7c08932486e0)
```scala
// Definición de la función integracion
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  // Calcular el punto medio
  val xMedio: Double = (a + b) / 2
  // Aplicar la fórmula de Simpson 1/3
  val resultado: Double = (b - a) * (f(a) + 4 * f(xMedio) + f(b)) / 6
  resultado
}

// Función para calcular el error absoluto
def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  math.abs(valorEsperado - valorObtenido)
}
```
```scala
def f6(x: Double): Double = 1/ math.sqrt(x-1)
integracion(f6,2,3)
calcularError(0.828427, integracion(f6,2,3))
```
### Ejercicio 7

![image](https://github.com/user-attachments/assets/ff1467eb-9fbc-420d-9584-ac852c2cf313)

```scala
// Definición de la función integracion
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  // Calcular el punto medio
  val xMedio: Double = (a + b) / 2
  // Aplicar la fórmula de Simpson 1/3
  val resultado: Double = (b - a) * (f(a) + 4 * f(xMedio) + f(b)) / 6
  resultado
}

// Función para calcular el error absoluto
def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  math.abs(valorEsperado - valorObtenido)
}
```
```scala
def f7(x: Double): Double = 1 / (1 + math.pow(x,2))
integracion(f7,0,1)
calcularError(0.828427, integracion(f7,0,1))
```
