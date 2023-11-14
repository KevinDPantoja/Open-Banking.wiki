## APIs Pago con DaviPlata

**Prerrequisitos**

-   Contar con una cuenta de desarrollador registrada en el Portal de Desarrolladores de Davivienda.
-   Haber descargado e instalado Postman.
-   Contar con el certificado SSL para invocar las API.[Descargar](https://conectesunegocio.daviplata.com/sites/default/files/2023-01/DaviviendaLab_2023.zip)

## Paso 1- Configurar el certificado SSL en Postman**

1.  Ingrese a Postman.
3.  Haz clic en el icono de la llave **"Configuración"**.


![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/66857ba2-cb18-487c-9071-209bc8b6b999)
> **Imagen 1.** 
4.  En la pestaña **"Certificados"** haz clic en la opción **"Agregar certificado"**.
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/d8c34c34-24f4-44e0-811b-ce7414cec5ca)
> **Imagen 2.** 
5.  Agrega el host que es **"apislab.daviplata.com"**.
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/cd1f2aac-7e3d-49b4-b19e-7dc5b577020e)
> **Imagen 3.** 
6.  En el espacio donde dice **"CRT"** selecciona el archivo con la extensión **".cer "**.
7.  En el espacio donde dice **"KEY"** selecciona el archivo con la extensión **".pem "**.
8.  En el espacio donde dice **"PFX"** no selecciona nada.
9.  Los campos **"Archivo PFX"** y **"Frase de contraseña"** deben estar en blanco.
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/3b5972b4-48c5-4ea3-9fd5-24e64824e40a)
> **Imagen 4.** 
## **Paso 2: Crear una colección en Postman**

1.  En el menú vertical del lado izquierdo, dentro de la pestaña "Colecciones" haz clic en el botón "+ Nueva Colección".
2.  En la ventana que se abre, asigna un nombre en el campo "Name" y haz clic en el botón "Create".
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/db5d0370-21c4-4d17-a51a-6dc27524a4cf)
> **Imagen 5.** 
## **Paso 3: Agregar la API OAUTH SERVER2SERVER**

1.  Abre la colección creada y haz clic en la opción el botón de **"..."**, después de esto haz clic en la opción de **"Add Request"**.
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/9cffdb3a-6745-4f65-ac43-ea972b9d5e52)
> **Imagen 6.** 
    
2.  En esta ventana asigna datos en el campo de "Name Request", se sugiere colocar un índice con el número del orden del llamado de la API y el nombre de la API. (1_Servidor2Servidor).

![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/edaa6f1f-a546-4f3b-a8a4-b1a20791b324)
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/57b64d01-0408-4b34-b319-2e5553b2a888)
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/e5c1c7c9-9eda-43c9-ac5b-56a63793f50c)
> **Imagen 7.**                                    > **Imagen 8.**                                  > **Imagen 9.** 

    
3.  Dentro de esta documentación tendremos en cuenta la siguiente información a cargar dentro de Postman:
    
    -   El método lo encontramos dentro de la documentación el cual es POST.
    -   La URL (ENDPOINT) a cargar es: https://apislab.daviplata.com/oauth2Provider/type1/v1/token
    -   Los Headers los cuales están cargados en el mismo espacio de la URL en este es necesario cargar el campo de KEY y el campo de VALUE dentro de Postman.
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/bcada4c5-03af-4401-9ffe-53e68f0a84f9)
> **Imagen 10.** 

4.  En la sección de body, elige la opción Raw e introduce el siguiente código:
    
```
grant_type=client_credentials&client_id=REPLACE&client_secret=REPLACE&scope=daviplata

```
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/5590f7e4-ad18-4918-965e-9dc2b9b0e88d)
> **Imagen 11.** 
5.  En este caso es necesario realizar el cambio en esta línea del Client ID (Es el mismo consumer Key encontrado en su aplicación) y del Client Secret (Es el mismo Consumer Secret encontrado en su aplicación) a partir de la información creada por la aplicación, más abajo encontramos la información del SCOPE el cual aparece relacionado y también debe ser cargado dentro de esta línea, en el ejemplo el de "daviplata".
    
6.  Al tener cargada esta información podemos realizar el consumo de la API, para este proceso debemos dar clic en el Postman en el botón "Enviar".
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/a6d78e74-2f07-4140-8a39-17c211ef6fd3)
> **Imagen 12.** 


## **Paso 4: Agregar API Confirmardaviplata**

1.  Abre la colección creada y haz clic en la opción el botón de **"..."**, después de esto haz clic en la opción de **"Add Request"**.
> **Como se observa en la Imagen 6.** 
    
2.  En esta ventana asigna datos en el campo de "Name Request", se sugiere colocar un índice con el número del orden del llamado de la API y el nombre de la API. (2_CompraDaviplata).  > **Como se observa en la Imagen 6 y 7.** 
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/1ff9801d-2ad0-4d2e-a97b-b51e9446187d)
    
3.  Para crear una compra con DaviPlata a través de Postman, se debe configurar la siguiente información:
Método: POST
URL: https://apislab.daviplata.com/daviplata/v1/compra
Headers: 
- Es necesario cargar el Accept y Content-Type  de la  APIanterior OAUTH SERVER2SERVE
- KEY: x-ibm-client-id
- VALUE: access_token generado en la API OAUTH SERVER2SERVER
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/750dfa32-e72d-478d-be52-44896f53ee27)

4.  En la sección de Body, elegimos la opción Raw e introducimos el siguiente código:
```
{
"valor":  "50",
"numeroIdentificacion":  "REPLACE",
"tipoDocumento":  "REPLACE"
}
```
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/2ac1b14b-7011-4d95-8e76-cf59c0f2820b)

5. Al dar clic sobre el botón "SEND" se enviará la solicitud a la API. La respuesta se mostrará en la sección de "Response". En este caso, la respuesta será la siguiente:
```
{
"idSessionToken":  "10421393",
"fechaExpiracionToken":  "2023-11-14T09:46:28.657-05:00"
}
```
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/4e15c60a-3f33-42bc-9fb0-73dd342f4117)

## **Paso 5: API ReadOTP (Solo Lab)**
**Permite simular la recepción de la OTP en el celular del cliente. Este API solo aplica para el ambiente de laboratorio pues en producción la OTP se envía al celular en el cual se está haciendo la transacción.**

 1.  Abre la colección creada y haz clic en la opción el botón de **"..."**, después de esto haz clic en la opción de **"Add Request"**.
> **Como se observa en la Imagen 6.** 
    
 2. En esta ventana asigna datos en el campo de "Name Request", se sugiere colocar un índice con el número del orden del llamado de la API y el nombre de la API. (3_ReadOTP).      *Como se observa en la Imagen 6 y 7.*

![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/01c8b66a-3178-4081-b987-8304b6d6e8e5)

 3. Para generar un OTP con Daviplata, es  necesario cargar:
 - [ ] URL: **https://apislab.daviplata.com/otpSec/v1/read**.
Headers: 
 - [ ]  Accept  
 - [ ] Content-Type  
 - [ ] x-ibm-client-id

![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/768d161f-3043-40c2-b8b1-dd358387ccb3)

4.  En la sección de Body, elegimos la opción Raw e introducimos el siguiente código:
```
{ 
"typeDocument":"REPLACE",
"numberDocument":"REPLACE",
"noticationType":"API_DAVIPLATA"
 }
```
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/335602de-9b55-4a2c-b16a-d563aae4c296)

5. Al dar clic sobre el botón "SEND" se enviará la solicitud a la API. La respuesta se mostrará en la sección de "Response". En este caso, la respuesta será la siguiente:
```
{
"otp":  "302377"
}
```
![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/39b98de6-0b07-4c90-bac1-d49e89772b8a)


