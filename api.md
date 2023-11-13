## APIs Pago con DaviPlata

**Prerrequisitos**

-   Contar con una cuenta de desarrollador registrada en el Portal de Desarrolladores de Davivienda.
-   Haber descargado e instalado Postman.
-   Contar con el certificado SSL para invocar las API.[Descargar](https://conectesunegocio.daviplata.com/sites/default/files/2023-01/DaviviendaLab_2023.zip)

## Paso 1- Configurar el certificado SSL en Postman**

1.  Ingrese a Postman.
3.  Haz clic en el icono de la llave **"Configuración"**.


![image](https://github.com/KevinDPantoja/Open-Banking/assets/85516749/66857ba2-cb18-487c-9071-209bc8b6b999)
> **como se observa en la Imagen 1.** 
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

