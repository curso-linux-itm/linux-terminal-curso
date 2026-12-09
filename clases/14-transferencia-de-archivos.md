# Clase 14 · Transferencia de archivos

[← Clase 13](13-red-basica.md) · [📚 Índice](../README.md) · [Clase 15 →](15-compresion-y-empaquetado.md)

---

### Objetivo de la clase

- Descargar archivos desde Internet con wget y curl.

- Hacer peticiones HTTP básicas con curl (GET, ver headers).

- Transferir archivos entre máquinas con scp (SSH seguro).

- Preparar para compresión y paquetes.

Conceptos previos

Descarga: obtener archivo desde servidor web (URL → tu máquina).
URL: dirección web (http://, https://).
SCP: Secure Copy Protocol (copia archivos por SSH cifrado).
Headers HTTP: metadatos de respuesta web (tipo de contenido, tamaño, etc.).

Comandos de la clase

1. wget – Descargar archivos desde Internet

Qué hace: descarga archivos completos desde URLs.

Sintaxis básica:

```bash
wget URL
```

| Bandera                | Efecto                          |
|------------------------|---------------------------------|
| Sin bandera            | Descarga con nombre original    |
| -O archivo             | Guardar con nombre específico   |
| -P carpeta             | Guardar en carpeta              |
| -c                     | Continuar descarga interrumpida |
| --no-check-certificate | Ignorar certificados SSL        |

Ejemplos:

```bash
wget https://httpbin.org/json # Descarga archivo json
wget -O mi-archivo.txt https://httpbin.org/html # Nombre específico
wget -P ~/Descargas https://httpbin.org/image/png # Carpeta específica
```

2. curl – Peticiones web y descargas

Qué hace: hace peticiones HTTP y muestra respuesta completa (más versátil que wget).

Sintaxis básica:

```bash
curl URL
```

Banderas clave:

| Bandera     | Efecto                          |
|-------------|---------------------------------|
| Sin bandera | Muestra contenido web ⭐        |
| -o archivo  | Guardar salida en archivo       |
| -I          | Solo headers (metadatos)        |
| -s          | Silencioso (sin barra progreso) |
| -L          | Seguir redirecciones            |

Ejemplos:

```bash
curl https://httpbin.org/json # Ver respuesta JSON
curl -I https://google.com # Solo headers
curl -s https://httpbin.org/html | head -10 # Silencioso + primeras líneas
curl -L -o pagina.html https://httpbin.org/html # Descarga con redirección
```

Diferencia wget vs curl:

| Comando | Mejor para                                 |
|---------|--------------------------------------------|
| wget    | Descargar archivos grandes automáticamente |
| curl    | Ver respuestas web, probar APIs, headers   |

3. scp – Copia segura entre máquinas

Qué hace: copia archivos entre computadoras usando SSH cifrado.

REQUISITOS IMPORTANTES:

`ssh` (cliente) → ya viene incluido en Ubuntu

ssh SERVER → INSTALAR en máquina DESTINO:

```bash
sudo apt install openssh-server
```

Sintaxis:

```bash
scp [origen] [destino]
```

Formato máquina remota:

usuario@IP:/ruta/archivo

PASO 0: Preparar destino (UNA SOLA VEZ)

```bash
# EN MÁQUINA DESTINO:
```

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable ssh --now
sudo systemctl status ssh # Debe decir "active (running)"
# Verificar escucha puerto 22:
sudo ss -tlnp | grep :22
```

Ejemplos prácticos:

A. Copiar archivo LOCAL → REMOTO

```bash
scp ~/documento.txt martin@192.168.56.102:/home/martin/
```

B. Copiar REMOTO → LOCAL

```bash
scp martin@192.168.56.102:~/documento.txt ./
```

C. Copia recursiva (carpetas)

```bash
scp -r ~/proyecto martin@192.168.56.102:/home/martin/
```

D. Copia entre dos REMOTOS (avanzado)

```bash
scp reyes@192.168.56.101:~/archivo martin@192.168.56.102:/home/martin/
```

Si NO tienes otra máquina: Demo LOCAL

```bash
echo "Secreto" > ~/demo.txt
scp ~/demo.txt localhost:/tmp/ # VM → mismo equipo
scp localhost:/tmp/demo.txt ~/recibido/ # Mismo equipo → VM
ls -l ~/demo.txt ~/recibido/
ls ~/recibido/ # el archivo debe aparecer aquí
```

Verificación PREVIA (siempre haz esto primero)

```bash
# 1. Ping conectividad
```

```bash
ping IP_DESTINO
# 2. SSH funciona
ssh usuario@IP_DESTINO # Debe pedir contraseña
# 3. scp con verbose (opcional)
scp -v archivo usuario@IP:/destino/
```

Banderas útiles:

| Bandera   | Efecto                             |
|-----------|------------------------------------|
| -r        | Recursivo (carpetas) ⭐            |
| -v        | Verbose (ver progreso)             |
| -P puerto | Puerto SSH diferente (ej. -P 2222) |
| -C        | Compresión (archivos grandes)      |

EJEMPLOS

Ejemplo 1: Descarga básica wget vs curl

```bash
# wget (GUARDA archivo)
wget https://httpbin.org/json
ls -l json
cat json | head -20
# curl (MUESTRA en pantalla)
curl https://httpbin.org/json | head -20
```

Ejemplo 2: Descarga con nombre/carpeta

```bash
mkdir ~/pruebas-descarga
wget -O ~/pruebas-descarga/imagen.png https://httpbin.org/image/png
wget -P ~/pruebas-descarga https://httpbin.org/json
ls -l ~/pruebas-descarga
```

Ejemplo 3: curl para ver web/headers

```bash
curl -I https://httpbin.org/html # Solo headers
curl -s https://httpbin.org/html | head -20 # HTML primeras líneas
curl -s https://httpbin.org/json # JSON respuesta
```

Ejemplo 4: scp demo (local)

```bash
# Crear archivo de prueba
```

```bash
echo "Contenido secreto VM1" > ~/secreto.txt
# Copia LOCAL (demo sin VMs)
scp ~/secreto.txt localhost:/tmp/
# Ver en destino
ls -l /tmp/secreto.txt
cat /tmp/secreto.txt
```

Si tienes máquina remota:

```bash
scp ~/secreto.txt usuario@IPremota:/home/usuario/
```

Ejemplo 5: Diagnóstico web

```bash
# Headers página real
```

```bash
curl -I https://httpbin.org/html
# ¿Cuánto pesa?
curl -s https://httpbin.org/html | wc -c
# Redirecciones
curl -L -I https://google.com
```

Preguntas clase

1\. ¿wget o curl para descargar un video largo?

2\. ¿Qué ves con curl -I que NO ves con curl normal?

3\. ¿Por qué scp es más seguro que ftp?

4\. ¿Qué significa -r en scp?

TAREA 7: RED Y TRANSFERENCIA DE ARCHIVOS

Instrucciones de entrega:

1.  Genera un documento (Word/PDF) llamado Tarea7_TuNombre.pdf.

2.  Ejecuta TODOS los comandos en tu terminal.

3.  Incluye las capturas de pantalla solicitadas.

4.  Responde las preguntas de texto debajo de cada imagen en tu documento.

### PARTE 1: RED BÁSICA (Clase 13)

1\. Configuración de Red

- Vamos a averiguar quién eres en la red y quién es tu salida a internet:

```bash
ip a | grep "inet "
ip route | grep default
```

- Captura 1: Toma una foto de los resultados.

- Responde en el documento:

  - ¿Cuál es tu Dirección IP local? (Generalmente empieza con 192.168... o 10.0...).

  - ¿Cuál es la IP de tu Gateway (Puerta de enlace)?

2\. Prueba de Conectividad (Ping)

- Vamos a probar la conexión en 3 niveles (Local, Internet IP, Internet Dominio).

- Nota: En el primer comando, reemplaza \[TU_GATEWAY\] por la IP que encontraste en el ejercicio anterior.

```bash
ping -c 3 [TU_GATEWAY]
ping -c 3 8.8.8.8
ping -c 3 google.com
```

- Captura 2, 3 y 4: Una captura por cada ping.

- Responde en el documento: Observa la línea final rtt min/avg/max de google.com. ¿Cuál fue tu tiempo promedio (avg) de respuesta?

3\. Ruta y Resolución de Nombres (DNS)

- Veamos por dónde viajan tus datos y cómo se traducen los nombres:

tracepath google.com

host google.com

- Captura 5 y 6: Resultados de ambos comandos.

- Responde en el documento:

  - En el tracepath, ¿cuántos saltos (líneas numeradas) hubo hasta llegar al destino?

  - En el host, ¿qué dirección IP te devolvió para google.com?

### PARTE 2: TRANSFERENCIA DE ARCHIVOS (Clase 14)

4\. Descarga con wget

- Descargaremos un archivo de prueba desde internet:

```bash
# 1. Descarga simple
```

```bash
wget https://httpbin.org/json
# 2. Descarga con nombre personalizado (-O)
wget -O ~/mi-json.json https://httpbin.org/json
# 3. Verificamos
ls -l ~/mi-json.json
```

- Captura 7: Captura donde se vean las descargas y el ls -l final.

- Responde en el documento: Según el ls -l, ¿cuál es el tamaño del archivo descargado?

5\. Interacción web con curl

- Vamos a "hablar" con una página web sin navegador:

```bash
# 1. Ver solo los encabezados (Headers)
```

```bash
curl -I https://httpbin.org/html
# 2. Ver el contenido (Primeras 10 líneas)
curl https://httpbin.org/json | head -10
```

- Captura 8 y 9: Resultados de ambos comandos.

- Responde en el documento: ¿Qué información ves en los "headers" (-I) que NO ves en la respuesta normal? (Ej: Tipo de servidor, fecha, tipo de contenido).

6\. Transferencia segura local (scp)

- Simularemos una transferencia segura copiando un archivo a tu propia carpeta temporal (localhost):

```bash
# 1. Crear archivo
```

```bash
echo "Mensaje prueba" > ~/scp-demo.txt
# 2. Copiar vía SSH a /tmp/
scp ~/scp-demo.txt localhost:/tmp/
# 3. Verificar
ls -l /tmp/scp-demo.txt
cat /tmp/scp-demo.txt
```

(Nota: Si te pide contraseña, es la de tu usuario de Linux. Si dice "Connection refused", anótalo en la respuesta).

- Captura 10: Todo el proceso.

- Responde en el documento: ¿El comando scp funcionó correctamente o te dio algún error de conexión?

7\. Resumen en una línea

- Ejecuta este bloque completo para un chequeo rápido:

```bash
echo "=== RED ==="; ip a | grep inet | head -1; ping -c 1 8.8.8.8; \
echo "=== DESCARGA ==="; wget -q -O- https://httpbin.org/json | head -3; \
echo "=== SCP LOCAL ==="; echo "test" > /tmp/testscp; scp /tmp/testscp localhost:/tmp/;
```

- Captura Final: Resultado del bloque.

- Resumen: Escribe en 3 líneas el estado de tu sistema:

  1.  ¿Tu red tiene internet?

  2.  ¿Las descargas funcionan?

  3.  ¿El servicio SSH/SCP funciona localmente?

---

[← Clase 13](13-red-basica.md) · [📚 Índice](../README.md) · [Clase 15 →](15-compresion-y-empaquetado.md)
