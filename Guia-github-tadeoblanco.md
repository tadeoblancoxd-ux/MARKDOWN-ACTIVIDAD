Guía práctica: Crear un repositorio y subirlo a GitHub
1. ¿Qué es GitHub?

GitHub es una plataforma online que permite almacenar proyectos y código utilizando Git. Los repositorios de GitHub permiten guardar los archivos de un proyecto, realizar cambios y mantener un historial de versiones.

En esta guía aprenderemos a crear un repositorio desde cero y subir un proyecto a GitHub.

2. Requisitos

Para realizar esta actividad necesitamos:

Una cuenta de GitHub.
Tener instalado Git en la computadora.
Un editor de código, por ejemplo Visual Studio Code (VS Code).
Un proyecto o carpeta con los archivos que queremos subir.
3. Crear una cuenta en GitHub
Ingresar a GitHub.
Seleccionar Sign up.
Completar el registro con un correo electrónico y una contraseña.
Verificar la cuenta si GitHub lo solicita.
Iniciar sesión.
4. Crear un nuevo repositorio

Una vez iniciada la sesión:

En GitHub, seleccionar New repository.
Escribir un nombre para el repositorio. Por ejemplo:
mi-primer-repositorio

Elegir si el repositorio será público (Public) o privado (Private).
Opcionalmente, agregar una descripción.
Se puede seleccionar Add a README file para crear un archivo README automáticamente.
Presionar Create repository.

El repositorio estará creado, pero todavía debemos colocar nuestro proyecto dentro de él.

5. Crear o abrir el proyecto en VS Code

Abrir Visual Studio Code y crear una carpeta para el proyecto.

Por ejemplo:

mi-primer-repositorio/
├── index.html
├── estilos.css
└── README.md


También podemos abrir una carpeta existente desde:

File → Open Folder

6. Inicializar Git

Abrir la terminal de VS Code desde:

Terminal → New Terminal

Dentro de la carpeta del proyecto, ejecutar:

git init


Este comando convierte la carpeta del proyecto en un repositorio local de Git.

7. Agregar los archivos al repositorio

Para comprobar qué archivos reconoce Git podemos ejecutar:

git status


Luego agregamos los archivos:

git add .


El punto significa que se agregarán todos los archivos de la carpeta actual.

Volvemos a comprobar el estado:

git status

8. Crear el primer commit

Un commit guarda una versión de los cambios realizados.

Ejecutamos:

git commit -m "Primer commit"


El mensaje entre comillas debe describir brevemente los cambios realizados.

9. Conectar el repositorio local con GitHub

En la página del repositorio de GitHub encontraremos la dirección del repositorio.

Tiene un formato similar a:

https://github.com/USUARIO/mi-primer-repositorio.git


En la terminal ejecutamos:

git remote add origin https://github.com/USUARIO/mi-primer-repositorio.git


Para comprobar que la conexión se realizó correctamente:

git remote -v

10. Subir el proyecto a GitHub

Para enviar los archivos al repositorio online utilizamos:

git branch -M main
git push -u origin main


Git puede solicitar autenticación con nuestra cuenta de GitHub.

Una vez terminado el proceso, actualizamos la página del repositorio en GitHub.

Los archivos del proyecto deberían aparecer allí.

11. Realizar cambios posteriormente

Cuando hagamos modificaciones en el proyecto, debemos repetir el proceso.

Primero comprobamos los cambios:

git status


Después agregamos los archivos modificados:

git add .


Creamos un nuevo commit:

git commit -m "Descripción de los cambios"


Finalmente, subimos los cambios:

git push

12. Resumen de comandos

Los comandos principales que utilizamos son:

git init
git status
git add .
git commit -m "Primer commit"
git remote add origin URL_DEL_REPOSITORIO
git branch -M main
git push -u origin main


Para futuras modificaciones:

git add .
git commit -m "Descripción de los cambios"
git push

13. Comprobar que el repositorio funciona

Para verificar que todo salió correctamente:

Entrar a GitHub.
Abrir nuestro repositorio.
Comprobar que aparecen los archivos del proyecto.
Seleccionar algún archivo para comprobar que su contenido fue subido correctamente.
Revisar que el último commit aparezca en el historial.
14. Conclusión

Git y GitHub permiten mantener nuestros proyectos organizados y disponibles online. Git se utiliza principalmente para controlar las versiones de los archivos de manera local, mientras que GitHub permite almacenar y compartir esos repositorios en Internet.

El flujo básico que debemos recordar es:

Modificar → git add → git commit → git push

De esta manera podemos mantener nuestro proyecto actualizado en GitHub cada vez que realicemos nuevos cambios.