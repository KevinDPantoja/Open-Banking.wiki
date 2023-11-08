# Transacciones

A fin de hacer transacciones a una cuenta bancaria disponemos de 3 categorías dedicadas al tema de transacciones. Por el momento veamos las siguientes APIs disponibles hasta el momento para la categoría de requests para transacciones:


![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/779f2db5-c5d6-47d0-b9a9-47a48aa54e07)


Por el momento procederemos a hacer uso de la API llamada [Create Transaction Request (ACCOUNT)](https://apiexplorersandbox.openbankproject.com/?locale=en_GB#OBPv4_0_0-createTransactionRequestAccount), esta API permite hacer una transferencia a una cuenta que pertenece a un banco creado previamente.

La documentación destaca estos beneficios:

Las solicitudes de transacciones satisfacen los requisitos de PSD2 de esta manera:

1) Una transacción puede iniciarse mediante una aplicación de un tercero.
2) Se informa al cliente del cargo en el que incurrirá.
3) La llamada admite autenticación delegada (OAuth)

Y el endpoint requiere estos parámetros en la URL

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/eb3ab10a-835b-45e8-b67f-ad81411574d5)

Veamos como hacerlo, según la documentación podemos poner el endpoint así:

``` json

https://apisandbox.openbankproject.com/obp/v5.1.0/banks/BANK_ID/accounts/ACCOUNT_ID/VIEW_ID/transaction-request-types/ACCOUNT/transaction-requests

```

En donde:

* BANK_ID es el id del banco creado previamente
* ACCOUNT_ID es el id de la cuenta creada previamente
* VIEW_ID ( según la documentación se puede dejar como owner)


#### Header

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/1a91577c-5352-401b-9cf7-7bb5bb3666d0)


####  Body

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/b71ebd63-54e2-4bcd-9f03-463c83ff5cf1)

``` json

{  "to":{    
    "bank_id":"BancoTest", 
    "account_id":"ceb56fac-1865-4199-837a-2ba0fed01899"  
    },
      "value":{    "currency":"EUR",
          "amount":"1"  
          },
          "description":"Este es un ejemplo de prueba"
}

```

####  Respuesta JSON

Veamos la respuesta:

``` json
{
    "id": "aa4f5354-f3af-454c-8095-27122a3be4a9",
    "type": "ACCOUNT",
    "from": {
        "bank_id": "BancoTest",
        "account_id": "ceb56fac-1865-4199-837a-2ba0fed01899"
    },
    "details": {
        "to_sandbox_tan": {
            "bank_id": "BancoTest",
            "account_id": "ceb56fac-1865-4199-837a-2ba0fed01899"
        },
        "value": {
            "currency": "EUR",
            "amount": "1"
        },
        "description": "Este es un ejemplo de prueba"
    },
    "transaction_ids": [
        "61c5f36a-2f1c-475e-b089-ad573303d660"
    ],
    "status": "COMPLETED",
    "start_date": "2023-11-08T15:53:14Z",
    "end_date": "2023-11-08T15:53:14Z",
    "challenges": [],
    "charge": {
        "summary": "Total charges for completed transaction",
        "value": {
            "currency": "EUR",
            "amount": "2.0"
        }
    }
}

```

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/a8e05e3b-d711-4fe9-bb50-c9677fa3b795)







