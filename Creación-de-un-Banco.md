# 1. Creando un banco usando la api Create Bank

Llegados a este punto y teniendo el rol de CanCreateBank ya estamos preparados para empezar a hacer uso de las APIs y teniendo ese rol podemos proceder a hacer la creacion de un banco usando la API llamada Create Bank. Hay por lo menos dos formas de hacer esto:

* En Postman
* En la pagina de Open Bank Project

## 1.1. Veamos la forma de hacerlo en Postman:

En la pagina de Open Bank Project no hay opcion para descargar una coleccion de postman, asi que es necesario crearla uno mismo, pero es sencillo de hacer, veamos lo que dice la documentacion y como lo podemos llevarlo a Postman, si nos dirigimos a la seccion de Create Bank veremos lo siguiente:

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/d3ce80d6-e1af-40bb-838d-3e88486d8c0c)

Como podemos ver en esa barra de texto vemos ciertos datos, pues, esos datos corresponden al body que se envia en el request asi que lo que debemos hacer es copiar ese body y ponerlo en el request de Postman, sin embargo, aqui les comparto el Body para que puedan copiarlo

``` json
{  
	"id":"testkp",  
	"bank_code":"CGHZ",  
	"full_name":"full name string",  
	"logo":"logo url",  
	"website":"www.openbankproject.com",  
	"bank_routings":[{    
		"scheme":"scheme value",    
		"address":""  
        }]
}
```

Es de notar que uno puede modificar el body y cambiar el id, el bank_code, full_name y demas parametros. Asi quedaria:

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/63d0d21f-51a8-446d-a1ae-b2d54497153f)

Ahora procedemos a configurar el Header, la documentacion dice lo siguiente respecto al Header:

``` json
{  
	"Accept-Charset": "UTF-8"
	"Accept": "application/json"
	"content-type": "application/json;charset=utf-8"
}
```

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/18340c7e-1c7f-427d-b0c2-7e5bc4e8df45)

Asi quedaria en Postman:

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/802f375e-389f-4159-b1a9-3382ff369fb2)

Sin embargo, es de notar que tal como se menciono anteriormente, en vista de que aqui estamos en postman es necesario autenticarse para evitar un error de autenticacion, y esto se logra ingresando ese parametro *directlogin* y como observamos es importante poner el token generado previamente en el paso 4.2 y de esta forma ya estaremos autenticados desde postman.

En caso de que el banco ya exista obtendremos un error 400:

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/58ba1cef-b9e6-4785-b504-d34b23943cd7)

Asi que seria necesario cambiar el id del banco en el body.

## 1.2. Respuesta en Postman

Perfecto! ya tenemos la creacion de un banco, a continuacion se pueden ver los parametros en la respuesta JSON

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/6467df63-032d-481c-a44f-a07be458dc58)

Observemos algo adicional que aparece en la documentacion:

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/2dd905ac-cca3-4b8d-8b2c-7a9a00ed769b)

Esto quiere decir que al momento de crear un banco se recibe automaticamente el rol de *CanCreateEntitlementAtOneBank* y esto se puede verificar en el correo electronico:

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/63e33927-0011-4eca-8ade-bd20137b94da)

Y esto nos lleva a algo importante, veamos:

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/0507e065-70c3-4034-a445-4d56ed4903a9)

Aqui dice que *"el Usuario puede gestionar el banco que crea y asignar Roles a otros Usuarios"* y como ya hemos mencionado los roles son muy importantes para poder ensayar las APIs, ahora bien, hay una API llamada **Add Entitlement for a User**, y esta API es muy importante porque por medio de ella vamos a poder empezar a agregar los roles que vayamos necesitando, y es que hay muchisimos roles, es una lista muy larga. 

# 2. Haciendo uso de la API *Add Entitlement for a User*

Veamos lo que dice la documentacion:

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/483b2d43-db44-46bb-a0aa-d7d37da8f867)

Podemos ver lo siguiente:

* Solo se requiere un parametro en la URL y ese es indicar el USER_ID
* Se requiere autenticación y el usuario debe ser superadministrador( Esto se logra en el momento de que recibimos el rol de CanCreateBank).

## 2.1. Creando una cuenta bancaria

Supongamos que queremos crear una cuenta bancaria ligada a un banco especifico, Esta cuenta bancaria tendrá varios atributos en la respuesta JSON, a continuación muestro algunos de ellos:

* account_id
* user_id
* label
* product_code
* balance
* currency
* amount
* branch_id
* account_routings
* address


Pero claro, segun la documentacion para crear una cuenta es necesario tener 1 rol:

* CanCreateAccount 

Usemos la API **Add Entitlement for a User** para concedernos ese rol.

Veamos lo que dice la documentacion:


![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/f09f4c71-862d-487e-b77c-00ea5be1cad8)


Algo que podemos destacar según aparece en el recuadro rojo es que se requiere un parámetro en la URL, este parámetro se debe especificar en el URL. Ahora bien, ¿De donde podemos obtener este parámetro llamado USER_ID?. Este parametro lo obtenemos de una API llamada [Get User Id (Current)](https://apiexplorersandbox.openbankproject.com/?locale=en_GB#OBPv4_0_0-getCurrentUserId), Unicamente debemos ejecutarla y por medio de un GET nos trae el USER_ID que se requiere para concedernos el rol de crear una cuenta. Veamos:


![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/4b3fa981-8a7b-41c7-bc6a-e223cb40bfc6)


Y así se vería en el portal web de OBP


![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/2919ea41-d3cd-424e-a5e2-5759b67ae1d4)



Perfecto! Ya teniendo el USER_ID podemos usarlo para crear el rol de crear una cuenta, Asi quedaria en Postman:


![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/962a2729-d5b7-40a7-8262-c36b7477e866)


En caso de que ese rol ya este agregado aparecerá un error 400 indicando que ese rol ya había sido agregado, veamos:


![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/841aea7d-6b44-4783-a1a4-f4526f0f53e5)


## 2.2. Ejecutar request para crear cuenta bancaria


Procedamos a crear la cuenta bancaria, 

``` json


{  
    "user_id":"Aqui pueden agregar el USER_ID especifico a su cuenta de OBP",
    "label":"Kevin Account",
    "product_code":"1234BW", 
     "balance":{    "currency":"COP",
                    "amount":"0"  },  
                    "branch_id":"DERBY6",
                    "account_routings":[{    
                        "scheme":"AccountNumber", 
                        "address":"Calle 123 # 12-53"  
                }]       
}
```

En caso de ingresar un USER_ID erróneo aparecerá un error 404



![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/c3d588b2-445c-48c1-9339-fbaeea27a848)



La creación de la cuenta quedaría así:


![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/d5602a68-0e07-419b-97bc-c019a3383181)



También podemos ver todas las cuentas que han sido creadas para un banco por medio de la API [Get Accounts at Bank](https://apiexplorersandbox.openbankproject.com/?locale=en_GB#OBPv4_0_0-getPrivateAccountsAtOneBank) Y obtenemos la siguiente respuesta:


``` json

[
    {
        "id": "0ab4563b-6f98-4274-99b3-64cc1e65a233",
        "label": "My Account",
        "bank_id": "BancoTest",
        "views_available": [
            {
                "id": "ManageCustomViews",
                "short_name": "Managecustomviews",
                "is_public": false
            },
            {
                "id": "owner",
                "short_name": "Owner",
                "is_public": false
            }
        ]
    },
    {
        "id": "92c4040e-070e-427e-8a95-2ab886babd87",
        "label": "Kevin Account",
        "bank_id": "BancoTest",
        "views_available": [
            {
                "id": "ManageCustomViews",
                "short_name": "Managecustomviews",
                "is_public": false
            },
            {
                "id": "owner",
                "short_name": "Owner",
                "is_public": false
            }
        ]
    }
]
```



![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/59a77ba6-6c2f-4a5b-9ef5-b7594b5bb342)











