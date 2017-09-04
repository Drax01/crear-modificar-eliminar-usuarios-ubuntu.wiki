Welcome to the crear-modificar-eliminar-usuarios-ubuntu wiki!

Autor: José Daniel Cardona Nogueira

## 1. Gestión de usuarios por linea de comandos

Abrimos la terminal, la manera más rápida y fácil es por medio de juego de teclas "Control + Alt + T"

# - Crear usuario:

sudo useradd (+ el nombre del usuario a crear)

Ejemplo:

Voy a crear el usuario scardona

sudo useradd scardona

El usuario se crea, podemos cerrar sesión e iniciar con la sesión de scardona

# - Modificar usuario:

Si nos equivocamos con el nombre del usuario podemos modificarlo con el comando:

sudo usermod -l (nombre de usuario que debe ser - Nombre de usuario a cambiar)

Ejemplo:

Cree la cuenta scardona pero en realidad es silvio para realizar la corrección o el cambio seria:

sudo usermod -l silvio scardona

el nombre "silvio" remplazara al nombre de usuario "scardona"

# - Eliminar usuario:

Si deseamos eliminar un usuario el comando es:

sudo userdel (+ nombre del usuario a eliminar)

Ejemplo:

vamos a eliminar el usuario "silvio"

sudo userdel silvio

# Nota:
Se utiliza "sudo" para ejecutar los comandos con permisos de root, si lo estuviéramos realizando estos procedimientos desde el usuario root, no habría que utilizar el comando sudo, quedando de la siguiente manera:

useradd scardona 
usermod -l silvio scardona
userdel silvio

Pero la filosofía de GNU/Linux es evitar de usar el usuario root por motivos de seguridad y mejor usar un usuario estándar con perfil administrador acompañándolo del comando "sudo"

## 2. El nuevo usuario no funciona el comando sudo

En especial ubuntu podemos apreciar que al crear un usuario por linea de comando no funciona el comando sudo para ejecutar aplicaciones o instalaciones, nos aparece el mensaje de error:

