# Clase 10 · Usuarios, grupos y privilegios

[← Clase 9](09-disco-y-sistema.md) · [📚 Índice](../README.md) · [Clase 11 →](11-permisos-de-archivos.md)

---

### Objetivo de la clase

- Ver usuarios conectados y quién eres tú.

- Entender grupos y permisos básicos.

- Cambiar usuario con su.

- Ejecutar comandos como root con sudo.

- Preparar para permisos (chmod) y servicios (systemctl).

Conceptos previos

Usuario: cuenta que usa el sistema (tú, root, otros).
Root: usuario superadministrador (poder total).
Grupo: conjunto de usuarios con mismos permisos (users, sudo, adm).
UID/GID: números únicos de usuario/grupo.
Sudoers: archivo que dice quién puede usar sudo.

Comandos de la clase

1. id – Quién eres (usuario/grupos)

Qué hace: muestra tu UID, GID y grupos.

Banderas:

| Bandera     | Efecto                     |
|-------------|----------------------------|
| Sin bandera | Todo (UID, GID, grupos) ⭐ |
| -u          | Solo UID numérico          |
| -g          | Solo GID numérico          |
| -G          | Solo lista grupos          |
| -n          | Nombres en vez de números  |

Ejemplos:

```bash
id # ⭐ TODO completo
id -u # Solo tu UID
id -G # Solo números grupos
id -Gn # Solo nombres grupos
id tuusuario # Info de otro usuario
```

Salida típica:

```text
uid=1000(tuusuario) gid=1000(tuusuario) groups=1000(tuusuario),4(adm),24(cdrom),27(sudo)
```

2. who – Usuarios conectados AHORA

Qué hace: usuarios con sesión activa en este momento.

Banderas:

| Bandera     | Efecto                    |
|-------------|---------------------------|
| Sin bandera | Básico ⭐                 |
| -a          | TODO (runlevel, procesos) |
| -u          | Idle time                 |
| --count     | Solo número total         |

Ejemplos:

```bash
who # ⭐ Quién está conectado
who -u # Con tiempo idle
who --count # Solo número
```

Salida típica:

```text
tuusuario pts/0 2026-01-15 16:30 (192.168.1.100)
estudiante pts/1 2026-01-15 16:35 (localhost)
```

3. last – Historial de conexiones

Qué hace: últimos logins (historial sesiones).

Banderas:

| Bandera     | Efecto         |
|-------------|----------------|
| Sin bandera | Todo el historial ⭐ |
| -n 5        | Últimos 5      |
| -F          | Fecha completa |

Ejemplos:

```bash
last # ⭐ Historial de accesos (usa -n para limitar)
last -n 5 # Solo 5 más recientes
last -F # Fechas completas
```

4. su – Cambiar usuario COMPLETO

Significado: switch user.
Qué hace: toma shell completo de otro usuario (normalmente root).

Banderas:

| Bandera     | Efecto                                |
|-------------|---------------------------------------|
| Sin bandera | Usuario root (pide pass root)         |
| su -        | Login completo (variables entorno) ⭐ |
| su usuario  | Cambiar a ese usuario                 |

Ejemplos:

```bash
whoami # tuusuario
su # Pide pass ROOT (en Ubuntu root no tiene contraseña por defecto: usa sudo -i)
whoami # root
exit # Volver
su - # ⭐ Login completo como root (env vars)
whoami # root
pwd # /
exit
su profesor # Cambiar a usuario profesor (si existe)
```

5. sudo – Ejecutar COMO root (1 comando)

Qué hace: ejecuta 1 solo comando como root y vuelve a tu usuario.

Banderas:

| Bandera     | Efecto                      |
|-------------|-----------------------------|
| Sin bandera | Básico ⭐                   |
| -s          | Shell interactivo como root |
| -u usuario  | Como otro usuario           |
| -i          | Login simulado              |
| -l          | Lista comandos permitidos   |

Ejemplos:

```bash
whoami # tuusuario
sudo whoami # root (1 comando)
whoami # tuusuario (volviste)
sudo apt update # Actualiza repos (común)
sudo -s # ⭐ Shell como root (Ctrl+D salir)
whoami # root
exit # Volver
sudo -l # Ver qué comandos sudo te permiten
```

Diferencia su vs sudo:

| Comando | Efecto                   | Regresa automáticamente |
|---------|--------------------------|-------------------------|
| su -    | Shell completo como root | No (manualmente exit)   |
| sudo    | 1 comando como root      | Sí                      |

Ejemplos encadenados para la clase

Ejemplo 1 – ¿Quién soy y qué grupos tengo?

```bash
id # Tu identidad completa
id -Gn # Solo nombres grupos
groups # Alias de id -Gn
```

Interpretación: Si tienes grupo sudo → puedes usar sudo.

Ejemplo 2 – ¿Quién está conectado ahora?

```bash
who # Usuarios activos
who -u # Con tiempo idle
```

Interpretación: pts/0 = terminal SSH/consola, :0 = sesión gráfica.

Ejemplo 3 – Historial de accesos

```bash
last -n 5 # Últimos 5 logins
```

Interpretación: detecta accesos sospechosos o fallidos.

Ejemplo 4 – su (cambiar usuario)

```bash
whoami # tuusuario
su - # Pide pass root
whoami # root
pwd # /
ls /root # Archivos root
exit # Volver a tuusuario
whoami # tuusuario
```

Ejemplo 5 – sudo (comando rápido)

```bash
ls /root # Permission denied
sudo ls /root # OK como root
whoami # Sigues siendo tuusuario
```

Ejemplo 6 – Diagnóstico privilegios

```bash
id # Tus grupos
sudo -l # Comandos que sudo te permite
sudo whoami # Prueba sudo funciona
```

Ejemplo 7 – COMBINADO completo

```bash
echo "=== QUIÉN SOY ==="; id;
echo "=== CONECTADOS ==="; who;
echo "=== ÚLTIMOS LOGINS ==="; last -n 3;
echo "=== PRUEBA SUDO ==="; sudo whoami;
```

Preguntas clase:

1.  ¿Tienes grupo sudo en tu id?

2.  ¿Cuántos usuarios están conectados (who)?

3.  ¿su - vs sudo ls /root cuál diferencia?

4.  ¿Qué comando ves en sudo -l más usado?

TAREA 5: DISCO, MEMORIA Y USUARIOS

Instrucciones de entrega:

1.  Genera un documento (Word/PDF) llamado Tarea5_TuNombre.pdf.

2.  En cada ejercicio, incluye la captura de pantalla (screenshot) donde se vea el comando ejecutado y su resultado.

3.  Responde las preguntas de texto debajo de cada imagen.

EJERCICIO 1: Espacio en Disco (df y du)

1\. Estado de los discos

- Ejecuta este comando para ver las particiones y el tipo de sistema de archivos:

```bash
df -hT
```

- Evidencia: Pega la captura completa.

- Responde en el documento: ¿Cuál es el tamaño total (Size) de tu partición raíz /?

2\. ¿Qué llena tu casa?

- Vamos a pesar tu carpeta personal:

```bash
cd ~
```

```bash
du -sh .
```

```bash
du -sh *
```

- Evidencia: Pega la captura.

- Responde en el documento: Mira la lista. ¿Cuál es la carpeta o archivo más pesado de tu home?

3\. Análisis profundo

- Entra a esa carpeta pesada (la que identificaste arriba) y mide su contenido:

```bash
cd [NOMBRE_DE_LA_CARPETA_PESADA]
du -sh *
```

- Evidencia: Pega la captura.

EJERCICIO 2: Memoria RAM y Carga (free y uptime)

4\. Memoria Inicial

- Revisa cuánta RAM tienes disponible:

```bash
free -h
```

- Evidencia: Pega la captura.

5\. Tiempo encendido y carga

- ¿Hace cuánto no apagas la PC?

```bash
uptime
uptime -p
```

- Evidencia: Pega la captura.

6\. Prueba de Estrés (Navegador)

- Vamos a ver cómo cambia la RAM al abrir un programa pesado:

```bash
free -h # 1. Memoria antes
```

firefox & \# 2. Abrimos navegador (o chrome &)

```bash
sleep 10 # 3. Esperamos a que cargue
free -h # 4. Memoria después
```

- Evidencia: Pega la captura donde se vean los dos free -h.

- Responde en el documento: Compara los valores. ¿Aumentó el uso de la memoria Swap? (Sí/No).

EJERCICIO 3: Identidad y Usuarios (id y who)

7\. Tu credencial

- Muestra tu ID y tus grupos:

```bash
id
id -Gn
```

- Evidencia: Pega la captura.

- Responde en el documento: En la lista de grupos, ¿aparece el grupo sudo o wheel?

8\. ¿Quién está conectado?

- Mira quién más está en el sistema y el historial de accesos:

```bash
who -u
last -n 5
```

- Evidencia: Pega la captura.

EJERCICIO 4: Elevación de Privilegios (su vs sudo)

En este ejercicio es vital que observes cómo cambia el prompt (el texto a la izquierda del cursor).

9\. Intento fallido

- Intenta ver una carpeta prohibida siendo un usuario normal:

```bash
whoami
ls -la /root
```

- Evidencia: Pega la captura mostrando el mensaje de "Permiso denegado".

10\. El comando su (Switch User)

- Vamos a intentar convertirnos en root (Si no tienes contraseña de root configurada, puede fallar, captura el error si sucede):

```bash
su
# (Pon la contraseña si la tienes)
whoami
pwd
exit
```

- Evidencia: Pega la captura.

11\. El comando sudo (Super User Do)

- Ahora usaremos tu propia contraseña para pedir permiso temporal:

```bash
sudo ls /root
whoami
```

- Evidencia: Pega la captura demostrando que sudo sí te dejó ver la carpeta.

- Responde en el documento: Al ejecutar whoami después del sudo ls, ¿el sistema dice que eres root o sigue diciendo tu nombre de usuario?

EJERCICIO 5: Poderes de Sudo

12\. Chequeo de poderes

- ¿Qué tienes permitido hacer?

```bash
sudo -l
```

- Evidencia: Pega la captura.

- Responde: ¿Dice (ALL : ALL) ALL o tienes alguna restricción?

13\. Shell de root (sudo -s)

- Una forma segura de quedarse como root un rato:

```bash
sudo -s
whoami
pwd
exit
```

- Evidencia: Pega la captura. Fíjate que el símbolo del prompt cambió de \$ a \#.

14\. El Script de Salud

- Copia y pega este bloque entero en tu terminal para hacer un chequeo rápido del sistema:

```bash
echo "=== DISCO RAÍZ ==="; df -hT | grep " /$"; \
echo "=== HOME ==="; cd ~; du -shc * | tail -1; \
echo "=== RAM ==="; free -h | head -2; \
echo "=== UP ==="; uptime -p;
```

- Evidencia: Pega la captura del resultado final.

- Reflexión: Basado en esos datos, ¿dirías que tu sistema está "sano" (tiene espacio y memoria libre) o está saturado? Justifica tu respuesta.

---

[← Clase 9](09-disco-y-sistema.md) · [📚 Índice](../README.md) · [Clase 11 →](11-permisos-de-archivos.md)
