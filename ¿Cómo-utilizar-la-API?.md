En la siguiente wiki se describe de manera general el uso de la api, algunos de los cuerpos de los json mostrados están desactualizados, para mayor información ver el archivo de `api/src/router.ts`

# Utilización API

Utilizar algún programa como [postman](https://www.postman.com/) o la extensión de vs code [thunder client](https://www.thunderclient.com/) para generar las peticiones.

## Creación usuario

Hacer una petición `post` a la ruta `/user`, la petición deberá contener un json como se muestra en la siguiente imagen

<img width="1033" alt="Captura de pantalla 2023-06-22 a la(s) 21 25 37" src="https://github.com/AbrMa/ISW/assets/8070765/cd891373-8557-4b44-852c-9fd7b8a1859d">


En caso de ser creado de manera exitosa se debe de recibir un token como respuesta, dicho token será utilizado para acceder a las rutas protegidas 


La creación del usuario se debe ver reflejada en la base de datos del sistema, la cual podemos consultar si corremos el siguiente comando en el directorio de `api`

```console
$ npx prisma studio
```


## Inicio de sesión

Hacer una petición `post` con el usuario y la contraseña a la ruta `/signin`, en caso de ser ejecutado correctamente como respuesta se nos debe de regresar un json con el token, la petición deberá contener un json como se muestra en la siguiente imagen

<img width="635" alt="Captura de pantalla 2023-06-22 a la(s) 21 28 11" src="https://github.com/AbrMa/ISW/assets/8070765/08d1fd9c-69a4-4942-b951-84bc310d824b">



## Medicamentos

Todas las rutas de medicamentos están protegidas y montadas en `/api` para poder acceder a ellas se debe de utilizar un token válido de alguno de los usuarios previamente registrados

### Obtener todos los medicamentos de un paciente

Se debe mandar una petición `GET` a la ruta `api/medicamento/` con un token válido de la siguiente manera, en caso de que el usuario no tenga registrado ni un solo medicamento el arreglo deberá regresar vacío


<img width="643" alt="Captura de pantalla 2023-06-22 a la(s) 21 28 36" src="https://github.com/AbrMa/ISW/assets/8070765/9178c08f-387e-4ac6-ae0c-53d546d8de5d">

### Obtener un medicamento de acuerdo a su id

Se debe mandar una petición `GET` a la ruta `api/medicamento/<id_medicamento>` con un token válido de la siguiente manera, en caso de que ese medicamento no exista o no este asociado al paciente debe de regresarnos un valor nulo 

<img width="830" alt="Captura de pantalla 2023-06-22 a la(s) 21 30 10" src="https://github.com/AbrMa/ISW/assets/8070765/3bb1f017-033e-4d79-84e0-8175fd20734c">


### Creación de un medicamento

Se debe mandar una petición `POST` a la ruta `api/medicamento/` con un token válido de la siguiente manera, la petición deberá contener un json como se muestra en la siguiente imagen

<img width="811" alt="Captura de pantalla 2023-06-22 a la(s) 21 30 40" src="https://github.com/AbrMa/ISW/assets/8070765/6932b512-33ec-4013-b6a8-8ed3d9eb3667">


### Actualización de un medicamento

Se debe mandar una petición `PUT` a la ruta `api/medicamento/<id_medicamento>` con un token válido de la siguiente manera, de momento si el medicamento no existe el servidor va a tronar, la petición deberá contener un json como se muestra en la siguiente imagen
 
<img width="811" alt="Captura de pantalla 2023-06-22 a la(s) 21 31 15" src="https://github.com/AbrMa/ISW/assets/8070765/9e232411-25c5-4975-98fa-df8dc2541a51">


### Borrar un medicamento

Se debe mandar una petición `DELETE` a la ruta `api/medicamento/<id_medicamento>` con un token válido de la siguiente manera, de momento si el medicamento no existe el servidor va a tronar
 
<img width="814" alt="Captura de pantalla 2023-06-22 a la(s) 21 31 45" src="https://github.com/AbrMa/ISW/assets/8070765/24852120-3c7c-4f57-83fe-1215214bde31">


## Dietas

Todas las rutas de dietas están protegidas y montadas en `/api` para poder acceder a ellas se debe de utilizar un token válido de alguno de los usuarios previamente registrados

### Obtener todas las dietas de un paciente

Se debe mandar una petición `GET` a la ruta `api/dieta/` con un token válido de la siguiente manera, en caso de que el usuario no tenga registrado ni una sola dieta el arreglo deberá regresar vacío


<img width="817" alt="Captura de pantalla 2023-06-22 a la(s) 21 32 08" src="https://github.com/AbrMa/ISW/assets/8070765/af3ef981-8f71-4f1f-8b01-a6fcdb04c2f7">

### Obtener una dieta de acuerdo a su id

Se debe mandar una petición `GET` a la ruta `api/dieta/<id_dieta>` con un token válido de la siguiente manera, en caso de que esa dieta no exista o no este asociado al paciente debe de regresarnos un valor nulo 


<img width="794" alt="Captura de pantalla 2023-06-22 a la(s) 21 32 40" src="https://github.com/AbrMa/ISW/assets/8070765/7afe55ef-7fe6-46b7-8719-b936c2bdc2f8">

### Creación de una dieta

Se debe mandar una petición `POST` a la ruta `api/dieta/` con un token válido de la siguiente manera, la petición deberá contener un json como se muestra en la siguiente imagen

<img width="815" alt="Captura de pantalla 2023-06-22 a la(s) 21 32 57" src="https://github.com/AbrMa/ISW/assets/8070765/d07d50e9-7d16-415e-a0c9-5353abbbb15a">


### Actualización de una dieta

Se debe mandar una petición `PUT` a la ruta `api/dieta/<id_dieta>` con un token válido de la siguiente manera, de momento si la dieta no existe el servidor va a tronar, la petición deberá contener un json como se muestra en la siguiente imagen

<img width="796" alt="Captura de pantalla 2023-06-22 a la(s) 21 33 43" src="https://github.com/AbrMa/ISW/assets/8070765/c79e21bd-1710-4fbd-ae0b-e58556dbc20a">


### Borrar una dieta

Se debe mandar una petición `DELETE` a la ruta `api/dieta/<id_dieta>` con un token válido de la siguiente manera, de momento si la dieta no existe el servidor va a tronar
 
<img width="827" alt="Captura de pantalla 2023-06-22 a la(s) 21 33 59" src="https://github.com/AbrMa/ISW/assets/8070765/626f4564-e04f-46c0-b6b7-e5daa80fd8f2">


