> ### "UNIVERSIDAD TÉCNICA PARTICULAR DE LOJA" 
## FUNCIONES DE ORDEN SUPERIOR 
Objetivos:
- Aplicar los conocimientos sobre funciones de orden superior.
- Enviar una función como parámetro.
## Método de Simpson 1/3
- Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese
método estable lo siguiente:
![image](https://github.com/user-attachments/assets/0a761301-20e7-40fd-a517-e91fa2c24a1d)

en donde:
![image](https://github.com/user-attachments/assets/ce8912f5-f349-4163-8a46-713db75d2eac)
corresponde a: 
![image](https://github.com/user-attachments/assets/3c5ee83a-b06c-4c4f-b3ca-1c591ed8e914)

## Ejemplo:
![image](https://github.com/user-attachments/assets/dd86babb-fcfe-4ba6-8c11-6257be82a5d9)

***

### 1. Crear una función con nombre (integración) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda analizar lo siguiente:
1. El tipo de dato que devolverá la función integración

**`La función va a devolver un dato de tipo Real (Double)`**

2. ¿Cuáles son los parámetros que recibe la función? 

**`La función recibe una función f y dos reales a y b`**

```scala

def integracion(f: Double => Double, a: Double, b: Double): Double = {
  val x: Double = (a + b) / 2 // Punto medio
  val f1: Double = a
  val f2: Double = b
  (((b - a) / 2) / 3) * (f(f1) + 4 * f(x) + f(f2)) // Fórmula de Simpson 1/3
}

```

***

### 2. Aproxima el valor de las siguientes integrales definidas usando la función integración creada en el paso 1

![image](https://github.com/user-attachments/assets/11ab88be-002f-41dc-86a6-0af40c091b56)

```scala
val i1: Double = integracion(x => -Math.pow(x, 2) + 8 * x - 12, 3, 5)

i1: Double = 7.333333333333333
```


![image](https://github.com/user-attachments/assets/b4ee5d38-a4a7-4a17-9967-96de18942cc8)

```scala
val i2: Double = integracion(x => 3 * Math.pow(x, 2), 0, 2)

i2: Double = 8.0
```



![image](https://github.com/user-attachments/assets/18451b6a-9528-48ce-9e3d-a1c971676fa5)

```scala
val i3: Double = integracion(x => x + 2 * Math.pow(x, 2) - Math.pow(x, 3) + 5 * Math.pow(x, 4), -1, 1)

i3: Double = 4.666666666666666
```

![image](https://github.com/user-attachments/assets/08fc041c-b0ee-4808-ae48-5aa084bbc156)

```scala
val i4: Double = integracion(x => (2 * x + 1) / (Math.pow(x, 2) + x), 1, 2)

i4: Double = 1.0999999999999999
```


![image](https://github.com/user-attachments/assets/6cb32ce6-9c50-46a2-adc9-dd50ba79a751)

```scala
val i5: Double = integracion(x => Math.exp(x), 0, 1)

i5: Double = 1.7188611518765928
```

![image](https://github.com/user-attachments/assets/51258d28-6c50-476f-ab8f-bf7ad87d53c3)

```scala
val i6: Double = integracion(x => 1 / Math.sqrt(x - 1), 2, 3)

i6: Double = 0.8288488508162422
```


![image](https://github.com/user-attachments/assets/ee8b5385-c542-44e6-a49b-1f13d5bc1fa4)

```scala
val i7: Double = integracion(x => 1 / (1 + Math.pow(x, 2)), 0, 1)

i7: Double = 0.7833333333333333
```



***

### 3. Calcula el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido, así:
![image](https://github.com/user-attachments/assets/b2d47fc7-e1e0-4c81-8a02-660cd76336f6)

Para calcular el error, debes elaborar una función que haga el cálculo respectivo.

```scala
def calError(valEsperado: Double, valObtenido: Double): Double = (valEsperado - valObtenido).abs

```

**Resultado**

**Error de aproximación en la integral 1**

```scala

val resp: Double = calError(1.733, 1.733)
resp: Double = 0.0

```

**Error de aproximación en la integral 2**

```scala

val resp2: Double = calError(8, 8)
resp2: Double = 0.0

```

**Error de aproximación en la integral 3**

```scala

val resp3: Double = calError(3.333, 4.67)
resp3: Double = 1.3369999999999997

```

**Error de aproximación en la integral 4**

```scala

val resp4: Double = calError(1.09861, 1.09999)
resp4: Double = 0.0013799999999999368

```

**Error de aproximación en la integral 5**

```scala

val resp5: Double = calError(1.71828, 1.71886)
resp5: Double = 5.800000000000249E-4

```

**Error de aproximación en la integral 6**

```scala

val resp6: Double = calError(0.828427, 0.828848)
resp6: Double = 4.210000000000047E-4

```

**Error de aproximación en la integral 7**

```scala

val resp7: Double = calError(0.785398, 0.7833)
resp7: Double = 0.0020980000000000443

```



 


