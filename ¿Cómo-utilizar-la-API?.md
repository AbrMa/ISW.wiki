# Utilización API

Utilizar algún programa como [postman](https://www.postman.com/) o la extensión de vs code [thunder client](https://www.thunderclient.com/) para generar las peticiones.

## Creación médico

Hacer una petición `post` a la ruta `/user`

<img width="1035" alt="Captura de pantalla 2023-06-08 a la(s) 13 20 58" src="https://github.com/AbrMa/ISW/assets/8070765/457fb76b-bdb8-4eb0-85e1-c77d1d418858">


En caso de ser creado de manera exitosa se debe de recibir un token como respuesta, dicho token será utilizado para acceder a las rutas protegidas 

<img width="585" alt="Captura de pantalla 2023-06-04 a la(s) 22 58 26" src="https://github.com/AbrMa/ISW/assets/8070765/be6c48e7-3698-4d34-8f1a-8a811a265c31">

La creación del usuario se debe ver reflejada en la base de datos del sistema, la cual podemos consultar si corremos el siguiente comando en el directorio de `api`

```console
$ npx prisma studio
```

<img width="687" alt="Captura de pantalla 2023-06-04 a la(s) 23 52 49" src="https://github.com/AbrMa/ISW/assets/8070765/b6b53901-3224-4344-aea0-72aa24b676d8">

## Inicio de sesión como médico

Hacer una petición `post` con el usuario y la contraseña a la ruta `/signin`, en caso de ser ejecutado correctamente como respuesta se nos debe de regresar un json con el token

<img width="1036" alt="Captura de pantalla 2023-06-08 a la(s) 13 21 26" src="https://github.com/AbrMa/ISW/assets/8070765/ca74d2b5-c304-48b1-8318-7f5d14448e12">

Si la contraseña o el usuario son incorrectos se deberá de regresar el siguiente error

<img width="1042" alt="Captura de pantalla 2023-06-08 a la(s) 13 21 47" src="https://github.com/AbrMa/ISW/assets/8070765/568cf353-f6fc-4882-96a5-5589a2b3b391">

