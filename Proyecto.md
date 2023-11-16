# Programacion Funcional y Reactiva
![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/0873deaa-221f-4a02-8a14-66d29aea1829)
## ### ## Crear una función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda analizar lo siguiente:

def integracion(f: Double => Double, a: Int, b: Int) = (b - a) * (f(a) + 4 * f((a + b) / 2) + f(b)) / 6

### ### ## 1. El tipo de dato que devolverá la función integracion.
La función devuelve un valor de tipo Double, que representa la aproximación numérica del cálculo de la integral definida de la función f en el intervalo [a, b].
### ### ## 2. ¿Cuáles son los parámetros que recibe la función? 
Es una función que toma un argumento de tipo Double y devuelve un resultado de tipo Double. Esta función representa la función cuya integral se quiere aproximar.
a: Int: Es el límite inferior del intervalo de integración.
b: Int: Es el límite superior del intervalo de integración.