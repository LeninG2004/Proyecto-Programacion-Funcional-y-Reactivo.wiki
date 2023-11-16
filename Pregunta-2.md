2. Aproxima el valor de las siguientes integrales definidas usando la función integracion creada en el paso 1.

![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/b32768bd-bddb-4744-b470-129f1930dd49)

val e1 = (x: Double) => -x * x + 8*x - 12
val respuesta1 = integracion(e1,3,5)

![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/9aa76de6-7958-427b-a19b-5d0ab8665646)

val e2 = (x: Double) => 3*(x*x)
val respuesta2 = integracion(e2,0,2)

![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/e7d84ff8-5e3c-4ddf-b85e-de142fed18b5)

val e3 = (x: Double) => x + 2 * math.pow(x,2) - math.pow(x,3) + 5 * math.pow(x,4)
val respuesta3 = integracion(e3,-1,1)

![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/3c5a21bf-116b-4b2c-9cf8-b0024b11f281)

val e4 = (x: Double) => (2*x + 1)/(math.pow(x,2)+ x)
val respuesta4 = integracion(e4,1,2)
