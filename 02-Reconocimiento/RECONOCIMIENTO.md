# Reconocimiento — LAB-025 Ollie

## Identificación

- Plataforma: TryHackMe
- Sala: Ollie
- IP observada: 10.66.155.193
- Fecha de práctica: 2 de diciembre de 2026
- Sistema: Ubuntu 20.04
- Herramientas: Nmap, curl, Gobuster y Netcat
- Nota: la IP es temporal y puede cambiar al reiniciar la instancia.

## Nmap: 100 puertos principales

Comando utilizado:

~~~bash
nmap -sC -sV -Pn --top-ports 100 10.66.155.193
~~~

Hallazgos:

| Puerto | Estado | Servicio y versión |
|---|---|---|
| 22/tcp | Abierto | OpenSSH 8.2p1 Ubuntu 4ubuntu0.13 |
| 80/tcp | Abierto | Apache httpd 2.4.41 (Ubuntu) |

HTTP mostró el título Ollie :: login y la ruta index.php?page=login. Nmap también leyó robots.txt:

~~~text
User-agent: *
Disallow: /
Disallow: /immaolllieeboyyy
~~~

## Escaneo completo

El escaneo sin privilegios detectó 22, 80 y 1337/tcp:

~~~bash
nmap -Pn -p- --open -T5 10.66.155.193
~~~

Al probar SYN scan sin permisos administrativos, Nmap informó que -sS requiere privilegios de root. Se repitió con sudo:

~~~bash
sudo nmap -sS -sV -Pn -p- --open -T5 10.66.155.193
~~~

Resultado relevante:

| Puerto | Estado | Servicio |
|---|---|---|
| 22/tcp | Abierto | OpenSSH 8.2p1 Ubuntu 4ubuntu0.13 |
| 80/tcp | Abierto | Apache 2.4.41 |
| 1337/tcp | Abierto | Servicio de texto personalizado; Nmap lo etiquetó waste? |

El banner de 1337 decía que Ollie era protector de paneles y preguntaba el nombre del visitante. No era HTTP: Netcat permitió mantener el diálogo interactivo.

## Aplicación web y nombre virtual

El login identificó phpIPAM IP address management v1.4.5. El servidor redirigía el nombre de host ollieshouse.thm al login. La resolución local de curl permitió enviar el Host correcto:

~~~bash
curl -sS -i --resolve ollieshouse.thm:80:10.66.155.193 http://ollieshouse.thm/
~~~

La ruta /immaolllieeboyyy redirigía primero a una versión con barra final y esa página usaba una meta redirección a YouTube. Fue un señuelo, no un panel oculto.

## Enumeración de directorios

Comando utilizado:

~~~bash
gobuster dir -u http://10.66.155.193/ -w /usr/share/wordlists/dirb/common.txt -x php,txt,bak -t 20
~~~

Rutas significativas encontradas:

| Ruta | Estado | Observación |
|---|---:|---|
| /api/ | 301 | Directorio de la aplicación |
| /app/ | 301 | Código de la aplicación |
| /config.php | 200 | Respuesta vacía al pedir el archivo PHP directamente |
| /index.php | 302 | Redirección a index.php?page=login |
| /install/ | 301 | Muestra error de configuración mod_rewrite |
| /robots.txt | 200 | Revela la ruta señuelo |

Enumerar app/admin mostró módulos como users, settings, devices y api. La página admin/index.php devolvía un fragmento HTML, no una consola ni credenciales.

## Servicio TCP 1337

Se conectó con:

~~~bash
nc -nv 10.66.155.193 1337
~~~

El servicio preguntó el nombre y el motivo de la visita. Después ofreció las opciones Bulldog, Husky, Duck y Wolf. La respuesta Bulldog permitió obtener credenciales administrativas para phpIPAM. Los valores completos se omiten de este repositorio público.

## Decisión de siguiente fase

La combinación de phpIPAM 1.4.5, credenciales válidas del servicio 1337 y la referencia a un panel permitió buscar un exploit autenticado para esa versión. La ruta continuó con el exploit ExploitDB 50963.
