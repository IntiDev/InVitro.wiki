## Autenticación de usuarios: Firebase Authentication

Firebase comprende un conjunto de soluciones para el backend que permite agilizar el desarrollo web. Soportado por Google y con una capa gratuita para hacer despliegues en desarrollo, se convirtió en la opción para desarrollar In Vitro dado el tiempo inicial establecido de solo 15 días. FB Authentication nos brindaba otra ventaja y era la seguridad, ya que no teníamos que hacer encriptaciones especiales en la base de datos debido a que la información era manejada por la plataforma.

Este servicio permite la creación de usuarios con datos básicos tales como el nombre, el correo y la contraseña, incluso su estado. No requiere de un nombre de usuario ya que el correo es el identificador universal que utiliza Firebase Auth.

## Base de datos: Cloud Firestore

Si bien Firebase Authentication nos facilitaba la creación y actualización de usuarios, no nos permitía añadir otra información adicional como los números de contacto, el rol del usuario o el tipo de documento de identificación. Es allí donde se añadió un paso adicional en el código para que una vez realizada la correcta creación o actualización de información del usuario, se ingresara esta información en la base de datos en una colección de Cloud Firestore. Por otro lado, la información de las historias clínicas y los exámenes se crearon también en otras colecciones, procurando mantener un solo nivel de documentos (es decir, que no existieran documentos anidados que dificultaran los query).

Se prefirió Cloud Firestore sobre Realtime Database según recomendación dadas en el curso de Cloud Functions de Platzi.

## Notificaciones: Firebase Cloud Functions

Firebase cuenta con una posibilidad de ejecutar funciones de manera automática cada vez que se produce un evento dentro de la plataforma, llamado Cloud Functions. Estas funciones son útiles cuando dentro de nuestro proyecto deseamos realizar acciones cada vez que surge una modificación en la base de datos, como por ejemplo el envío de un email cada vez que:

Se crea un nuevo usuario.
Se suben los resultados de los exámenes.
El código de las funciones se sube directamente a la plataforma y no es necesario incluirlo dentro del backend integrado. Gracias a la opción CLI se pueden realizar todas las configuraciones (como variables de entorno), testing y despliegues desde la consola

## Endpoints: NodeJS + ExpressJS

Si bien las funcionalidades de Firebase pueden añadirse directamente al Front End y desde allí hacer las llamadas a las API, se integró finalmente en un repositorio de NodeJS tanto la autenticación como las demás operaciones con base de datos. De esta manera, es posible a futuro cambiar de plataforma en el front (por ejemplo a Angular, Vue, Svelte) sin tener que readaptar el código que ejecuta la manipulación de la información.

Para el testing, nos apoyamos con Postman, de manera que no tuvimos que esperar a que el equipo de Front End terminara su parte para probar el código que se iba desarrollando.

# DOCUMENTACIÓN IN-VITRO BACKEND API
- ## FEATURES Y RUTAS ##
    - ### Login. ###
        - Local: http://localhost:XXXX/login 
        - API: https://invitro-api.herokuapp.com/login
    - ### Creación de usuarios. ###
        - Local: http://localhost:XXXX/user 
        - API: https://invitro-api.herokuapp.com/user
    - ### Creación de múltiples usuarios mediante archivos .csv. ###
        - Local: http://localhost:XXXX/uploadcsv 
        - API: https://invitro-api.herokuapp.com/uploadcsv
    - ### Creación de consultas y Asignación de exámenes. ###
        - Local: http://localhost:XXXX/consult
        - API: https://invitro-api.herokuapp.com/consult
    - ### Cargar de resultados. ###
        - Local: http://localhost:XXXX/result
        - API: https://invitro-api.herokuapp.com/result

## CREACIÓN DE USUARIOS.
### Peticiones HTTP

### GET user/ 

##### LIST USERS

Un simple llamado GET a la ruta “/user” retornará un arreglo “users” con la información de todos los usuarios. (Sin incluir consultas y exámenes que pudiesen tener asignados). En formato JSON.
~~~
{
"User": [
    {
        "id": "MOORO25631EREW25",
        "UserData": {
            "lastName": "User",
            "name": "New",
            "numberContact": 555555,
            "email": "newuser@gmail.com",
            "rol": "Admin",
            "identityNumber": "MOORO25631EREW25",
            "userStatus": true,
            "documentType": "INE"
        }
    }
],
    "message": "Users listed correctly"
}
~~~

##### DONDE: 
email, name, lastName, numberContact: son información personal del paciente.
 
documentType: Es el tipo de identificación personal con la que el usuario realizará su registro.

identityNumber: Es un número de identificación único presente en el "documentType" del usuario.

rol: Define la función que cumple el usuario dentro de la plataforma. Y sus permisos dentro de la misma.

userStatus: Define si el usuario se encuentra vigente dentro de la plataforma. Los usuarios NO DEBEN ser eliminados. Por lo que se tiene la opción de desactivarlos para denegar su acceso al sitio.

### GET user/userId

##### GET ONE USER

Retorna la información completa de un usuario (es decir, incluye sus consultas y exámenes asignados al paciente).

~~~
{
"User": [
    {
        "id": "MOORO25631EREW25",
        "UserData": {
            "lastName": "User",
            "name": "New",
            "numberContact": 555555,
            "email": "newuser@gmail.com",
            "rol": "Admin",
            "identityNumber": "MOORO25631EREW25",
            "userStatus": true,
            "documentType": "INE"
        },
        "ClinicHistory": [],
        "Exams": []
    }
],
    "message": "Users listed correctly"
}
~~~

### POST user/
Realiza la creación y autenticación de un usuario en Firebase Authentication y Firestore.
- Durante la creación de un usuario ocurren múltiples procesos:
    - Autenticación en firestore con email y contraseña.
    - Nuevo Documento (con la información contenida en el body de la petición). dentro de la colección “user” en firestore. Tomando el número de identificación “identityNumber” como ID del documento.
    - Nuevo Documento dentro de la colección “clinicHistory” en firestore. Tomando el número de identificación “identityNumber” como ID del documento.
    - Nuevo Documento dentro de la colección “exam” en firestore. Tomando el número de identificación “identityNumber” como ID del documento.
##### Body de la petición.
~~~
{
    "email": "newuser@gmail.com",
    "name": "New",
    "lastName": "User",
    "documentType": "INE",
    "identityNumber": "MOORO25631EREW25",
    "numberContact": 555555,
    "rol": "Admin"
}
~~~

Al concluir, la API retorna el Email, el Número de Identidad y el status message de la petición.
~~~
{
    "email": "newuser@gmail.com",
    "identityNumber": "MOORO25631EREW25",
    "result": "User created correctly"
}
~~~

### PUT user/userId

##### UPDATE USER

A partir de la información que se recibe en el body de la petición se ejecuta una acción.

#### HABILITAR Y DESHABILITAR USUARIOS
Habilita o deshabilita una cuenta dentro de firebase authentication. (Si una cuenta está deshabilitada no tendrá acceso a la aplicación).
##### Body de la petición.

~~~
{
    "email": "newuser@gmail.com",
    "disabled": true
}
~~~
Este estatus también se verá reflejado en el perfil del usuario en firestore. cambiando la propiedad “userStatus”.

#### ACTUALIZA EMAIL
Actualiza el email de un usuario en firebase authentication y en su documento en firestore. Es necesario que el usuario envié su correo actual y su nuevo correo.
##### Body de la petición.
~~~
{
    "currentEmail": "newuser@gmail.com",
    "newEmail": "new@email.com"
}
~~~

#### ACTUALIZAR INFORMACIÓN DEL USUARIO
En caso de que se requiera actualizar alguno de los campos que conforman a la información personal del usuario. (name, lastName, numberContact). (Por el momento no es posible actualizar el rol y el número de identificación “identityNumber”).
##### Body de la petición.
~~~
{
    “name”: “New Name”,
    “lastName”: “New Last Name”,
    “numberContact”: 5584852325
}
~~~

## CREACIÓN DE MULTIPLES USUARIOS MEDIANTE ARCHIVO .CSV.
## CREACIÓN DE CONSULTAS Y ASIGNACIÓN DE EXÁMENES.
## CARGA DE RESULTADOS.