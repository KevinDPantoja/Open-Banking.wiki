# Cuentas - Banco
 
## **1. Consideraciones**
 
Para hacer un consumo correcto de la API Belvo - Lista de Bancos, es importante entender que sin el recurso de datos de acceso (SecredID-SecredPassword) ya sea configurado por Postman o a través de la url en web, no podremos obtener la lista de bancos expuesta en formato JSON.  
 
## **2. Consumir API**
Para obtener los datos bancarios de un cliente, es importante conocer cierto datos específicos de la cuenta, dicha consulta se realiza bajo una estructura en formato JSON.
 

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/e5ae9e41-b2a3-42f9-983d-1bd301c1cff3) 


Se puede observar los tres parámetros importantes expresados en el body del apuntamiento al servicio bajo un método GET, institution: como nombre del banco a consultar, username: el nombre correspondiente al dueño de la cuenta y password: dato de acceso de la cuenta.
 
(imagen)
 
El resultado del servicio son datos que corresponden a la cuenta bancaria de dicha persona, y los cuales pueden servir para obtener datos relevantes de comparación.
 
(imagen)