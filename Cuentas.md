# Cuentas - Banco
 
## **1. Consideraciones**
 
Para hacer un consumo correcto de la API Belvo - Lista de Bancos, es importante entender que sin el recurso de datos de acceso (SecredID-SecredPassword) ya sea configurado por Postman o a través de la url en web, no podremos obtener la lista de bancos expuesta en formato JSON.  
 

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/633bd73c-e1a4-4f66-be4f-0803b6f94e4e)
 

## **2. Consumir API**
Para obtener los datos bancarios de un cliente, es importante conocer cierto datos específicos de la cuenta, dicha consulta se realiza bajo una estructura en formato JSON.
 

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/9775c7a3-b46b-4436-8987-c508522e0f6b) 


Se puede observar los tres parámetros importantes expresados en el body del apuntamiento al servicio bajo un método GET, institution: como nombre del banco a consultar, username: el nombre correspondiente al dueño de la cuenta y password: dato de acceso de la cuenta.
 
El apuntamiento del servicio debe ser direccionado a la Url https://sandbox.belvo.com/api/accounts/, como response se obtiene los datos que corresponden a la cuenta bancaria de dicha persona, y los cuales pueden servir para obtener datos relevantes de comparación.
 

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/a079cc2a-2017-4330-ac9a-75419552fa4d)