# APIs Utilizadas

Url base: 

`https://apisandbox.openbankproject.com`

Endpoints:

| Método HTTP | Nombre | Ruta  | Descripción |
|------------|------------|------------|------------|
| POST       | Authenticate | `/my/logins/direct` | Autenticar al usuario y devolver un token. |
| POST       | Add Entitlement for a User | `/obp/v5.1.0/users/USER_ID/entitlements` | Crear derechos y otorgar roles a usuarios. |
| POST       | Create Bank | `/obp/v5.1.0/banks`   | Crear un nuevo banco (Acceso autenticado). Al usuario que cree esto se le asignará automáticamente el rol _`CanCreateEntitlementAtOneBank`_. Así el Usuario puede gestionar el banco que crea y asignar Roles a otros Usuarios. |
| POST       | Create Account | `/obp/v5.1.0/banks/{BANK_ID}/accounts`   | Cree una cuenta en el banco especificado por `BANK_ID`. El Usuario puede crear una Cuenta para sí mismo, o para el Usuario que tiene el `USER_ID` especificado en el body del POST request. |
| GET        | Get User (Current) | `/obp/v5.1.0/users/current`   | Obtiene los datos del usuario que se encuentra autenticado |
| GET        | Get User id (Current) | `/obp/v5.1.0/users/current/user_id`   | Obtiene el `USER_ID` del usuario que se encuentra autenticado |
| GET        | Get Accounts at Bank | `/obp/v5.1.0/banks/BANK_ID/accounts`   | Devuelve la lista de cuentas a las que el usuario tiene acceso, en el banco identificado con `BANK_ID`  |
| GET        | Get Account Balances | `/obp/v5.1.0/banks/BANK_ID/accounts/ACCOUNT_ID`   | Obtiene los datos del balance de una cuenta bancaria, identificada con `ACCOUNT_ID` de un banco identificado con `BANK_ID`  |