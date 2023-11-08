Supongamos que queremos crear un banco al cual deseamos vincular cuentas bancarias y hacer transferencias a esas cuentas, veamos este ejemplo practico:

## Creación del banco

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/9f36dffb-e036-4d9b-af6e-30151cbfbcdb)


Perfecto!, entonces el banco se llama Banco Star, el cual tiene un id, un código de banco, logo, sitio web y una dirección. Por supuesto que es posible agregar mas atributos a este banco por medio de la API [Create Bank Attribute](https://apiexplorersandbox.openbankproject.com/?locale=en_GB#OBPv4_0_0-createBankAttribute)

## Creación de las cuentas bancarias

Ahora creemos cuentas bancarias vinculadas al Banco Star


![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/4440385e-d0d6-4a45-b6f0-361f571ae541)


Vemos que esta cuenta tiene diferentes atributos como:

* El dueño de la cuenta
* La moneda que maneja
* Un balance que incluye el tipo de moneda y un monto de dinero en esa cuenta
* Y una dirección, entre otros

Es de aclarar que es posible agregar mas atributos a una cuenta por medio de una API llamada [Create Account Attribute](https://apiexplorersandbox.openbankproject.com/?locale=en_GB#OBPv3_1_0-createAccountAttribute) y asi podremos agregar los atributos que deseemos.

Creemos otra cuenta:


![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/ddf7fb28-2953-4192-b846-da73417cf251)


A diferencia de la otra cuenta esta tiene tipo de moneda USD o dólares americanos. Ahora bien, ¿es posible ver las cuentas que tiene un banco? Claro que si, veamos:


![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/9e2cd39b-a19b-4dc7-bdd2-ec08f810750c)


## Transacciones 

Como podemos ver, esas cuentas tienen un monto de cero, como ya hemos visto podemos usar la API [Create Transaction Request (ACCOUNT)](https://apiexplorersandbox.openbankproject.com/?locale=en_GB#OBPv4_0_0-createTransactionRequestAccount) para hacer transferencias, hagamos una transferencia de 4 euros a la cuenta de David Vergara, veamos:


![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/b593a646-19c2-4e74-ac23-df7796e1be9a)


Ahora veamos el balance de la cuenta usando la API [Get Account Balances](https://apiexplorersandbox.openbankproject.com/?locale=en_GB#OBPv4_0_0-getBankAccountBalances)


![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/3e3bcfad-6ada-4815-90ac-51c81f82d5bf)


Es interesante que en la respuesta vemos que el monto total de esa cuenta es de 4.3 y es que internamente las APIs de Open Banking Project hacen una conversión de moneda, de manera que como en este caso hicimos una transferencia de 4 euros eso equivale a 4.3 dolares.







