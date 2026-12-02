# TryHackMe Ollie | LAB-025 | FANTASMA eJPT

![Portada FANTASMA — TryHackMe Ollie, LAB-025](04-Imagenes/LAB-025-OLLIE.png)

Recorrido técnico de la sala Ollie: reconocimiento, credenciales obtenidas en el servicio TCP 1337, ejecución remota autenticada en phpIPAM 1.4.5, cambio a ollie y escalada a una shell interactiva con privilegios root.

| Dato | Resultado |
|---|---|
| Plataforma | TryHackMe |
| Máquina | Ollie |
| LAB | 025 |
| Dificultad | Fácil |
| IP observada | 10.66.155.193 — IP temporal de la sesión del 02-12-2026 |
| Sistema | Ubuntu 20.04 |
| Servicios | 22/SSH, 80/HTTP, 1337/TCP personalizado |
| Aplicación | phpIPAM 1.4.5 |
| Estado | Completada: banderas recuperadas y shell root interactiva confirmada |
| Alcance | Máquina asignada en el laboratorio autorizado de TryHackMe |

## Resumen de la cadena

El puerto 1337 presenta una conversación interactiva. Al responder Bulldog a la pregunta de seguridad, el servicio entrega credenciales administrativas del panel. phpIPAM permite RCE autenticada mediante una inyección SQL en la búsqueda de mapeos BGP que escribe un archivo PHP con INTO OUTFILE. La ejecución inicial corre como www-data.

La contraseña entregada por el servicio también funciona para el usuario local ollie mediante su. /usr/bin/feedme pertenece a root y es modificable por el grupo ollie. La tarea root ejecuta el script; al añadir chmod +s /bin/bash y esperar su ejecución, Bash queda SUID. Bash con -p conserva euid 0. Se instaló una clave SSH temporal para conseguir una terminal interactiva y se verificó whoami como root.

## Hallazgos principales

| Fase | Hallazgo |
|---|---|
| Reconocimiento | Puertos 22, 80 y 1337 abiertos. |
| Web | robots.txt revela /immaolllieeboyyy/, que redirige a un vídeo y actúa como señuelo. |
| Credenciales | El protocolo del puerto 1337 divulga acceso administrativo al panel al responder Bulldog. |
| Acceso inicial | phpIPAM 1.4.5 permite RCE autenticada; el proceso web queda como www-data. |
| Usuario | Reutilización de la contraseña del servicio para la cuenta local ollie. |
| Root | Script root /usr/bin/feedme modificable por ollie; tarea periódica activa SUID en /bin/bash. |
| Validación | id mostró euid=0(root) y whoami devolvió root en una sesión SSH interactiva. |

## Herramientas

Nmap, curl, Gobuster, Netcat, SearchSploit, Python 3, phpIPAM ExploitDB 50963, SSH, Bash.

## Archivos

- [Informe técnico](01-Informes/INFORME-TECNICO.md)
- [Reconocimiento](02-Reconocimiento/RECONOCIMIENTO.md)
- [Cadena de acceso](03-Explotacion/CADENA-DE-ACCESO.md)
- [Escalada a root](03-Explotacion/ESCALADA-A-ROOT.md)
- [Evidencia pública sanitizada](05-Evidencias/publico/HALLAZGOS.md)
- [Comandos explicados](06-Comandos/COMANDOS.md)

Las contraseñas y los valores literales de las banderas no se publican en este repositorio. La carpeta 05-Evidencias/privado está preparada y excluida por .gitignore para conservar evidencia local.

## Recomendaciones

Actualizar phpIPAM; parametrizar las consultas SQL; impedir que www-data escriba en el webroot; retirar la escritura del grupo ollie sobre scripts ejecutados por root; reducir privilegios de cron; evitar reutilizar contraseñas; restringir SSH a claves autorizadas; auditar cambios SUID y claves autorizadas.

---

FANTASMA — Pentesting & Red Team  
LAB-025 | Ollie | TryHackMe
