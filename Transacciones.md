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
