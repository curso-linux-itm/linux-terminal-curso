# Clase 12 · Servicios básicos con systemctl

[← Clase 11](11-permisos-de-archivos.md) · [📚 Índice](../README.md) · [Clase 13 →](13-red-basica.md)

---

### Objetivo de la clase

- Entender qué es un servicio en Linux (ej. ssh, nginx).

- Ver el estado de un servicio con systemctl status.

- Iniciar, detener y reiniciar servicios (start, stop, restart).

- Activar/desactivar servicios al arrancar el sistema (enable, disable).

Conceptos previos

- Servicio: programa que corre “de fondo”, sin ventana, normalmente desde que inicia el sistema (ej. servidor SSH, web, base de datos).

- systemd: el “jefe de servicios” moderno en muchas distros (Ubuntu, Debian, Fedora, etc.). systemctl es la herramienta para hablar con systemd.

- Unidad .service: archivo que describe un servicio (cómo se inicia, usuario, etc.).

Comandos de la clase

1. systemctl status – Ver estado de un servicio

Qué hace: muestra si un servicio está activo, detenido, con errores, y algunos logs recientes.

Sintaxis:

```bash
systemctl status nombre.service
systemctl status nombre # suele funcionar igual
```

Ejemplos:

```bash
sudo systemctl status ssh
sudo systemctl status nginx
```

Partes típicas de la salida:

- Loaded: archivo .service y si está enabled o disabled.

- Active: active (running) / inactive / failed.

- Líneas de log al final (muy útiles cuando algo falla).

2. systemctl start/stop/restart – Control en caliente

Qué hace: prende, apaga o reinicia un servicio en este momento.

Sintaxis básica:

```bash
sudo systemctl start nombre
sudo systemctl stop nombre
sudo systemctl restart nombre
sudo systemctl reload nombre # recarga configuración si el servicio lo soporta
```

Ejemplos:

```bash
sudo systemctl start ssh # Enciende SSH ahora
sudo systemctl stop ssh # Apaga SSH ahora
sudo systemctl restart ssh # Reinicia SSH
sudo systemctl status ssh # Ver cómo quedó
```

Puntos clave:

- start/stop afectan ahora, pero no cambian si arranca o no al boot.

- restart es útil cuando cambias configuración (por ejemplo, de nginx).

3. systemctl enable/disable – Arranque automático

Qué hace: indica si un servicio se levanta solo al encender la máquina.

Sintaxis:

```bash
sudo systemctl enable nombre
sudo systemctl disable nombre
```

Ejemplos:

```bash
sudo systemctl enable ssh # Se iniciará en cada arranque
sudo systemctl disable ssh # No se iniciará automáticamente
```

Diferencia importante:

- start = lo prende ahora.

- enable = lo prende en próximos arranques.

4\. Ver lista de servicios

No hace falta memorizar, pero conviene saber que existe:

```bash
systemctl list-units --type=service
systemctl list-unit-files --type=service
```

- El primero muestra servicios cargados en memoria.

- El segundo muestra servicios instalados y si están enabled o disabled.

Ejemplos

Ejemplo 1 – Revisar un servicio (SSH como ejemplo)

```bash
# 1. Ver estado actual
```

```bash
sudo systemctl status ssh
# 2. Si está apagado, prenderlo
sudo systemctl start ssh
# 3. Confirmar que quedó activo
sudo systemctl status ssh
```

Interpretación:

- Si ves Active: active (running) → está corriendo bien.

- Si ves failed → revisar logs o configuración.

Ejemplo 2 – Reiniciar después de cambios

```bash
# Cambiaste configuración (por ejemplo de nginx)
```

```bash
sudo systemctl restart nginx
# Ver que realmente arrancó bien
sudo systemctl status nginx
```

Uso típico: cada vez que editas /etc/nginx/nginx.conf o config similar.

Ejemplo 3 – Controlar arranque automático

```bash
# Ver estado de ssh
```

```bash
sudo systemctl status ssh
# Activar en arranque
sudo systemctl enable ssh
# Detener inicio automático
sudo systemctl disable ssh
```

Interpretación:

- En status verás línea Loaded: ...; enabled o disabled.

Ejemplo 4 – Apagar y levantar un servicio para pruebas

```bash
# 1. Apagar servicio temporalmente
```

```bash
sudo systemctl stop ssh
# 2. Probar que ya no responde (desde otra máquina/terminal)
# 3. Volver a encender
sudo systemctl start ssh
# 4. Confirmar
sudo systemctl status ssh
```

Este patrón sirve para “aislar” si un servicio está causando problemas.

Ejemplo 5 – Checar servicios instalados

```bash
# Lista corta
```

```bash
systemctl list-units --type=service | head
# Lista de archivos .service y si arrancan en boot
systemctl list-unit-files --type=service | head
```

Te ayuda a ver qué servicios existen y cuáles están activados/desactivados.

TAREA 6: PERMISOS Y SERVICIOS

Instrucciones de entrega:

1.  Genera un documento (Word/PDF) llamado Tarea6_TuNombre.pdf.

2.  En cada ejercicio, incluye la captura de pantalla (screenshot) donde se vea el comando ejecutado y su resultado.

3.  Responde las preguntas de texto debajo de cada imagen.

EJERCICIO 1: Leer Permisos (ls -l)

1\. Análisis de atributos

- Vamos a crear un archivo y una carpeta para analizar sus diferencias. Ejecuta:

```bash
cd ~
touch tarea11.txt
mkdir carpeta11
ls -l tarea11.txt
ls -ld carpeta11
```

(Nota: usamos -ld para ver la carpeta en sí, no su contenido).

- Evidencia: Pega la captura donde se vean las líneas de permisos de ambos.

- Responde en el documento (Analizando la primera columna de caracteres):

  - Para tarea11.txt:

    - ¿Es archivo (-) o directorio (d)?

    - ¿Qué permisos tiene el Dueño? (rwx?)

    - ¿Qué permisos tiene el Grupo?

    - ¿Qué permisos tienen los Otros?

EJERCICIO 2: Cambiar Permisos con Números (chmod)

2\. Creación y ejecución

- Crea un pequeño script:

```bash
echo 'echo "Hola desde script"' > script_n.sh
ls -l script_n.sh
```

- 📸 Evidencia 1: Captura de los permisos originales.

3\. Modo Restrictivo (644)

- Cambia los permisos y verifica:

```bash
chmod 644 script_n.sh
ls -l script_n.sh
# Intenta ejecutarlo (debería fallar o decir permiso denegado):
./script_n.sh
```

- Evidencia 2: Captura mostrando los nuevos permisos y el error al intentar ejecutar.

4\. Modo Ejecutable (755)

- Dale permisos de ejecución y prueba de nuevo:

```bash
chmod 755 script_n.sh
ls -l script_n.sh
./script_n.sh
```

- Evidencia 3: Captura mostrando que ahora sí funciona.

- Responde en el documento: Observando las capturas, ¿qué letra nueva apareció en los permisos cuando cambiaste de 644 a 755?

EJERCICIO 3: Cambiar Permisos con Símbolos

5\. Permisos quirúrgicos

- Crea un archivo secreto:

```bash
echo "Secreto" > secreto.txt
ls -l secreto.txt
```

- Evidencia 1: Permisos originales.

6\. Bloqueo total a los demás

- Vamos a darle todo al dueño (u) y quitarle todo al grupo y otros (go):

```bash
chmod u=rwx,go= secreto.txt
ls -l secreto.txt
```

- Evidencia 2: Captura del resultado. Fíjate que al final debe verse como ---.

7\. Dar permiso de lectura

- Ahora permitamos que grupo y otros puedan leer (r):

```bash
chmod go+r secreto.txt
ls -l secreto.txt
```

- Evidencia 3: Captura final.

- Responde en el documento: Al final, ¿quién puede modificar (escribir) el archivo secreto.txt?

EJERCICIO 4: Cambiar Dueño (chown)

8\. Crear archivo como root

- Usaremos sudo para crear un archivo que no nos pertenece:

```bash
sudo touch /tmp/propiedad.txt
ls -l /tmp/propiedad.txt
```

- Evidencia 1: Fíjate que el dueño dice root.

9\. Apropiación del archivo

- Cambia el dueño para que sea tuyo:

```bash
sudo chown $USER /tmp/propiedad.txt
ls -l /tmp/propiedad.txt
```

(Opcional: Si quieres cambiar también el grupo usa \$USER:\$USER).

- Evidencia 2: Captura donde se vea que ahora el dueño es tu usuario.

- Responde en el documento: ¿Por qué tuviste que usar sudo para ejecutar el comando chown?

EJERCICIO 5: Gestión de Servicios (systemctl)

Usaremos el servicio cron para este ejemplo (ya que todos lo tienen instalado por la clase 19). Si prefieres ssh, úsalo.

10\. Ver estado y detener

- Revisa cómo está y apágalo:

```bash
sudo systemctl status cron
sudo systemctl stop cron
sudo systemctl status cron
```

(Presiona q para salir del status si se queda abierto).

- Evidencia 1: Captura donde se vea el estado inactive (dead).

11\. Iniciar y Habilitar

- Enciéndelo de nuevo:

```bash
sudo systemctl start cron
sudo systemctl status cron
```

- Evidencia 2: Captura donde se vea el estado active (running).

12\. Habilitar al arranque

- Verifica si arranca con el sistema:

```bash
sudo systemctl is-enabled cron
```

- Evidencia 3: Captura del resultado (enabled o disabled).

EJERCICIO 6: Mini Diagnóstico Final

13\. Resumen

- Ejecuta este bloque de comandos juntos:

```bash
echo "=== PERMISOS HOME ==="; ls -ld ~; \
echo "=== SCRIPT PRUEBA ==="; ls -l script_n.sh; \
echo "=== SERVICIO CRON ==="; sudo systemctl is-active cron;
```

- Evidencia: Captura de todo el bloque.

- Responde:

  1.  ¿Tu script script_n.sh tiene la letra x (es ejecutable)?

  2.  ¿El servicio cron está activo?

14\. La Bóveda

- Vamos a crear una carpeta blindada:

```bash
mkdir ~/solo-yo
echo "privado" > ~/solo-yo/nota.txt
chmod 700 ~/solo-yo
ls -ld ~/solo-yo
```

- Explica en el documento qué significa el código 700 (drwx------).

- ¿Quién puede entrar?

- ¿Qué pasa si otro usuario intenta hacer cd a esa carpeta?

### Bloque 4: Red y compresión (Clases 13-16)

---

[← Clase 11](11-permisos-de-archivos.md) · [📚 Índice](../README.md) · [Clase 13 →](13-red-basica.md)
