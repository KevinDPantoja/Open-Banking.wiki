Supongamos que queremos crear un banco al cual deseamos vincular cuentas bancarias y hacer transferencias a esas cuentas, veamos este ejemplo practico:

## Creación del banco

![image](https://github.com/KevinDPantoja/Open-Banking/assets/117990470/9f36dffb-e036-4d9b-af6e-30151cbfbcdb)


Perfecto!, entonces el banco se llama Banco Star, el cual tiene un id, un código de banco, logo, sitio web y una dirección.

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

Como podemos ver, esas cuentas tienen un monto de cero, hagamos transferencias


