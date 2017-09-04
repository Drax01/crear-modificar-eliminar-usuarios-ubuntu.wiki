Welcome to the crear-modificar-eliminar-usuarios-ubuntu wiki!

Autor: José Daniel Cardona Nogueira

# 1. Gestión de usuarios por linea de comandos

Abrimos la terminal, la manera más rápida y fácil es por medio de juego de teclas "Control + Alt + T"

## - Crear usuario:

sudo useradd (+ el nombre del usuario a crear)

Ejemplo:

Voy a crear el usuario scardona

sudo useradd scardona

El usuario se crea, podemos cerrar sesión e iniciar con la sesión de scardona

## - Modificar usuario:

Si nos equivocamos con el nombre del usuario podemos modificarlo con el comando:

sudo usermod -l (nombre de usuario que debe ser - Nombre de usuario a cambiar)

Ejemplo:

Cree la cuenta scardona pero en realidad es silvio para realizar la corrección o el cambio seria:

sudo usermod -l silvio scardona

el nombre "silvio" remplazara al nombre de usuario "scardona"

## -Asignar o cambiar contraseña de la cuenta de usuario

Para ingresar una contraseña o cambiarla, el comando es:

sudo passwd (+ usuario)

Ejemplo:

Como hemos creado la cuenta incialmente, el usuario no tiene contraseña, se asignamos nueva contraseña:

sudo passwd silvio
Introduzca la nueva contraseña de UNIX: 
Vuelva a escribir la nueva contraseña de UNIX:

Para realizar cambio aplica el mismo comando pero nos pedirá la anterior contraña y posteriormente la nueva contraseña.

## - Eliminar usuario:

Si deseamos eliminar un usuario el comando es:

sudo userdel (+ nombre del usuario a eliminar)

Ejemplo:

vamos a eliminar el usuario "silvio"

sudo userdel silvio

##  Nota:
Se utiliza "sudo" para ejecutar los comandos con permisos de root, si lo estuviéramos realizando estos procedimientos desde el usuario root, no habría que utilizar el comando sudo, quedando de la siguiente manera:

useradd scardona 
usermod -l silvio scardona
userdel silvio

Pero la filosofía de GNU/Linux es evitar de usar el usuario root por motivos de seguridad y mejor usar un usuario estándar con perfil administrador acompañándolo del comando "sudo"

# 2. El nuevo usuario no funciona el comando sudo

En especial ubuntu podemos apreciar que al crear un usuario por linea de comando no funciona el comando sudo para ejecutar aplicaciones o instalaciones, nos aparece el mensaje de error:

"silvio no está en el archivo sudoers. Se informará de este incidente"

en los blog nos dice que hay que ingresar el usuario al grupo "sudoers", el procedimiento es más sencillo de lo que se cree. los pasos son:

* Regresemos a un usuario que podamos utilizar sudo, en mi caso tengo creado el usuario dcardona y se encuentra bien aprovisionado:

utilizamos el comando:

su (+ el usuario)

Ejemplo:

su dcardona

Contraseña:

dcardona@PTL3000087:/home$

* Ahora vamos abrir el archivo "grupos":

sudo nano /etc/group

se nos abrira el archivo y vamos a buscar en todas las lineas (en mis caso, que esta bien; dcardona) donde aparece mi usuario "dcardona" y donde aparezca colocamos una coma y sin espacios digitamos el usuario creado.
Para finalizar presionamos las teclas "Control + o" para guardar y luego "Control + x" para salir y ya el usuario silvio podrá utilizar sudo sin problemas.

Para tener una mejor idea de que se hizo por favor de clic en: [Usuarios](https://www.youtube.com/embed/4jqHQQH1jy4) para ver el video de resumen.