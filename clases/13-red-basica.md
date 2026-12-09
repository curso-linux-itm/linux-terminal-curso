# Clase 13 · Red básica

[← Clase 12](12-servicios-con-systemctl.md) · [📚 Índice](../README.md) · [Clase 14 →](14-transferencia-de-archivos.md)

---

### Objetivo de la clase

- Ver configuración de red de tu máquina (ip a, ip route).

- Probar conectividad con otros equipos (ping).

- Ver ruta que siguen los paquetes (traceroute).

- Resolver nombres DNS básicos (host, nslookup).

Conceptos previos

IP: dirección única de tu máquina (ej. 192.168.1.100, 200.100.50.25).
Gateway: dirección del router que conecta tu red local a Internet.
DNS: convierte nombres (google.com) en direcciones IP.
Interfaz: "puerto" de red (ej. eth0 cable, wlan0 wifi).
Ping: prueba si llega señal a otro equipo.

Comandos de la clase

1. ip a – Configuración de red actual

Qué hace: muestra interfaces de red con IPs, máscaras, estado (up/down).

Sintaxis:

```bash
ip a # Todas las interfaces
ip a show # Igual
```

Salida típica:

```text
1: lo: <LOOPBACK,UP> mtu 65536
2: enp0s3: <BROADCAST,MULTICAST,UP> mtu 1500
inet 192.168.1.100/24 brd 192.168.1.255 scope global enp0s3
inet6 fe80::a00:27ff:fe12:3456/64 scope link
```

Clave a entender:

- lo = loopback (local).

- enp0s3 / wlan0 = tu interfaz principal.

- inet 192.168.1.100/24 = tu IP local + máscara (/24 = 255.255.255.0).

- UP = funcionando.

2. ip route – Rutas y gateway

Qué hace: muestra ruta por defecto (gateway) y tablas de enrutamiento.

Sintaxis:

```bash
ip route show
ip r
```

Salida típica:

```text
default via 192.168.1.1 dev enp0s3 proto dhcp
```

192.168.1.0/24 dev enp0s3 proto kernel scope link src 192.168.1.100

Clave:

- default via 192.168.1.1 = tu gateway/router (si sale Internet por ahí).

- 192.168.1.0/24 = tu red local.

3. ping – Probar conectividad

Qué hace: envía paquetes y mide tiempo de respuesta (latencia).

Sintaxis:

```bash
ping IP
ping nombre.com
ping -c 4 IP # Solo 4 paquetes
```

Ejemplos:

```bash
ping 8.8.8.8 # Google DNS (prueba Internet)
ping google.com # Resuelve DNS + conectividad
ping 192.168.1.1 # Tu router
ping -c 4 8.8.8.8 # Solo 4 intentos (Ctrl+C también funciona)
```

Salida:

```text
64 bytes from 8.8.8.8: icmp_seq=1 ttl=117 time=25.6 ms
```

- time=25.6 ms = latencia (menor = mejor).

- Si no responde: problema de conectividad.

4. traceroute o tracepath – Ruta de paquetes

Qué hace: muestra saltos que siguen los paquetes hasta destino.

Sintaxis:

```bash
traceroute google.com
```

tracepath google.com \# No necesita sudo

mtr google.com \# Continuo (Ctrl+C parar)

Salida típica:

```text
1 192.168.1.1 1.2 ms
2 10.0.0.1 15.3 ms
3 200.100.50.1 25.6 ms
4 * * * # Timeout
...
15 142.250.190.78 35.2 ms 142.250.190.78.google.com
```

Interpretación:

- Cada línea = un router/salto en el camino.

- \* \* \* = timeout en ese salto.

- Última línea = destino (IP de google.com).

5\. DNS básico: host y nslookup

Qué hace: convierte nombres ↔ IP.

Ejemplos:

host google.com

```bash
nslookup google.com
dig google.com # Más completo
```

Salida:

```text
google.com has address 142.250.190.78
google.com has IPv6 address 2607:f8b0:4004:808::200e
Ejemplos encadenados
```

Ejemplo 1: Diagnóstico completo de conectividad

```bash
# 1. Tu IP y gateway
```

```bash
ip a | grep "inet "
ip route | grep default
# 2. Ping local
ping -c 2 192.168.1.1
# 3. Ping Internet
ping -c 2 8.8.8.8
# 4. DNS + Internet
ping -c 2 google.com
```

Interpretación:

- Si falla ping gateway → problema red local.

- Si falla ping 8.8.8.8 pero gateway OK → problema Internet.

- Si falla ping google.com pero 8.8.8.8 OK → problema DNS.

Ejemplo 2: ¿Por dónde sale mi tráfico?

tracepath google.com

```bash
# O si no tienes traceroute:
```

tracepath 8.8.8.8

Ejemplo 3: Resolver DNS manual

host google.com

host 8.8.8.8

Ejemplo 4: Problema típico diagnosticado

`ping google.com` → no responde

```bash
ping 8.8.8.8 → sí responde
```

➡️ Problema de DNS

Preguntas clase

1.  ¿Cuál es tu IP local (ip a)?

2.  ¿Cuál es tu gateway (ip route)?

3.  ¿Cuánto tarda tu ping a 8.8.8.8?

4.  ¿Cuántos saltos hasta google.com (traceroute)?

---

[← Clase 12](12-servicios-con-systemctl.md) · [📚 Índice](../README.md) · [Clase 14 →](14-transferencia-de-archivos.md)
