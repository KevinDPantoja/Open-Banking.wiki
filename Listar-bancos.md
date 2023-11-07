## Para consumir la lista de bancos que tiene Belvo en su ambiente de Sandbox, realizaremos los siguientes pasos:
 
 
## **1. Consideraciones**
 
Para hacer un consumo correcto de la API Belvo - Lista de Bancos, es importante entender que sin el recurso de datos de acceso (SecredID-SecredPassword) ya sea configurado por Postman o a través de la url en web, no podremos obtener la lista de bancos expuesta en formato JSON.

  
![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/89a3daf5-a1d3-4a19-adb7-bfe82346197b)

 
## **2. Consumir API**

En Postman, generamos una colección de trabajo, adicionamos un Request con apuntamiento a la url [https://sandbox.belvo.com/api/institutions](https://sandbox.belvo.com/api/institutions) bajo el método GET.


![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/31c6fdcd-64a1-4942-b13b-434793edcb37)

 
 
El Response que obtendremos de ésta Url, es la lista de bancos que contiene Belvo de laboratorio, de esta podremos obtener el ID bancario para una posterior consulta.


![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/931ead66-5551-43ec-ba12-24047babd78a)

