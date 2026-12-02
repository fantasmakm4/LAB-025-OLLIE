# Informe técnico — LAB-025 Ollie

## Alcance y estado

Máquina: TryHackMe Ollie. IP observada en esta sesión: 10.66.155.193. Las direcciones de las salas de TryHackMe son temporales y pueden cambiar al reiniciar la máquina. La actividad se limitó a la instancia asignada para el laboratorio.

Resultado: acceso inicial como www-data, cambio a ollie, escalada efectiva a root, recuperación de las dos banderas y confirmación de una consola SSH interactiva privilegiada. Los valores de las banderas y las contraseñas se omiten de esta copia pública.

## Resumen ejecutivo

El escaneo identificó SSH en 22/tcp, HTTP en 80/tcp y un servicio de diálogo personalizado en 1337/tcp. El sitio era phpIPAM 1.4.5. robots.txt reveló /immaolllieeboyyy/, ruta que redirigía a un vídeo y no condujo al acceso.

El servicio de 1337 hizo una pregunta de opción múltiple. La respuesta Bulldog permitió obtener credenciales administrativas del panel. Con ellas, el exploit ExploitDB 50963 aprovechó una inyección SQL autenticada en la función de búsqueda de mapeos BGP. La consulta escribió evil.php mediante INTO OUTFILE y proporcionó ejecución de comandos como www-data.

La contraseña divulgada por el servicio de 1337 se reutilizaba en la cuenta local ollie. El acceso por SSH con contraseña no estaba habilitado; se cambió de usuario con su desde una pseudo-terminal. La escalada a root se basó en /usr/bin/feedme, propiedad de root y modificable por el grupo ollie. Al añadir una orden que activa el bit SUID de /bin/bash y esperar su ejecución como root, Bash permitió conservar euid 0 con -p. Se añadió una clave SSH temporal a ollie para obtener una consola interactiva y se verificaron id y whoami.

## Información del objetivo

| Elemento | Información |
|---|---|
| Plataforma | TryHackMe |
| Sala | Ollie |
| IP durante la práctica | 10.66.155.193 |
| Sistema operativo observado | Ubuntu 20.04 |
| Web | Apache 2.4.41 |
| SSH | OpenSSH 8.2p1 Ubuntu 4ubuntu0.13 |
| Aplicación web | phpIPAM 1.4.5 |
| Puertos | 22/tcp, 80/tcp, 1337/tcp |
| Resultado final | Shell interactiva como root efectivo |

## Reconocimiento y enumeración

Nmap identificó inicialmente 22/tcp y 80/tcp. Un escaneo completo encontró 1337/tcp. Nmap no reconoció el protocolo de ese puerto, pero su respuesta mostró que era un servicio interactivo de texto. El acceso al puerto con Netcat reveló las preguntas de Ollie.

La web tenía el título Ollie :: login. robots.txt listaba /immaolllieeboyyy; al visitar la ruta con barra final, la página usaba una meta redirección a YouTube. El sitio también redirigía el dominio ollieshouse.thm al login. Se usó curl con --resolve para asociar ese nombre de host a la IP temporal sin editar el DNS.

Gobuster encontró las rutas típicas de phpIPAM, entre ellas app, api, install, js y app/admin. /install/ mostraba un aviso de configuración de mod_rewrite, pero no era la ruta de acceso.

## Acceso inicial

Se respondió Bulldog a la pregunta de seguridad del servicio 1337. La respuesta divulgó el usuario administrativo del panel y una contraseña. Los valores exactos se conservan fuera de esta copia pública.

El login del panel confirmó las credenciales. SearchSploit encontró phpIPAM 1.4.5 — Remote Code Execution (RCE) (Authenticated), ExploitDB 50963. El script inicia sesión y envía la inyección SQL a app/admin/routing/edit-bgp-mapping-search.php. La consulta UNION utiliza INTO OUTFILE para escribir un archivo PHP ejecutable en /var/www/html/evil.php.

La salida de id confirmó uid=33(www-data). El archivo evil.php aceptaba comandos por el parámetro cmd. Los intentos de sqlmap contra subnetId en otra vista no detectaron inyección; ese parámetro no era el punto vulnerable del exploit.

## Cambio a ollie y bandera de usuario

La lectura de config.php mostró credenciales de base de datos. Esa contraseña no autenticó al usuario local ollie. Se utilizó la contraseña divulgada por el servicio 1337, que sí fue aceptada por su. El comando de SSH con contraseña había fallado porque el servidor aceptaba claves públicas; esa limitación no impedía el cambio local de usuario desde la ejecución web.

El archivo /home/ollie/user.txt era legible solo por ollie. Tras el cambio, se leyó y se confirmó la bandera de usuario. Su valor literal se omite de esta evidencia pública.

## Escalada y acceso root

La versión observada de policykit-1 era 0.105-26ubuntu1.3. PwnKit (CVE-2021-4034) ya estaba corregida en Ubuntu 20.04 desde 0.105-26ubuntu1.2, por lo que pkexec no era una vía válida en esta máquina. Fuente: https://ubuntu.com/security/CVE-2021-4034

La enumeración de capacidades no encontró una capacidad de escalada en feroxbuster. En cambio, /usr/bin/feedme aparecía como -rwxrw-r--, propietario root y grupo ollie. El grupo podía modificar el script. Se añadió la línea chmod +s /bin/bash. Tras ejecutar la tarea privilegiada, /bin/bash quedó SUID. Al iniciarlo como ollie con /bin/bash -p, id informó uid=1000(ollie), euid=0(root), y whoami devolvió root.

Para obtener una sesión SSH interactiva se generó una clave Ed25519 temporal en Parrot y se añadió su clave pública a /home/ollie/.ssh/authorized_keys con permisos 700 en el directorio y 600 en el archivo. Después se conectó con SSH forzando una TTY y ejecutando /bin/bash -p -i. La sesión mostró euid=0(root) y el prompt root. La clave privada se quedó en el equipo atacante; no está incluida en el repositorio.

La bandera root se leyó desde esa shell. Su valor literal se mantiene fuera de los archivos públicos.

## Prueba de impacto

- Ejecución inicial del servicio web como www-data.
- Cambio local al usuario ollie mediante reutilización de contraseña.
- Escritura de ollie en un script ejecutado por root.
- Activación de SUID sobre Bash y conservación de privilegios efectivos con -p.
- SSH interactivo con id mostrando euid=0(root) y whoami mostrando root.
- Banderas de usuario y root recuperadas; valores omitidos de la versión pública.

## Recomendaciones de seguridad

1. Actualizar phpIPAM y corregir la inyección SQL con consultas parametrizadas.
2. Ejecutar el servicio web con permisos mínimos y sin escritura en el webroot.
3. No permitir que cuentas de servicio o grupos de usuario modifiquen scripts ejecutados por root.
4. Auditar cron, propietarios, grupos y modos de todos los archivos invocados por tareas privilegiadas.
5. Evitar la reutilización de contraseñas entre servicios y cuentas del sistema.
6. Restringir SSH y revisar las claves autorizadas.
7. Monitorizar cambios en bits SUID y revisar el inventario de binarios privilegiados.

## Limpieza del laboratorio

En una práctica reutilizable, retirar la clave pública temporal de /home/ollie/.ssh/authorized_keys, devolver /usr/bin/feedme a su contenido inicial, quitar el bit SUID de /bin/bash y eliminar /var/www/html/evil.php. El restablecimiento de la sala también revierte los cambios de la instancia.

---

FANTASMA — Pentesting & Red Team  
LAB-025 | Ollie | TryHackMe
