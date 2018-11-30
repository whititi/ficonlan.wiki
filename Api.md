# GENERAL #

* Las interrogaciones en las URL significa que se envía un parámetro en la dirección(ver descripción correspondiente).
* Para data existen las siguientes opciones:
    * TEXT(n) -> Cualquier letra, número o símbolo con un máximo de n caracteres.
    * EMAIL -> Tiene que tener formato de correo electrónico correcto.
    * PASSWORD -> Tiene que tener al menos 8 caracteres e incluír minúsculas y mayúsculas. Recordar que en los formularios tiene que haber dos inputs, uno para la contraseña y otro para confirmarla.
    * IMAGE -> Tiene que ser el nombre de la imagen(pj: imagen.jpg) con un máximo de 255 caracteres. Los tipos de datos ermitidos son PNG, JPG, JPEG y GIF.
    * DATE -> Formato de fecha válido (dd/mm/yyyy).
    * INT -> Número entero.

# USERS #

Method | URL                   | Description                          | Data
------ | --------------------- | ------------------------------------ | ---------------------
GET    | /api/v1/users         | Devuelve todos los usuarios          | NULL
GET    | /api/v1/users/?       | Devuelve el usuario con dni indicado | NULL
POST   | /api/v1/users         | Inserta un usuario                   | {*dni: TEXT(9), *nick: TEXT(100), *email: EMAIL, *pass: PASSWORD, *name: TEXT(20), *lastname1: TEXT(30), lastname2: TEXT(30), image: IMAGE, date_birth: DATE, *size: TEXT(4)}
POST   | /api/v1/users/login   | Comprueba si el usuario existe       | {*dni: TEXT(9), *pass: PASSWORD}
PUT    | /api/v1/users/?       | Edita el usuario con el dni indicado | {nick: TEXT(100), email: EMAIL, pass: PASSWORD, name: TEXT(20), lastname1: TEXT(30), lastname2: TEXT(30), image: IMAGE, date_birth: DATE, size: TEXT(4)}
DELETE | /api/v1/users/?       | Borra el usuario con el dni indicado | NULL

# EVENTS #

Method | URL                   | Description                        | Data
------ | --------------------- | ---------------------------------- | ---------------------
GET    | /api/v1/events        | Devuelve todos los eventos         | NULL
GET    | /api/v1/events/?      | Devuelve el evento con id indicado | NULL
POST   | /api/v1/events        | Inserta un evento                  | {*name: TEXT(50), *description: TEXT(600), *edition: INT, image: IMAGE, date_start: DATE, date_end: DATE}
PUT    | /api/v1/events/?      | Edita el evento con el id indicado | {name: TEXT(50), description: TEXT(600), edition: INT, image: IMAGE, date_start: DATE, date_end: DATE}
DELETE | /api/v1/events/?      | Borra el evento con el id indicado | NULL