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
  val xMedio = (a + b) / 2
  // Aplicar la fórmula de Simpson 1/3
  val resultado = (b - a) * (f(a) + 4 * f(xMedio) + f(b)) / 6
  resultado
}
```
Para poder llamar la función `integracion` de la siguiente manera:

`integracion(f, a , b)`
