# Respuestas · Práctica 2 · Bodegas Atlántico

> Rellena este fichero en tu ordenador. Va en la entrega (`./lab.sh entregar`) y en la defensa te pueden preguntar por él.

## Bloque A · Piensa como un atacante (nmap)

Desde la calle: `./lab.sh cliente` y dentro `nmap -Pn -p 22,80,443,5432,8080 198.51.100.254`. Pega la salida:

```text

nmap -Pn -p 22,80,443,5432,8080 198.51.100.254
Starting Nmap 7.95 ( https://nmap.org ) at 2026-11-09 17:16 UTC
Nmap scan report for sad-p2-fw.sad-p2_calle (198.51.100.254)
Host is up (0.00012s latency).

PORT     STATE    SERVICE
22/tcp   filtered ssh
80/tcp   open     http
443/tcp  open     https
5432/tcp filtered postgresql
8080/tcp filtered http-proxy
MAC Address: 2E:2E:E4:71:8B:DB (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 1.46 seconds


(pega aquí la salida de nmap)
```

## Bloque A · El contador

Después de `./lab.sh comprobar`, mira `./lab.sh ver`. ¿Cuántos paquetes lleva el contador de A6? ¿Quién los ha mandado?

>

## Bloque B · La prueba del cifrado

En el firewall (`./lab.sh fw`): `tcpdump -ni wan host 198.51.100.62 -c 6`. Mientras, en otra terminal, el comercial
(`./lab.sh comercial`) hace `curl http://172.16.10.20:8080`. Pega lo que sale en el firewall:

```text

root@fw:/# tcpdump -ni wan host 198.51.100.62 -c 6
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on wan, link-type EN10MB (Ethernet), snapshot length 262144 bytes
18:50:33.744163 IP 198.51.100.62.40917 > 198.51.100.254.51820: UDP, length 32
18:50:58.829291 IP 198.51.100.62.40917 > 198.51.100.254.51820: UDP, length 32
18:50:58.829676 IP 198.51.100.62.40917 > 198.51.100.254.51820: UDP, length 148
18:50:58.830470 IP 198.51.100.254.51820 > 198.51.100.62.40917: UDP, length 92
18:50:58.831042 IP 198.51.100.62.40917 > 198.51.100.254.51820: UDP, length 32
18:51:03.949178 ARP, Request who-has 198.51.100.62 tell 198.51.100.254, length 28
6 packets captured
9 packets received by filter
0 packets dropped by kernel


(pega aquí la salida de tcpdump)
```

En dos líneas: ¿qué se ve por la calle y qué NO se ve?

>

## Bloque C · Para la defensa (C4)

Del **mismo ataque** (la inyección a la web): ¿qué ve el vigilante de la red (el IDS) y qué ve el portero de la web? ¿Por
qué hacen falta los dos?

>### C4 · Suricata y WAF ante el mismo ataque

Ante un mismo ataque de inyección SQL sobre la web (`http://198.51.100.254/?id=1' OR '1'='1`), cada herramienta inspecciona el tráfico desde una capa y posición distinta:

1. **Qué ve Suricata (Capa de Red / Transporte — IDS perimetral):**
   * Escucha en la interfaz externa (`wan`) del firewall, **antes** del DNAT, viendo paquetes IP en bruto, puertos TCP, flags (SYN, ACK) y frecuencias de conexión.
   * Aunque en HTTP plano (puerto 80) puede detectar cadenas literales en el *payload* si tiene firmas para ello, **no entiende la lógica ni la estructura de una aplicación web**: no decodifica múltiples niveles de ofuscación (URL encoding, Unicode, comentarios SQL intercalados) ni puede inspeccionar el contenido si el tráfico viaja cifrado por **HTTPS (puerto 443)** sin descifrado TLS. Además, configurado como IDS (`alert`), registra el evento pero no bloquea la petición en curso.

2. **Qué ve el WAF (Capa de Aplicación — Proxy inverso HTTP):**
   * Recibe la petición HTTP completa en la puerta de la aplicación (`172.16.20.30:8080`), ya reensamblada y normalizada (URI, cabeceras, parámetros `GET`/`POST`, cookies y cuerpo).
   * Gracias a ModSecurity y OWASP CRS, decodifica las entradas y evalúa el contexto semántico mediante puntuación de anomalías (*anomaly scoring*), detectando patrones de inyección SQL aunque estén ofuscados y **bloqueando activamente** la petición con un `403 Forbidden` antes de que alcance al servidor web o a la base de datos.
   * Sin embargo, es completamente ciego fuera del tráfico HTTP/HTTPS (no ve escaneos de puertos, ataques a SSH en el puerto 22 ni inundaciones ICMP/SYN).

3. **Por qué hacen falta los dos (Defensa en profundidad):**
   * Porque son **complementarios y cubren capas diferentes**. Suricata protege el perímetro y todos los servicios de red de la infraestructura (detectando reconocimientos, escaneos o fuerza bruta por SSH), mientras que el WAF actúa como especialista en capa 7 protegiendo la lógica de la aplicación web y la base de datos frente a ataques diseñados para parecer tráfico web legítimo.

## Bloque D · La nota del servidor (D0 y D4)

Nota del análisis **antes** de bastionar (D0):

>

Nota **después** (D4). ¿Por qué no llega a 100? ¿Significa que el servidor sigue inseguro? Comenta un aviso que siga saliendo.

>
### D4 · Auditoría de bastionado con Lynis

* **Puntuación inicial (D0):** XX / 100
* **Puntuación tras bastionado (D3):** YY / 100

**1. ¿Por qué no llega a 100?**
El índice de endurecimiento (*Hardening Index*) de Lynis evalúa cientos de controles diseñados para servidores físicos completos en producción (particionado independiente de `/tmp`, `/var` y `/home`, protección del gestor de arranque GRUB con contraseña, instalación de herramientas de integridad de archivos como AIDE, auditoría del kernel con `auditd` o deshabilitación de compiladores). En un entorno de laboratorio ligero (y especialmente sobre contenedores donde el kernel se comparte con el anfitrión y no existe GRUB ni particiones separadas), muchos de esos controles no aplican o penalizan por arquitectura.

**2. ¿Significa que el servidor sigue inseguro?**
**No.** La puntuación de Lynis es una métrica orientativa de defensa en profundidad, no un aprobado o suspenso. Con los cambios realizados en D0–D3 (eliminación de usuarios con UID 0 ocultos y permisos SUID innecesarios, acceso SSH exclusivo por clave pública sin `root`, bloqueo automático ante fuerza bruta con Fail2ban y cabeceras HTTP seguras en Nginx) se han cerrado los vectores de ataque críticos para un servicio expuesto en la DMZ.

**3. Ejemplo de aviso que sigue saliendo en el informe:**
* **`FILE-6310` (Separación de particiones `/tmp`, `/var`, `/home`):** Lynis sugiere montar estos directorios en particiones separadas con opciones restrictivas (`noexec`, `nosuid`, `nodev`) para evitar que un atacante llene el sistema de archivos raíz o ejecute binarios maliciosos desde directorios temporales. En este laboratorio no aparece separado porque el sistema de archivos raíz se despliega sobre una única imagen de contenedor.
*(Nota: puedes sustituir este ejemplo por cualquier otra sugerencia real de tu informe, como `SSH-7408` sobre parámetros adicionales de `sshd_config` o `KRNL-5820` sobre parámetros `sysctl`).*