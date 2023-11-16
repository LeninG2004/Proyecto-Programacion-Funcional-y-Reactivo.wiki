2. Aproxima el valor de las siguientes integrales definidas usando la función integracion creada en el paso 1.

![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/b32768bd-bddb-4744-b470-129f1930dd49)

val e1 = (x: Double) => -x * x + 8*x - 12                                                                                                              val respuesta1 = integracion(e1,3,5)
![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/586145f2-f968-402b-9467-3244d5fe752a)

---------------------------------------------------------------------------------------------------------------------------------------------------------

![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/9aa76de6-7958-427b-a19b-5d0ab8665646)

val e2 = (x: Double) => 3*(x*x)
val respuesta2 = integracion(e2,0,2)
![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/25f539bd-b941-4264-9bdf-b9ed8d6ac083)

---------------------------------------------------------------------------------------------------------------------------------------------------------

![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/e7d84ff8-5e3c-4ddf-b85e-de142fed18b5)

val e3 = (x: Double) => x + 2 * math.pow(x,2) - math.pow(x,3) + 5 * math.pow(x,4)
val respuesta3 = integracion(e3,-1,1)
![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/c2a880f6-e73e-4874-a67c-7b2faf3f72de)

---------------------------------------------------------------------------------------------------------------------------------------------------------

![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/3c5a21bf-116b-4b2c-9cf8-b0024b11f281)

val e4 = (x: Double) => (2*x + 1)/(math.pow(x,2)+ x)
val respuesta4 = integracion(e4,1,2)
![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/5a7aefca-d592-4d44-8e67-83419b0d97a7)

---------------------------------------------------------------------------------------------------------------------------------------------------------

![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/39394c8f-2e4b-4848-b62f-9874d781d43c)

val e = math.E
val e5 = (x: Double) => math.pow(e,x)
val respuesta5 = integracion(e5,0,1)
![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/b25503d6-1fbf-4385-91ef-8699ab6d3b12)

---------------------------------------------------------------------------------------------------------------------------------------------------------

![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/1bdaf58f-b56c-452a-95a9-f3f3d493de91)

val e6 = (x: Double) => 1 / (math.pow((x-1),1/2))
val respuesta6 = integracion(e6,2,3)
![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/6431c5cb-b5d3-43f8-89e3-f7af1ed38b61)

---------------------------------------------------------------------------------------------------------------------------------------------------------

![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/9da8d1bc-0b71-402e-91db-4a7de5279602)

val e7 = (x:Double) => 1/ (1+math.pow(x,2))
val respuesta7 = integracion(e7,0,1)
![image](https://github.com/LeninG2004/Proyecto-Programacion-Funcional-y-Reactivo/assets/116179158/f3831246-5de4-4c64-a855-84cb273ca920)

---------------------------------------------------------------------------------------------------------------------------------------------------------
