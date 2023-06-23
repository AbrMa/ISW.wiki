Clonar repo

```console
$ git clone https://github.com/AbrMa/ISW.git
```

Hay que verificar que nos encontremos en la rama principal

```console
$ git status
> On branch main
> Your branch is up to date with 'origin/main'.
> nothing to commit, working tree clean
```

Creamos una rama, podemos verificar con el comando `git status`

```console
$ git checkout -b <nombre de la rama>
```

Una vez que tengamos las modificaciones podemos agregar los archivos con 

```console
$ git add <nombre archivos>
```

O agregar todos los cambios con 

```console
$ git add .
```

Agregamos comentarios para los cambios 

```console
$ git commit -m "<comentatios sobre los cambios>"
```

Es importante revisar que tengamos los últimos cambios con 

```console
$ git pull origin main
```

Finalmente subimos los cambios 

```console
$ git push origin <nombre de la rama>
```

En la página del repo se debe de ver el siguiente botón, le damos click 

<img width="910" alt="241630984-ab3f087d-4529-45e7-83f7-5cc936355993" src="https://github.com/AbrMa/ISW/assets/8070765/d968b8da-a67b-43be-954f-f1ec279545ef">


Damos una breve descripción de los cambios, podemos incluir capturas de pantalla etc. para hacer más comprensible el PR, y pulsamos el botón de "Create Pull Request"

<img width="925" alt="241631966-3478bac8-a8e5-46d1-a972-c8758d9aef5a" src="https://github.com/AbrMa/ISW/assets/8070765/e90229de-41c9-4e8a-b5fb-f4207e8e6d35">


Agregamos reviewers para nuestro PR 

<img width="361" alt="241632179-8ab25a21-d14d-45ba-afbd-22d9a953a671" src="https://github.com/AbrMa/ISW/assets/8070765/13e905df-929c-4c9f-a712-ac5c278a1995">


Finalmente cuando ya tengamos aprovaciones pulsamos en el botón de "Merge Pull Request" y confirmamos

<img width="938" alt="241634655-d2b50049-2e6a-43e2-af1e-7ccbede85615" src="https://github.com/AbrMa/ISW/assets/8070765/e07b362b-e15e-4056-9a3b-b733cf9011ea">
