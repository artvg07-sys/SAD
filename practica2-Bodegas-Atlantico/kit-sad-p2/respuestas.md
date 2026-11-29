# Respuestas · Práctica 2 · Bodegas Atlántico

> Rellena este fichero en tu ordenador. Va en la entrega (`./lab.sh entregar`) y en la defensa te pueden preguntar por él.

## Bloque A · Piensa como un atacante (nmap)

Desde la calle: `./lab.sh cliente` y dentro `nmap -Pn -p 22,80,443,5432,8080 198.51.100.254`. Pega la salida:

```text
(pega aquí la salida de nmap)
```
arturo@arturo-BOHK-WAX9X:~/practica1-SecureCorp-Identidad-y-Cifrado/practica2-Bodegas-Atlantico/kit-sad-p2$ ./lab.sh cliente
root@cliente:/# nmap -Pn -p 22,80,443,5432,8080 198.51.100.254
Starting Nmap 7.95 ( https://nmap.org ) at 2026-11-06 15:49 UTC
Nmap scan report for sad-p2-fw.sad-p2_calle (198.51.100.254)
Host is up (0.000065s latency).

PORT     STATE    SERVICE
22/tcp   filtered ssh
80/tcp   open     http
443/tcp  open     https
5432/tcp filtered postgresql
8080/tcp filtered http-proxy
MAC Address: CE:2D:FA:37:F4:87 (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 1.31 seconds


## Bloque A · El contador

Después de `./lab.sh comprobar`, mira `./lab.sh ver`. ¿Cuántos paquetes lleva el contador de A6? ¿Quién los ha mandado?

>

## Bloque B · La prueba del cifrado

En el firewall (`./lab.sh fw`): `tcpdump -ni wan host 198.51.100.62 -c 6`. Mientras, en otra terminal, el comercial
(`./lab.sh comercial`) hace `curl http://172.16.10.20:8080`. Pega lo que sale en el firewall:

```text
(pega aquí la salida de tcpdump)
```
B8 · Comprobación del tráfico VPN con tcpdump

Captura realizada en la interfaz WAN del firewall:

19:44:17.118549 IP 198.51.100.61.47494 > 198.51.100.254.51820: UDP, length 32
19:44:17.118569 IP 198.51.100.62.53360 > 198.51.100.254.51820: UDP, length 32
19:44:17.118704 IP 198.51.100.61.47494 > 198.51.100.254.51820: UDP, length 148
19:44:17.118715 IP 198.51.100.62.53360 > 198.51.100.254.51820: UDP, length 148
19:44:17.118955 IP 198.51.100.254.51820 > 198.51.100.61.47494: UDP, length 92
19:44:17.119188 IP 198.51.100.254.51820 > 198.51.100.62.53360: UDP, length 92

16 packets captured
16 packets received by filter
0 packets dropped by kernel

Prueba de conectividad desde el comercial:

root@comercial:/# curl http://172.16.10.20:8080

ERP de la bodega (puerto 8080) · te llega una peticion desde 10.66.0.3



En dos líneas: ¿qué se ve por la calle y qué NO se ve?

>No se ve el contenido de las peticiones HTTP ni las IP privadas internas, porque la comunicación viaja cifrada dentro del túnel VPN WireGuard.

## Bloque C · Para la defensa (C4)

Del **mismo ataque** (la inyección a la web): ¿qué ve el vigilante de la red (el IDS) y qué ve el portero de la web? ¿Por
qué hacen falta los dos?

>
### C4 · ¿Qué ve Suricata y qué ve el WAF ante un mismo ataque?

En este apartado hemos comprobado que Suricata y el WAF cumplen funciones diferentes, pero se complementan para mejorar la seguridad de Bodegas Atlántico.

Por una parte, Suricata está vigilando el tráfico de la interfaz WAN del firewall. Cuando un atacante realiza una petición HTTP hacia la tienda, Suricata puede observar la dirección IP de origen, la dirección pública de destino, los puertos y el protocolo utilizado. Además, puede detectar comportamientos sospechosos según las reglas que tengamos configuradas.

Como está funcionando en modo IDS, su función en nuestra práctica es generar alertas, no bloquear las conexiones.

Por otra parte, el WAF está situado delante de la tienda online y analiza las peticiones HTTP que llegan a la aplicación. Por ejemplo, si alguien introduce un patrón de inyección SQL en un parámetro de la URL, ModSecurity puede detectarlo mediante las reglas de OWASP CRS y bloquear la petición con un error 403.

La principal diferencia es que Suricata nos permite vigilar la actividad de la red, mientras que el WAF está especializado en proteger la aplicación web.

Por eso necesitamos los dos: Suricata nos ayuda a detectar comportamientos sospechosos en las conexiones y el WAF añade una protección más específica frente a ataques web. Utilizando ambas herramientas conseguimos una seguridad más completa, ya que no dependemos de una única medida de protección.

## Bloque D · La nota del servidor (D0 y D4)

Nota del análisis **antes** de bastionar (D0):

>
Antes de realizar las modificaciones de seguridad, he ejecutado Lynis en una copia limpia del laboratorio y he obtenido una puntuación de 57/100, con un total de 51 sugerencias pendientes.

Entre las recomendaciones aparecían impedir el acceso SSH como root, reducir los intentos de autenticación y desactivar X11 Forwarding.

Nota **después** (D4). ¿Por qué no llega a 100? ¿Significa que el servidor sigue inseguro? Comenta un aviso que siga saliendo.

>
Después de aplicar las configuraciones de SSH, Fail2ban y Nginx, he vuelto a ejecutar Lynis en el laboratorio bastionado y he conseguido una puntuación de 62/100, con 48 sugerencias pendientes.

Esto supone una mejora de 5 puntos respecto a la copia inicial. Aunque no es una diferencia muy grande, hemos conseguido corregir varias configuraciones inseguras del servidor.

La puntuación no llega a 100 porque Lynis analiza muchos aspectos del sistema y todavía existen recomendaciones pendientes. Esto no significa necesariamente que el servidor sea inseguro, ya que debemos valorar cada recomendación según el uso y las necesidades del servidor.

Por ejemplo, sigue apareciendo la recomendación HTTP-6710, que aconseja configurar HTTPS en Nginx. Esta medida permitiría cifrar las comunicaciones entre el navegador y el servidor, evitando que los datos viajen en texto claro.

En conclusión, hemos mejorado la seguridad del servidor y reducido algunas de sus vulnerabilidades de configuración. Aunque todavía quedan medidas que podríamos aplicar, hemos cumplido los objetivos de bastionado planteados en los ejercicios D1, D2 y D3
