# Evidencia pública sanitizada — LAB-025 Ollie

Se omiten contraseñas, cookies, claves, banderas literales y transcripciones completas del servicio. Se conservan las comprobaciones necesarias para explicar la cadena.

## Servicios

~~~text
22/tcp open  ssh   OpenSSH 8.2p1 Ubuntu 4ubuntu0.13
80/tcp open  http  Apache httpd 2.4.41 (Ubuntu)
1337/tcp open  protocolo interactivo personalizado
~~~

El sitio mostraba el título Ollie :: login y phpIPAM v1.4.5. robots.txt revelaba /immaolllieeboyyy; esa ruta conducía a un vídeo y era un señuelo.

## Credencial obtenida

El servicio 1337 entregó credenciales administrativas después de aceptar Bulldog como respuesta a su pregunta. La contraseña se omite. La autenticación en phpIPAM devolvió:

~~~text
<div class='alert alert-success'>Login successful</div>
~~~

## Ejecución inicial

El exploit autenticado 50963 escribió evil.php en /var/www/html. El comando de verificación devolvió:

~~~text
uid=33(www-data) gid=33(www-data) groups=33(www-data)
~~~

La cuenta web podía listar /home/ollie, pero el permiso de user.txt impedía leer la bandera directamente.

## Escalada

La contraseña del servicio 1337 permitió cambiar localmente a ollie con su. La contraseña de base de datos de config.php no servía para ese usuario.

Permisos observados en el script:

~~~text
-rwxrw-r-- 1 root ollie 30 Feb 12 2022 /usr/bin/feedme
~~~

Después de añadir una orden para activar SUID en Bash y de que feedme se ejecutara como root, se comprobó:

~~~text
uid=1000(ollie) gid=1000(ollie) euid=0(root) egid=0(root)
whoami
root
~~~

La shell SSH interactiva se abrió con una clave pública temporal añadida a la cuenta ollie. Las dos banderas se recuperaron; sus valores literales no se incluyen en esta evidencia pública.
