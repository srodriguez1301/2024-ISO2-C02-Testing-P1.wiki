# Enunciado
El objetivo es determinar qué tipo de cuenta bancaria se le puede ofrecer a un cliente joven potencial. Las reglas de negocio están basadas en atributos como edad, estado de estudios, situación laboral y lugar de residencia.

--- 

# 1. Pseudocódigo del Método Principal.

![image](https://github.com/user-attachments/assets/760375ca-75a0-415d-badf-5947f615c8d7)
![image](https://github.com/user-attachments/assets/157d97b5-ef26-4c5c-b51c-af120760568a)


# 2. Variables Identificadas

- **Edad:** int 

- **Nacionalidad:** PaisesEuropa [String]

- **NacionalidaEuropeo:** europeo/ no europeo

- **Titulación:**
  * Máster: True/False
  * Superior_Master: True/False

- **Certificado_ingles:** True/False


# 3. Valores de Pruebas Identificados.

![image](https://github.com/user-attachments/assets/75c2e3a2-bdbb-41d4-85f0-7e20d73b582e)



# 4. Cálculo del Número Máximo de Casos de Prueba.

Se calcularon las combinaciones posibles usando diferentes estrategias:

- **Each-use:**

   - En la estrategia **Each-use**, se cubre cada valor de una variable con todos los valores de las otras variables, pero sin repetir combinaciones.
   - El número máximo de casos de prueba en este enfoque es el valor máximo de los valores de las variables consideradas.
   - **Resultado:** 9 casos de prueba.

- **Pairwise:**

   - En la estrategia **Pairwise**, se buscan todas las combinaciones posibles de pares de valores entre las variables.
   - El número máximo de casos de prueba se obtiene multiplicando los dos valores máximos de los números de valores de las variables.
   - **Resultado:** 9 * 7 = 63 casos de prueba.


- **N-wise:**

   - En la estrategia **N-wise**, se consideran todas las combinaciones posibles de valores entre las variables, multiplicando los números totales de 
    valores de cada variable.
   - Este enfoque genera el mayor número de casos de prueba debido a la multiplicación de todos los valores posibles.
   - **Resultado:** 3*3*3*3*9*7*3*3*4 = 183.707 casos de prueba.

# 5. Conjunto de Casos de Prueba para Each-Use.

![image](https://github.com/user-attachments/assets/2e526835-22d4-4c39-9499-49ce2723ccd5)


# 6. Conjunto de Casos de Prueba para Pairwise.

![image](https://github.com/user-attachments/assets/b27addab-d975-44f3-b767-9d143fe74fe8)
![image](https://github.com/user-attachments/assets/0394c7c6-1f51-49d5-ae6f-b12e62118270)


# 7. Conjunto de Casos de Prueba para Cobertura de Decisiones

![image](https://github.com/user-attachments/assets/80527298-0f8c-438a-b5a0-4eb4fd4dd51e)
![image](https://github.com/user-attachments/assets/d6cd7973-b7a0-49c6-9530-44b9d53d749c)
![image](https://github.com/user-attachments/assets/d375ef32-9f16-4b7f-8b46-b6e44204e5f7)




# 8. Conjunto de Casos de Prueba para Cobertura MC/DC

![image](https://github.com/user-attachments/assets/efc966e0-c3aa-4878-ac62-f55277e4d7e2)
![image](https://github.com/user-attachments/assets/b4bd7c46-73d9-46c1-9b36-9be4086a7a41)
![image](https://github.com/user-attachments/assets/bb3851df-f1e0-4cfb-9593-55d2fe976bbc)


# 9. Análisis de Cobertura Alcanzada.

- Combinatoria total **(N-wise)**: 183.707 casos


Este método genera todas las combinaciones posibles de los valores de las 
variables. Esta cobertura es completa ya que asegura que todas las 
combinaciones son probadas y detecta cualquier error relacionado con 
interacciones entre variables. Sin embargo, el número de casos puede ser muy
alto, lo que incrementa el tiempo y costo de las pruebas.

- **Each-use:** 9 casos



Este enfoque selecciona un conjunto reducido de pruebas en el que cada valor 
de cada variable se utiliza al menos una vez. Esto garantiza que todas las clases 
de equivalencia y límites se prueben. La cobertura es parcial, ya que no 
considera combinaciones entre valores de diferentes variables, pero es 
suficiente para validar individualmente cada valor y reducir la cantidad de 
pruebas.

- **Pairwise:** 63 casos

Este método combina pares de valores de las variables, asegurando que cada 
par de valores sea probado al menos una vez. Se enfoca en detectar errores en 
interacciones entre dos variables. La cobertura es moderada, ya que asegura que 
los errores que dependen de interacciones entre pares de variables sean 
detectados, pero no cubre interacciones complejas entre tres o más variables.
