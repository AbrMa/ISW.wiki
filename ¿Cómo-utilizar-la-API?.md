# Utilización API

Utilizar algún programa como [postman](https://www.postman.com/) o la extensión de vs code [thunder client](https://www.thunderclient.com/) para generar las peticiones.

## Creación usuario

Hacer una petición `post` a la ruta `/user`, la petición deberá contener un json como se muestra en la siguiente imagen

<img width="1035" alt="Captura de pantalla 2023-06-08 a la(s) 13 20 58" src="https://github.com/AbrMa/ISW/assets/8070765/457fb76b-bdb8-4eb0-85e1-c77d1d418858">


En caso de ser creado de manera exitosa se debe de recibir un token como respuesta, dicho token será utilizado para acceder a las rutas protegidas 

<img width="585" alt="Captura de pantalla 2023-06-04 a la(s) 22 58 26" src="https://github.com/AbrMa/ISW/assets/8070765/be6c48e7-3698-4d34-8f1a-8a811a265c31">

La creación del usuario se debe ver reflejada en la base de datos del sistema, la cual podemos consultar si corremos el siguiente comando en el directorio de `api`

```console
$ npx prisma studio
```

<img width="687" alt="Captura de pantalla 2023-06-04 a la(s) 23 52 49" src="https://github.com/AbrMa/ISW/assets/8070765/b6b53901-3224-4344-aea0-72aa24b676d8">

## Inicio de sesión

Hacer una petición `post` con el usuario y la contraseña a la ruta `/signin`, en caso de ser ejecutado correctamente como respuesta se nos debe de regresar un json con el token, la petición deberá contener un json como se muestra en la siguiente imagen

<img width="1036" alt="Captura de pantalla 2023-06-08 a la(s) 13 21 26" src="https://github.com/AbrMa/ISW/assets/8070765/ae27b0bf-dbfb-437e-9ab0-7d9ecce2b434">

Si la contraseña o el usuario son incorrectos se deberá de regresar el siguiente error

<img width="1042" alt="Captura de pantalla 2023-06-08 a la(s) 13 21 47" src="https://github.com/AbrMa/ISW/assets/8070765/568cf353-f6fc-4882-96a5-5589a2b3b391">

## Medicamentos

Todas las rutas de medicamentos están protegidas y montadas en `/api` para poder acceder a ellas se debe de utilizar un token válido de alguno de los usuarios previamente registrados

### Obtener todos los medicamentos de un paciente

Se debe mandar una petición `GET` a la ruta `api/medicamento/` con un token válido de la siguiente manera, en caso de que el usuario no tenga registrado ni un solo medicamento el arreglo deberá regresar vacío

<img width="990" alt="getAllMedicamentos Usuario con medicamentos" src="https://github.com/AbrMa/ISW/assets/8070765/1873ab37-58a1-4c40-9877-e58dc697ad68">

<img width="988" alt="getAllMedicamentos Usuario sin medicamentos" src="https://github.com/AbrMa/ISW/assets/8070765/2768a5bd-db2c-448d-a32b-2b1160c285e9">

### Obtener un medicamento de acuerdo a su id

Se debe mandar una petición `GET` a la ruta `api/medicamento/<id_medicamento>` con un token válido de la siguiente manera, en caso de que ese medicamento no exista o no este asociado al paciente debe de regresarnos un valor nulo 

<img width="988" alt="getOneMedicamento valido" src="https://github.com/AbrMa/ISW/assets/8070765/144b123b-41b8-4f6a-ae9b-45fa4deb93df">

<img width="974" alt="getOneMedicamento no valido" src="https://github.com/AbrMa/ISW/assets/8070765/6f00fc03-4c7e-4be0-beac-729387f73e3c">

### Creación de un medicamento

Se debe mandar una petición `POST` a la ruta `api/medicamento/` con un token válido de la siguiente manera, la petición deberá contener un json como se muestra en la siguiente imagen

<img width="973" alt="createMedicamento" src="https://github.com/AbrMa/ISW/assets/8070765/def16748-7418-420d-8b44-451d1f38135b">

### Actualización de un medicamento

Se debe mandar una petición `PUT` a la ruta `api/medicamento/<id_medicamento>` con un token válido de la siguiente manera, de momento si el medicamento no existe el servidor va a tronar, la petición deberá contener un json como se muestra en la siguiente imagen
 
<img width="978" alt="updateMedicamento" src="https://github.com/AbrMa/ISW/assets/8070765/f67c39ef-10bb-4b3c-beb0-73f04b005621">

### Borrar un medicamento

Se debe mandar una petición `DELETE` a la ruta `api/medicamento/<id_medicamento>` con un token válido de la siguiente manera, de momento si el medicamento no existe el servidor va a tronar
 
<img width="854" alt="deleteMedicamento" src="https://github.com/AbrMa/ISW/assets/8070765/70f1d810-4504-4a53-900c-e7a6bf7ac4a5">


