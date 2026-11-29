# 🛡️ Práctica 2 — Bodegas Atlántico
### Seguridad y Alta Disponibilidad | 2.º ASIR

![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen)
![Linux](https://img.shields.io/badge/Sistema-Linux-orange)
![Docker](https://img.shields.io/badge/Docker-Laboratorio-blue)
![Seguridad](https://img.shields.io/badge/Seguridad-Redes%20y%20Servidores-red)

---

## 📑 Índice

1. [Introducción](#1-introducción)
2. [Objetivos](#2-objetivos)
3. [Tecnologías utilizadas](#3-tecnologías-utilizadas)
4. [Arquitectura del laboratorio](#4-arquitectura-del-laboratorio)
5. [Bloque A — Firewall con nftables](#5-bloque-a--firewall-con-nftables)
6. [Bloque B — VPN con WireGuard](#6-bloque-b--vpn-con-wireguard)
7. [Bloque C — IDS y WAF](#7-bloque-c--ids-y-waf)
8. [Bloque D — Bastionado del servidor](#8-bloque-d--bastionado-del-servidor)
9. [Comprobaciones de funcionamiento](#9-comprobaciones-de-funcionamiento)
10. [Problemas encontrados y soluciones](#10-problemas-encontrados-y-soluciones)
11. [Comandos importantes](#11-comandos-importantes)
12. [Preparación de la defensa](#12-preparación-de-la-defensa)
13. [Conclusión](#13-conclusión)

---

# 1. Introducción

En esta segunda práctica de Seguridad y Alta Disponibilidad hemos trabajado sobre una infraestructura empresarial simulada perteneciente a **Bodegas Atlántico**, una empresa dedicada a la venta de vinos.

La empresa dispone de una tienda online, una red de oficinas y un servidor ERP que gestiona información importante, como el stock y los pedidos.

Además, cuenta con dos trabajadores que necesitan acceder de forma remota a determinados servicios: una enóloga y un comercial.

El objetivo principal de la práctica ha sido diseñar y configurar diferentes medidas de seguridad para proteger las comunicaciones, controlar el acceso a los servicios y reforzar la protección de los servidores.

Para ello, hemos trabajado con varias herramientas:

- **nftables:** configuración del firewall.
- **WireGuard:** conexiones VPN cifradas.
- **Suricata:** detección de actividades sospechosas.
- **ModSecurity y OWASP CRS:** protección de aplicaciones web.
- **OpenSSH:** acceso remoto seguro.
- **Fail2ban:** bloqueo de intentos repetidos de autenticación.
- **Nginx:** servidor web y cabeceras de seguridad.
- **Lynis:** auditoría de seguridad.

La práctica se ha desarrollado mediante un laboratorio de contenedores Docker, utilizando el script `lab.sh` para aplicar configuraciones y comprobar los resultados.

---

# 2. Objetivos

Los objetivos que hemos trabajado son los siguientes:

1. Configurar un firewall que controle las comunicaciones entre distintas redes.
2. Aplicar políticas restrictivas, permitiendo únicamente el tráfico necesario.
3. Utilizar NAT para publicar servicios y permitir conexiones de salida.
4. Configurar una VPN segura mediante WireGuard.
5. Establecer permisos diferentes para los usuarios de la VPN.
6. Detectar actividades sospechosas utilizando Suricata.
7. Proteger una aplicación web mediante un WAF.
8. Corregir falsos positivos sin desactivar la protección general.
9. Bastionar el servicio SSH del servidor de reservas.
10. Configurar Fail2ban para bloquear intentos repetidos de acceso.
11. Mejorar la seguridad de Nginx mediante cabeceras HTTP.
12. Evaluar las mejoras realizadas utilizando Lynis.

---

# 3. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| Linux | Sistema operativo utilizado en el laboratorio |
| Docker | Ejecución de los diferentes servicios y máquinas |
| nftables | Filtrado de paquetes y configuración de NAT |
| WireGuard | Creación de túneles VPN cifrados |
| Suricata | Sistema de detección de intrusiones |
| ModSecurity | Firewall de aplicaciones web |
| OWASP CRS | Reglas de detección de ataques web |
| OpenSSH | Administración remota segura |
| Fail2ban | Bloqueo temporal de direcciones IP |
| Nginx | Servidor web |
| Lynis | Auditoría y recomendaciones de seguridad |
| Git y GitHub | Control de versiones y documentación |

---

# 4. Arquitectura del laboratorio

La infraestructura está dividida en tres zonas principales.

## 4.1. WAN — Red exterior

Representa Internet y contiene los equipos que acceden desde fuera de la empresa.

| Equipo | Dirección IP |
|---|---|
| Cliente externo | 198.51.100.50 |
| Enóloga | 198.51.100.61 |
| Comercial | 198.51.100.62 |
| Firewall | 198.51.100.254 |

## 4.2. DMZ — Zona desmilitarizada

Aquí encontramos los servicios que necesitan estar más expuestos.

| Servicio | Dirección IP |
|---|---|
| Tienda online | 172.16.20.10 |
| WAF | 172.16.20.30 |
| Servidor de reservas | 172.16.20.40 |
| Firewall | 172.16.20.254 |

## 4.3. LAN — Red interna

Contiene los equipos y servicios de las oficinas.

| Equipo | Dirección IP |
|---|---|
| PC de oficina | 172.16.10.5 |
| ERP | 172.16.10.20 |
| Firewall | 172.16.10.254 |

## 4.4. Red VPN

Para los trabajadores remotos se utiliza la red:

`10.66.0.0/24`

| Equipo | IP VPN |
|---|---|
| Firewall | 10.66.0.1 |
| Enóloga | 10.66.0.2 |
| Comercial | 10.66.0.3 |

### Esquema general

```text
                     INTERNET / WAN
                     198.51.100.0/24
                            |
              ┌─────────────┴──────────────┐
              |                            |
         CLIENTE WEB                 TRABAJADORES
        198.51.100.50                 REMOTOS
              |                       WireGuard
              |                            |
              └─────────────┬──────────────┘
                            |
                            v
                    ┌───────────────┐
                    │   FIREWALL    │
                    │   nftables    │
                    │   Suricata    │
                    │ 198.51.100.254│
                    └───────┬───────┘
                            |
                 ┌──────────┴──────────┐
                 |                     |
                 v                     v
               DMZ                    LAN
         172.16.20.0/24         172.16.10.0/24
                 |                     |
        ┌────────┼────────┐       ┌────┴─────┐
        |        |        |       |          |
        v        v        v       v          v
      TIENDA    WAF    RESERVAS  OFICINA     ERP
      .20.10   .20.30   .20.40    .10.5     .10.20
```

Todas las comunicaciones entre las zonas deben pasar por el firewall, que decide cuáles están permitidas y cuáles deben bloquearse.

---

# 5. Bloque A — Firewall con nftables

## 5.1. Objetivo

El primer bloque consiste en configurar un firewall para controlar el tráfico entre Internet, la DMZ y la LAN.

El archivo principal utilizado ha sido:

```bash
fw/nftables.conf
```

La idea fundamental es aplicar una política restrictiva:

**Todo el tráfico que no esté expresamente permitido debe bloquearse.**

Para ello, utilizamos una política `drop` en las cadenas correspondientes.

---

## 5.2. A0 — Políticas por defecto

El laboratorio proporciona una configuración inicial que utiliza:

```nft
policy drop;
```

Esta política indica que, si un paquete no coincide con ninguna regla que lo permita, será descartado.

Es una medida de seguridad importante porque evita permitir comunicaciones innecesarias.

---

## 5.3. A1 — Conexiones establecidas

Añadimos una regla para permitir las respuestas de conexiones que ya se han establecido:

```nft
ct state established,related accept
```

Esta regla utiliza el seguimiento de conexiones de nftables.

Permite que las respuestas regresen sin tener que crear una regla específica para cada paquete de vuelta.

Por ejemplo, si un equipo de la LAN accede a una página web, la respuesta del servidor podrá regresar.

---

## 5.4. A2 — Acceso de la LAN a Internet

Permitimos que los equipos de las oficinas puedan acceder a la WAN.

```nft
iifname $LAN oifname $WAN accept
```

La regla identifica:

- `iifname`: interfaz por la que entra el paquete.
- `oifname`: interfaz por la que debe salir.
- `accept`: permite el tráfico.

De esta manera, los equipos internos pueden navegar por Internet.

---

## 5.5. A3 — Acceso de las oficinas a la tienda

Permitimos que la LAN pueda acceder a la tienda por tres puertos:

```nft
tcp dport { 22, 80, 443 }
```

Estos puertos corresponden a:

| Puerto | Servicio |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |

Con esta configuración, las oficinas pueden consultar la web y administrar la tienda mediante SSH.

---

## 5.6. A4 — Acceso público a la tienda

Permitimos que los clientes externos accedan a los servicios web publicados.

En el bloque A, esto se configuró inicialmente para los puertos HTTP y HTTPS.

Posteriormente, en el bloque C, modificamos la publicación HTTP para que pasara por el WAF.

La configuración final mantiene:

- **Puerto 80:** redirigido al WAF.
- **Puerto 443:** redirigido directamente a la tienda, según el enunciado.

El acceso SSH desde Internet permanece bloqueado.

---

## 5.7. A5 — Acceso de la tienda al ERP

La tienda necesita consultar información del ERP, concretamente la base de datos que utiliza el puerto 5432.

Permitimos únicamente esa comunicación:

```nft
iifname $DMZ oifname $LAN ip saddr $TIENDA ip daddr $ERP tcp dport 5432 accept
```

Esto limita el acceso a un servicio concreto.

No queremos que la tienda tenga acceso completo a la red interna.

---

## 5.8. A6 — Bloqueo del resto de comunicaciones

Después de permitir el acceso necesario al ERP, bloqueamos las demás conexiones desde la DMZ hacia la LAN.

```nft
iifname $DMZ oifname $LAN counter drop
```

Utilizamos:

- `counter`: cuenta los paquetes que coinciden con la regla.
- `drop`: descarta esos paquetes.

El orden de las reglas es fundamental.

**Primero debemos permitir la excepción A5 y después aplicar el bloqueo A6.**

Si colocáramos A6 antes, bloquearíamos también el acceso legítimo al ERP.

---

## 5.9. A7 — Configuración de NAT

En este apartado hemos utilizado dos técnicas.

### DNAT

Permite cambiar la dirección de destino de una conexión.

Lo utilizamos para publicar los servicios web a través de la dirección pública de la bodega.

### MASQUERADE

Permite cambiar la dirección de origen cuando el tráfico sale hacia Internet.

```nft
oifname $WAN masquerade
```

De esta manera, los equipos de la red interna pueden utilizar la dirección pública del firewall para comunicarse con el exterior.

---

## 5.10. A9 — Escaneo de puertos con Nmap

Para comprobar la exposición de servicios, realizamos un escaneo desde el cliente externo.

Entramos en el contenedor:

```bash
./lab.sh cliente
```

Y ejecutamos:

```bash
nmap -Pn -p 22,80,443,5432,8080 198.51.100.254
```

En la comprobación realizada obtuvimos:

```text
PORT     STATE       SERVICE
22/tcp   filtered    ssh
80/tcp   open        http
443/tcp  open        https
5432/tcp filtered    postgresql
8080/tcp filtered    http-proxy
```

Esto nos permitió comprobar que los servicios web estaban accesibles y que los demás puertos analizados no eran accesibles desde el exterior.

---

# 6. Bloque B — VPN con WireGuard

## 6.1. Objetivo

El segundo bloque consiste en permitir que dos empleados trabajen desde casa utilizando una VPN.

Los trabajadores son:

- Una enóloga.
- Un comercial.

No queremos que ambos tengan acceso completo a la red empresarial.

Cada uno debe poder acceder únicamente a los servicios necesarios para realizar su trabajo.

---

## 6.2. B0 — VPN de la enóloga

Primero trabajamos con el ejemplo de la enóloga.

Su dirección dentro del túnel VPN es:

```text
10.66.0.2
```

El firewall utiliza:

```text
10.66.0.1
```

WireGuard utiliza criptografía de clave pública.

Cada participante dispone de:

- Una **clave privada**, que debe mantener protegida.
- Una **clave pública**, que comparte con el otro extremo del túnel.

La configuración se realiza mediante archivos `wg0.conf`.

Para comprobar la conexión utilizamos:

```bash
./lab.sh vpn
```

Una vez establecido el túnel, verificamos el intercambio de paquetes y el `latest handshake`.

---

## 6.3. B1 — VPN del comercial

Después configuramos el acceso del comercial.

Su dirección VPN es:

```text
10.66.0.3
```

Creamos sus claves y configuramos su archivo:

```bash
comercial/wireguard/wg0.conf
```

También añadimos un nuevo participante al archivo WireGuard del firewall.

Cada usuario tiene una clave privada diferente.

En el firewall, las direcciones permitidas de cada participante se limitan a:

```text
Enóloga:   10.66.0.2/32
Comercial: 10.66.0.3/32
```

Esto permite identificar a cada usuario mediante su dirección del túnel.

---

## 6.4. B2 — Acceso del comercial al ERP

El comercial necesita acceder a la intranet del ERP.

El servicio utiliza:

```text
172.16.10.20:8080
```

Añadimos una regla de firewall para permitir únicamente este acceso desde la IP VPN del comercial.

```nft
iifname $VPN oifname $LAN ip saddr $COMERCIAL ip daddr $ERP tcp dport 8080 accept
```

Así permitimos el acceso al servicio necesario sin abrir toda la red interna.

---

## 6.5. B3 — Acceso SSH del comercial a la tienda

El comercial también necesita administrar la tienda mediante SSH.

Permitimos el acceso al puerto 22 desde su dirección VPN:

```nft
iifname $VPN oifname $DMZ ip saddr $COMERCIAL ip daddr $TIENDA tcp dport 22 accept
```

Sin embargo, la enóloga no tiene este permiso.

Esto permite aplicar el **principio de mínimo privilegio**:

Cada usuario dispone únicamente de los accesos necesarios para su trabajo.

---

## 6.6. B4–B7 — Restricciones de seguridad

Comprobamos que las conexiones VPN respetaran las restricciones de acceso.

Entre ellas:

- La enóloga no puede administrar la tienda mediante SSH.
- Ninguno de los usuarios VPN debe acceder libremente al PC de oficina.
- Los usuarios VPN no deben acceder directamente a la base de datos del ERP.
- El comercial utiliza un túnel dividido o *split tunneling*.

### ¿Qué es split tunneling?

Consiste en enviar por la VPN únicamente el tráfico destinado a determinadas redes.

Por ejemplo:

```ini
AllowedIPs = 172.16.10.0/24, 172.16.20.0/24, 10.66.0.0/24
```

Así, el tráfico dirigido a la empresa utiliza el túnel, mientras que las demás conexiones no tienen que pasar obligatoriamente por la VPN.

---

## 6.7. B8 — Comprobar el cifrado con tcpdump

Para comprobar qué información circula por Internet, utilizamos `tcpdump`.

Desde el firewall:

```bash
./lab.sh fw
```

Y dentro del contenedor:

```bash
tcpdump -ni wan host 198.51.100.62 -c 6
```

Mientras tanto, desde el comercial realizamos una petición al ERP:

```bash
curl http://172.16.10.20:8080
```

En la captura observamos tráfico UDP hacia el puerto 51820 de WireGuard.

### ¿Qué información podemos observar?

Se puede identificar:

- Las direcciones IP públicas.
- El protocolo UDP.
- Los puertos de origen y destino.
- El tamaño de los paquetes.

### ¿Qué información no podemos observar directamente?

No podemos ver el contenido HTTP transportado dentro del túnel ni las direcciones IP privadas de la comunicación interior.

Esto se debe a que WireGuard cifra los paquetes encapsulados.

**Conclusión del bloque B:** hemos conseguido un acceso remoto cifrado y con permisos diferentes para cada trabajador.

---

# 7. Bloque C — IDS y WAF

## 7.1. Objetivo

En el bloque C añadimos dos herramientas para mejorar la protección:

- **Suricata:** supervisa la actividad de red.
- **ModSecurity:** analiza las peticiones HTTP que llegan a la aplicación web.

Ambas se complementan, pero no realizan exactamente la misma función.

---

## 7.2. C0 — Primeras alertas de Suricata

Comenzamos comprobando la regla de ejemplo que detecta peticiones ICMP.

Desde el cliente externo:

```bash
./lab.sh cliente
```

Realizamos un ping:

```bash
ping 198.51.100.254
```

Después consultamos las alertas:

```bash
./lab.sh alertas
```

La regla correspondiente utiliza el identificador:

```text
sid:1000001
```

Suricata funciona como IDS, es decir, detecta y genera alertas, pero no bloquea directamente el tráfico en este laboratorio.

---

## 7.3. C1 — Detección de intentos repetidos de SSH

Creamos una regla en:

```bash
fw/suricata/local.rules
```

El objetivo es detectar intentos repetidos de conexión al puerto SSH de la bodega.

La regla utiliza:

```text
flags:S
```

Para identificar paquetes TCP SYN.

También utiliza:

```text
threshold: type threshold, track by_src, count 10, seconds 60
```

Esto permite controlar los intentos procedentes de una misma dirección IP durante un intervalo de 60 segundos.

La regla utiliza:

```text
sid:1000002
```

Aplicamos la configuración mediante:

```bash
./lab.sh reglas
```

---

## 7.4. C2 — Colocar el WAF delante de la tienda

En este apartado hemos configurado ModSecurity para proteger las peticiones HTTP.

El WAF utiliza la dirección:

```text
172.16.20.30:8080
```

Para colocarlo delante de la tienda modificamos tres reglas de nftables.

### DNAT

Redirige las conexiones HTTP del puerto 80 al WAF.

```nft
iifname $WAN tcp dport 80 dnat to 172.16.20.30:8080
```

### FORWARD

Permite que el tráfico atraviese el firewall y llegue al WAF.

```nft
iifname $WAN oifname $DMZ ip daddr 172.16.20.30 tcp dport 8080 accept
```

### MASQUERADE

Permite asegurar el recorrido de vuelta de las respuestas.

```nft
oifname $DMZ ip daddr 172.16.20.30 masquerade
```

**Resumen:**

- DNAT cambia el destino.
- FORWARD permite el paso.
- MASQUERADE cambia el origen para asegurar el retorno.

También modificamos:

```bash
waf/waf.env
```

Cambiando:

```bash
MODSEC_RULE_ENGINE=DetectionOnly
```

Por:

```bash
MODSEC_RULE_ENGINE=On
```

De esta manera, ModSecurity deja de limitarse a registrar ataques y puede bloquear peticiones peligrosas.

Una petición legítima debe recibir un código `200`, mientras que la inyección SQL de prueba debe recibir un `403`.

---

## 7.5. C3 — Corregir un falso positivo

En el formulario `/catas`, una nota legítima podía activar las reglas de detección de inyección SQL.

Esto se conoce como **falso positivo**.

En lugar de desactivar el WAF, creamos una excepción específica en:

```bash
waf/plugins/excepciones-before.conf
```

La regla utilizada fue:

```apache
SecRule REQUEST_FILENAME "@streq /catas" "id:1000003,phase:1,pass,nolog,ctl:ruleRemoveTargetByTag=attack-sqli;ARGS:notas"
```

Esta excepción tiene tres condiciones importantes:

1. Solo se aplica a la página `/catas`.
2. Solo afecta al campo `notas`.
3. Solo retira ese campo de las comprobaciones etiquetadas como `attack-sqli`.

Con esto conseguimos que la nota legítima pueda enviarse sin desactivar las comprobaciones SQLi del resto de la aplicación.

Es importante recordar que esta excepción reduce la inspección de un campo concreto, por lo que la aplicación debe seguir utilizando medidas como las consultas SQL parametrizadas.

---

## 7.6. C4 — Diferencias entre Suricata y el WAF

En este apartado explicamos por qué necesitamos ambas herramientas.

| Suricata | WAF |
|---|---|
| Supervisa el tráfico de red | Inspecciona peticiones web |
| Puede detectar escaneos y conexiones sospechosas | Detecta patrones de ataques HTTP |
| En nuestro laboratorio genera alertas | Puede bloquear peticiones |
| Observa el tráfico en la WAN | Está delante de la tienda |

Suricata proporciona visibilidad sobre lo que sucede en la red.

El WAF añade protección específica para las aplicaciones web.

**Conclusión:** utilizar ambas herramientas permite establecer distintas capas de seguridad.

---

# 8. Bloque D — Bastionado del servidor

## 8.1. Objetivo

El último bloque consiste en mejorar la seguridad del servidor de reservas.

Su dirección es:

```text
172.16.20.40
```

El servidor partía de una configuración con diferentes aspectos mejorables.

Hemos trabajado principalmente sobre SSH, Fail2ban y Nginx.

---

## 8.2. D0 — Análisis inicial

Antes de realizar el bastionado, el servidor permitía iniciar sesión mediante SSH como root utilizando una contraseña.

Además, el ejercicio inicial nos permite estudiar otros riesgos, como:

- Cuentas adicionales con UID 0.
- Archivos con permisos SUID innecesarios.
- Configuraciones SSH poco restrictivas.

Para analizar el estado de seguridad utilizamos Lynis.

En una copia limpia del laboratorio obtuvimos:

```text
Hardening Index: 57/100
Sugerencias: 51
```

Esta puntuación sirve como referencia inicial para la comparación del D4.

---

## 8.3. D1 — Bastionado de SSH

Creamos el archivo:

```bash
reservas/ssh/bastionado.conf
```

Con estas directivas:

```text
PermitRootLogin no
PasswordAuthentication no
MaxAuthTries 3
X11Forwarding no
```

### ¿Qué conseguimos?

**PermitRootLogin no**

Impide iniciar sesión directamente como root.

**PasswordAuthentication no**

Desactiva la autenticación SSH mediante contraseña.

**MaxAuthTries 3**

Limita a tres los intentos de autenticación por conexión.

**X11Forwarding no**

Desactiva el reenvío de aplicaciones gráficas.

La administración del servidor sigue siendo posible mediante una clave SSH autorizada.

Aplicamos la configuración:

```bash
./lab.sh ssh
```

---

## 8.4. D2 — Protección mediante Fail2ban

Configuramos Fail2ban para proteger el servicio SSH frente a intentos repetidos de autenticación.

El archivo utilizado fue:

```bash
reservas/fail2ban/jail.local
```

Los parámetros principales son:

```ini
[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
backend = polling
maxretry = 3
findtime = 600
bantime = 3600
banaction = nftables-multiport
```

Esto significa:

| Parámetro | Función |
|---|---|
| maxretry = 3 | Tres fallos de autenticación |
| findtime = 600 | Ventana de diez minutos |
| bantime = 3600 | Bloqueo durante una hora |
| logpath | Archivo que contiene los registros SSH |
| banaction | Utilizar nftables para bloquear |

Fail2ban analiza los registros y, cuando detecta suficientes intentos fallidos, aplica un bloqueo temporal a la dirección IP correspondiente.

Aplicamos la configuración:

```bash
./lab.sh fail2ban
```

---

## 8.5. D3 — Cabeceras de seguridad de Nginx

En este apartado hemos mejorado la configuración del servidor web.

Creamos:

```bash
reservas/nginx/seguridad.conf
```

Con estas directivas:

```nginx
server_tokens off;

add_header X-Frame-Options "SAMEORIGIN" always;

add_header X-Content-Type-Options "nosniff" always;

add_header Content-Security-Policy "default-src 'self';" always;
```

### ¿Para qué sirven?

**server_tokens off**

Oculta la versión de Nginx.

**X-Frame-Options**

Ayuda a evitar ataques de clickjacking.

**X-Content-Type-Options**

Impide que el navegador intente interpretar ciertos recursos como tipos de contenido diferentes.

**Content-Security-Policy**

Restringe los recursos que puede cargar la página.

**always**

Hace que las cabeceras configuradas también se envíen en las respuestas de error.

Aplicamos la configuración mediante:

```bash
./lab.sh nginx
```

---

## 8.6. D4 — Auditoría de seguridad con Lynis

Después de aplicar las medidas de seguridad, ejecutamos:

```bash
./lab.sh lynis
```

Obtuvimos:

```text
Hardening Index: 62/100
Sugerencias: 48
```

### Comparación

| Apartado | Antes | Después |
|---|---:|---:|
| Hardening Index | 57 | 62 |
| Sugerencias pendientes | 51 | 48 |

La comparación utiliza una copia limpia del laboratorio para obtener el estado inicial y la práctica configurada para el estado final.

### ¿Por qué no llega a 100?

Porque Lynis revisa muchas configuraciones y todavía existen recomendaciones que podrían aplicarse.

Por ejemplo:

```text
HTTP-6710 · Add HTTPS to nginx virtual hosts
```

Este aviso recomienda configurar HTTPS para proteger las comunicaciones web mediante cifrado.

Una puntuación inferior a 100 no significa automáticamente que un servidor sea inseguro.

Es necesario analizar los riesgos y valorar qué recomendaciones son apropiadas para cada sistema.

**Conclusión:** el bastionado ha permitido mejorar la configuración del servidor y reducir algunas de las recomendaciones pendientes.

---

# 9. Comprobaciones de funcionamiento

Durante la práctica hemos utilizado el comprobador incluido en el laboratorio.

## Comprobaciones por bloque

```bash
./lab.sh comprobar a
```

```bash
./lab.sh comprobar b
```

```bash
./lab.sh comprobar c
```

```bash
./lab.sh comprobar d
```

## Comprobación completa

```bash
./lab.sh comprobar
```

Este comando permite verificar las distintas medidas configuradas.

También hemos utilizado comprobaciones manuales con herramientas como:

- `curl`, para comprobar conexiones HTTP.
- `nmap`, para revisar puertos accesibles.
- `tcpdump`, para observar el tráfico VPN.
- `wg show`, para verificar WireGuard.
- `./lab.sh alertas`, para consultar las alertas de Suricata.
- `./lab.sh bloqueos`, para consultar las detecciones del WAF.
- `./lab.sh lynis`, para analizar el bastionado.

---

# 10. Problemas encontrados y soluciones

A lo largo de la práctica también hemos tenido que resolver diferentes problemas.

## 10.1. Errores en nftables

Durante la configuración del firewall fue necesario revisar el orden de algunas reglas y comprobar que los paquetes tenían permitido el recorrido completo.

Aprendimos que:

- DNAT no sustituye a las reglas FORWARD.
- Las reglas se evalúan siguiendo su orden.
- Las excepciones deben situarse antes que los bloqueos generales.
- Las reglas de retorno y NAT son necesarias para que funcionen determinadas conexiones.

## 10.2. Problemas con las claves de WireGuard

Durante la configuración de la VPN tuvimos que revisar la utilización correcta de las claves públicas y privadas.

También comprobamos la importancia de configurar correctamente las direcciones y las redes permitidas.

## 10.3. Falsos positivos de ModSecurity

Al activar el WAF, algunas peticiones legítimas podían ser bloqueadas.

Lo solucionamos mediante una excepción limitada a la página `/catas` y al campo `notas`.

## 10.4. Conflicto entre dos copias del laboratorio Docker

Uno de los problemas más interesantes apareció al trabajar con dos copias de la práctica.

Teníamos:

```text
SAD/practica2-Bodegas-Atlantico/kit-sad-p2
```

Y otra copia:

```text
PRUEBA-LIVIS/kit-sad-p2
```

Ambas utilizaban el mismo nombre de proyecto de Docker Compose.

Al iniciar la copia de pruebas, los contenedores pasaron a estar asociados a esa carpeta.

Por tanto, cuando ejecutábamos las comprobaciones desde SAD, muchas configuraciones aparecían como incorrectas.

Para identificarlo utilizamos:

```bash
docker inspect sad-p2-fw --format '{{index .Config.Labels "com.docker.compose.project.working_dir"}}'
```

Así pudimos comprobar desde qué carpeta se habían creado los contenedores.

La solución fue detener el laboratorio de pruebas, iniciar el original y volver a aplicar las configuraciones.

Este problema nos ayudó a entender que tener los archivos correctamente guardados no garantiza que los servicios en ejecución estén utilizando esa configuración.

---

# 11. Comandos importantes

## Iniciar el laboratorio

Desde `kit-sad-p2`:

```bash
./lab.sh arrancar
```

## Aplicar el firewall

```bash
./lab.sh aplicar
```

## Activar WireGuard

```bash
./lab.sh vpn
```

## Cargar reglas de Suricata

```bash
./lab.sh reglas
```

## Activar ModSecurity

```bash
./lab.sh waf
```

## Aplicar SSH

```bash
./lab.sh ssh
```

## Aplicar Fail2ban

```bash
./lab.sh fail2ban
```

## Aplicar Nginx

```bash
./lab.sh nginx
```

## Consultar las alertas

```bash
./lab.sh alertas
```

## Comprobar la práctica

```bash
./lab.sh comprobar
```

## Realizar la auditoría

```bash
./lab.sh lynis
```

## Generar el informe de entrega

```bash
./lab.sh entregar
```

El informe generado queda en:

```text
entrega/informe.txt
```

---

# 12. Preparación de la defensa

Durante la defensa es importante saber explicar no solo los comandos utilizados, sino también las decisiones que hemos tomado.

### ¿Por qué utilizamos una política drop?

Porque queremos que todo el tráfico que no hayamos autorizado explícitamente quede bloqueado.

### ¿Qué diferencia existe entre DNAT y MASQUERADE?

DNAT modifica la dirección de destino de una conexión.

MASQUERADE modifica la dirección de origen, normalmente para permitir que los equipos internos salgan utilizando la IP del firewall.

### ¿Por qué utilizamos WireGuard?

Porque permite establecer conexiones VPN cifradas entre los trabajadores remotos y la empresa.

### ¿Por qué no damos a todos los usuarios VPN acceso completo a la LAN?

Porque aplicamos el principio de mínimo privilegio: cada usuario debe acceder únicamente a los servicios que necesita.

### ¿Qué diferencia existe entre Suricata y el WAF?

Suricata supervisa el tráfico de red y genera alertas.

El WAF analiza las peticiones web y puede bloquear ataques dirigidos a la aplicación.

### ¿Qué es un falso positivo?

Es una actividad legítima que una herramienta de seguridad identifica erróneamente como peligrosa.

### ¿Por qué desactivamos las contraseñas SSH?

Para evitar que el acceso remoto dependa de contraseñas que puedan ser adivinadas, reutilizadas o comprometidas.

### ¿Qué diferencia hay entre MaxAuthTries y maxretry?

`MaxAuthTries` pertenece a OpenSSH y limita los intentos de autenticación por conexión.

`maxretry` pertenece a Fail2ban y determina cuántos fallos registrados pueden provocar un bloqueo.

### ¿Por qué Lynis no llega a 100?

Porque todavía existen recomendaciones pendientes y el índice analiza muchos aspectos del sistema.

No todas las recomendaciones tienen la misma importancia en todos los entornos.

---

# 13. Conclusión

Esta práctica nos ha permitido trabajar con diferentes herramientas de seguridad que se utilizan para proteger redes, servicios y servidores Linux.

Uno de los aspectos más interesantes ha sido comprobar cómo se complementan las distintas medidas.

Con nftables controlamos qué comunicaciones están permitidas. Con WireGuard protegemos el acceso remoto. Con Suricata podemos detectar actividades sospechosas y con ModSecurity añadimos protección específica para la aplicación web.

Por último, hemos reforzado el servidor de reservas mediante SSH, Fail2ban y Nginx, y hemos utilizado Lynis para evaluar las mejoras.

También hemos aprendido a diagnosticar problemas reales de configuración, especialmente al trabajar con reglas de firewall, claves VPN y contenedores Docker.

En general, esta práctica me ha servido para comprender mejor que la seguridad no depende de una sola herramienta, sino de combinar diferentes medidas y comprobar que todas funcionan correctamente.

---

## 📌 Nota sobre las claves privadas

Las claves utilizadas en WireGuard corresponden exclusivamente a un laboratorio educativo.

En un entorno real, las claves privadas no deben publicarse en repositorios ni compartirse con otros usuarios.

---

**Asignatura:** Seguridad y Alta Disponibilidad (SAD)  
**Curso:** 2.º ASIR  
**Práctica:** Bodegas Atlántico — El perímetro  
**Herramientas principales:** nftables, WireGuard, Suricata, ModSecurity, Fail2ban, Nginx y Lynis.
