# Clase 8 · Procesos y recursos básicos

[← Clase 7](07-pipes-y-redirecciones.md) · [📚 Índice](../README.md) · [Clase 9 →](09-disco-y-sistema.md)

---

### Objetivo de la clase

Al finalizar entenderás y dominarás:

- Ver procesos que corren en tu sistema (ps, top, htop)

- Terminar procesos rebeldes (kill, pkill)

- Gestionar trabajos en segundo plano (jobs, fg, bg)

- Verificar uso de recursos (CPU, memoria, carga del sistema)

- Combinar con navegación y verificación de clases anteriores

Conceptos previos

✅ Proceso = programa en ejecución (Firefox, terminal, servidor web)

✅ PID = Process ID (número único de cada proceso)

✅ Trabajos = procesos lanzados DESDE tu terminal actual

✅ Cada proceso consume: CPU, RAM, disco

1. ps – Lista de procesos

Significado: process status
Qué hace: muestra fotografía instantánea de procesos corriendo

Sintaxis básica:

```bash
ps # Solo tus procesos
ps aux # TODOS los procesos del sistema
```

aux explicado:

- a = todos los usuarios

- u = formato de usuario

- x = procesos sin terminal (<u>demonios</u>)

Salida explicada línea por línea:

| USER   | PID  | %CPU | %MEM | VSZ   | RSS  | TTY   | STAT | START | TIME+ | COMMAND |
|--------|------|------|------|-------|------|-------|------|-------|-------|---------|
| tuuser | 1234 | 0.1  | 0.2  | 12345 | 6789 | pts/0 | S+   | 10:00 | 0:00  | bash    |

| Columna | Significado                            |
|---------|----------------------------------------|
| USER    | Dueño del proceso                      |
| PID     | Número único (¡este es el importante!) |
| %CPU    | % de procesador usado                  |
| %MEM    | % de memoria RAM usada                 |
| COMMAND | Nombre del programa                    |

Ejemplos útiles:

```bash
ps aux | grep bash # Todos tus bash corriendo
ps aux | grep firefox # Firefox (varios PIDs)
ps aux | grep $$ # Procesos de tu shell actual
```

2. top y htop – Monitoreo en tiempo real

`top` (viene instalado)

Qué hace: monitor LIVE de procesos, CPU, memoria

```bash
top
```

Salida en tiempo real:

```text
Tasks: 200 total, 1 running, 199 sleeping
%Cpu(s): 5.2 us, 2.1 sy, 0.0 ni, 92.7 id
MiB Mem : 8000.0 total, 2000.0 free, 4000.0 used
| PID  | USER   | PR  | NI  | VIRT    | RES    | SHR    | S   | %CPU | %MEM | TIME+   | COMMAND |
|------|--------|-----|-----|---------|--------|--------|-----|------|------|---------|---------|
| 1234 | tuuser | 20  | 0   | 123.4Mi | 67.8Mi | 20.1Mi | S   | 1.2  | 0.8  | 0:01.23 | firefox |
```

Controles interactivos:

q → Salir

P → Ordenar por CPU (mayor primero)

M → Ordenar por memoria

k → Matar proceso (te pide PID)

Flechas ↑↓ → Navegar procesos

Espacio → Actualizar manual

`htop` (mejor, pero hay que instalarlo)

Instalación:

```bash
# Ubuntu/Debian
```

```bash
sudo apt update && sudo apt install htop
# Fedora/RHEL
sudo dnf install htop
# Arch
sudo pacman -S htop
```

Ventajas sobre top:

✅ Colores bonitos

✅ Scroll con flechas

✅ Teclas función F1-F10

✅ Árbol de procesos (F5)

✅ Matar con F9 (menú señales)

✅ Buscar con F3

Controles htop COMPLETOS:

text

F1/F2 → Ayuda/Configurar

F3 → Buscar proceso

F4 → Filtrar

F5 → Árbol procesos (jerarquía)

F6 → Cambiar columna de orden

F7/F8 → Ajustar prioridad

F9 → Matar proceso (elige señal)

F10/q → Salir

Ejemplo htop:

```bash
htop
# 1. F3 → escribe "firefox" → ENTER
# 2. Flechas → selecciona firefox
# 3. F9 → -9 (SIGKILL) → ENTER
# 4. F10 → salir
```

3. kill – Control preciso por PID

Significado: kill (matar/controlar)
Qué hace: envía señales a procesos específicos por PID

Las 4 señales principales:

| Número | Nombre  | Efecto                               | Cuándo usar            | Ejemplo           |
|--------|---------|--------------------------------------|------------------------|-------------------|
| -9     | SIGKILL | Fuerza INMEDIATA. No puede ignorarse | Proceso 100% colgado   | Firefox congelado |
| -15    | SIGTERM | Termina suavemente (default)         | Cierre normal          | kill 1234         |
| -1     | SIGHUP  | Recarga configuración                | Servidores web         | kill -1 987 nginx |
| -2     | SIGINT  | Interrupción (Ctrl+C)                | Programas interactivos | Ping pausado      |

Por defecto = SIGTERM (-15):

```bash
kill 12345 # = kill -15 12345 (suave)
kill -9 12345 # Fuerza
```

Ejemplos prácticos de las 4 señales:

1\. SIGTERM (-15) – Cierre suave (por defecto)

```bash
ps aux | grep firefox
# tuuser 5678 1.2 3.4 234567 89012 pts/1 Sl+ 10:30 0:05 firefox
kill 5678
# Firefox guarda pestañas y cierra normalmente
```

2\. SIGKILL (-9) – Fuerza total

```bash
ps aux | grep calculadora
# tuuser 12345 0.0 1.2 54321 2345 ? S 11:00 0:00 calculadora
kill -9 12345
# Desaparece INMEDIATAMENTE (sin guardar)
```

3\. SIGHUP (-1) – Recarga sin parar

```bash
ps aux | grep nginx
# root 9876 0.0 2.1 123456 78901 ? Ss Jan01 0:45 nginx: master
kill -1 9876
# Nginx RECARGA config SIN downtime
```

4\. SIGINT (-2) – Ctrl+C virtual

```bash
ping google.com & # Ping en fondo (guarda PID)
# [1] 45678
kill -2 45678 # = Ctrl+C en ese ping
```

FLUJOS CORRECTOS:

```bash
# ✅ FLUJO SUAVE → FUERZA
```

```bash
ps aux | grep calculadora # Encuentra PID
kill 12345 # 1. Suave PRIMERO
sleep 2 # Espera 2 seg
ps aux | grep calculadora # 2. ¿Desapareció?
kill -9 12345 # 3. SOLO si sigue vivo
# ✅ Regla de oro:
# SIGTERM SIEMPRE PRIMERO
# SIGKILL SOLO EN EMERGENCIA
```

4. pkill – Mata por NOMBRE (¡Más fácil!)

Significado: process kill por nombre
Qué hace: NO necesitas buscar PID, mata todos los procesos con ese nombre

Sintaxis:

```bash
pkill [señal] nombre_proceso
```

Igual que kill pero mágico:

```bash
# LARGO con kill:
```

```bash
ps aux | grep firefox
kill 5678 5679 5680 5681
# 1 COMANDO con pkill:
pkill firefox # ¡Todos los firefox!
```

Ejemplos pkill:

1\. Suave (default SIGTERM):

```bash
pkill firefox
# Todos los firefox se cierran normalmente
```

2\. Fuerza:

```bash
pkill -9 chrome
# Todos los chrome MUERTOS inmediatamente
```

3\. Recarga:

```bash
pkill -1 nginx
# TODOS los nginx recargan config
```

4\. Por usuario:

```bash
pkill -u $USER firefox
# Solo firefox DE TU USUARIO
```

Comparación kill vs pkill:

| Situación              | Comando correcto       |
|------------------------|------------------------|
| PID específico         | kill 12345             |
| Todos del mismo nombre | pkill firefox          |
| Usuario específico     | pkill -u tuuser chrome |
| Preciso + múltiple     | kill 123 456 789       |

5\. Gestión de trabajos (jobs, fg, bg)

Solo afecta procesos de TU terminal actual

Trabajo = proceso hijo de tu terminal

```bash
# 1. Fondo DESDE inicio:
```

```bash
ping google.com & # & = background
# [1] 45678
# 2. O pausar proceso activo:
ping google.com
```

Ctrl+Z \# Pausa ping

```bash
# [1]+ Stopped ping google.com
# 3. Ver trabajos:
```

```bash
jobs
# [1]+ Stopped ping google.com
# 4. Control:
bg %1 # Manda al fondo
fg %1 # Trae al frente
kill %1 # Mata trabajo
```

COMPARACIÓN VISUAL: ps vs top vs htop

| Comando | Qué hace            | Interfaz           | Mejor para          |
|---------|---------------------|--------------------|---------------------|
| ps aux  | Lista estática      | Texto plano        | Snapshot rápido     |
| top     | Monitor tiempo real | Interactiva básica | Sistema por defecto |
| htop    | Monitor avanzado    | Colores + F1-F10   | USO DIARIO          |

EJEMPLOS PRÁCTICOS

Ejemplo 1: Crisis de memoria

```bash
htop # Firefox come 90% RAM
```

F3 → "firefox" → ENTER

F9 → -9 → ENTER \# Firefox muerto

F10 → salir

Ejemplo 2: Proceso rebelde

```bash
ps aux | grep calculadora # PID=12345
kill 12345 # Suave
sleep 2
ps aux | grep calculadora # ¿Sigue vivo?
pkill -9 calculadora # Fuerza por nombre
```

Ejemplo 3: Servidor web

```bash
# Nginx necesita nueva config
```

```bash
pkill -1 nginx # Recarga suave
curl localhost # Verifica sigue vivo
# Si colgó completamente:
pkill -9 nginx
sudo systemctl start nginx
```

Ejemplo 4: Trabajos múltiples

```bash
ping google.com & # Trabajo 1
ping cloudflare.com & # Trabajo 2
jobs # [1] [2]
kill %1 # Mata solo ping 1
```

EJERCICIO PRÁCTICO FINAL

```bash
# 1. Instala htop
```

```bash
sudo apt install htop
# 2. Abre varios Firefox
# 3. htop → F9 → mata 1 Firefox
# 4. ping google.com & → jobs → bg %1 → fg %1
# 5. pkill firefox → verifica ps aux | grep firefox (vacío)
```

TAREA 4: PROCESOS Y RECURSOS DEL SISTEMA

Instrucciones de entrega:

1.  Genera un documento (Word/PDF) con el nombre: Tarea4_TuNombre.

2.  En cada ejercicio, incluye la captura de pantalla (screenshot) donde se vea el comando ejecutado y su resultado.

3.  Responde las preguntas de texto debajo de cada imagen.

EJERCICIO 1: Exploración de Procesos

1\. Listar procesos

- Vamos a ver qué está corriendo en el sistema actualmente:

```bash
ps aux | head -20
```

- Evidencia: Pega la captura de pantalla.

- Responde en el documento: Observa la columna COMMAND. Escribe el nombre de 3 procesos que te parezcan interesantes de esa lista.

2\. Filtrar tus procesos

- Encuentra todos los procesos relacionados con la terminal (bash):

```bash
ps aux | grep bash
```

- Evidencia: Pega la captura.

3\. Conteo total

- ¿Cuántos programas estás ejecutando ahora mismo?

```bash
ps aux | grep $USER | wc -l
```

- Evidencia: Pega la captura con el número total.

- Responde en el documento: Escribe el número que te salió.

EJERCICIO 2: Monitoreo en Vivo (top y htop)

4\. Uso de top

- Ejecuta top, déjalo correr 10 segundos y observa.

```bash
top
# (Presiona 'q' para salir después de la captura)
```

- Evidencia: Pega la captura de top funcionando.

- Responde en el documento: ¿Cuál es el proceso que consume más CPU en ese momento?

5\. Uso de htop (Gráfico)

- Instala y ejecuta la versión mejorada:

```bash
sudo apt install htop -y
htop
```

- Dentro de htop:

  1.  Presiona F3 y busca la palabra "bash".

  2.  Evidencia 1: Captura mostrando la búsqueda (procesos resaltados).

  3.  Presiona F5 para ver la vista de "Árbol".

  4.  Evidencia 2: Captura mostrando el árbol de procesos.

  5.  Sal con F10.

EJERCICIO 3: El comando kill (Las Señales)

Para este ejercicio necesitarás abrir dos terminales o pestañas.

6\. Muerte Suave (SIGTERM -15)

- Terminal 1: Ejecuta ping -c 1000 google.com y déjalo corriendo.

- Terminal 2:

  1.  Encuentra el ID del proceso: ps aux \| grep "ping google"

  2.  Mátalo suavemente: kill -15 \[EL_PID\]

  3.  Verifica que murió: ps aux \| grep ping

- 📸 Evidencia: Pega la captura de la Terminal 2 con los comandos.

7\. Muerte Forzada (SIGKILL -9)

- Terminal 1: Ejecuta de nuevo ping -c 1000 google.com.

- Terminal 2:

  1.  Busca el nuevo PID.

  2.  Mátalo a la fuerza: kill -9 \[EL_PID\]

- Evidencia: Pega la captura.

8\. Otras señales (SIGHUP y SIGINT)

- Ejecuta estos comandos y toma captura de los resultados:

```bash
# 1. Simular servidor (SIGHUP -1)
```

```bash
sleep 1000 &
kill -1 [PID_DEL_SLEEP]
# (SIGHUP termina a sleep: ya no aparece en ps. En servicios como nginx sí recarga la configuración)
# 2. Interrupción (SIGINT -2, igual a Ctrl+C)
ping google.com &
kill -2 [PID_DEL_PING]
```

- Evidencia: Pega las capturas de ambos intentos.

EJERCICIO 4: El comando pkill (Por nombre)

9\. Matar navegador

- Abre 2 o 3 pestañas de Firefox (o Chrome).

- Mátalo por su nombre:

```bash
pkill firefox
# (Si usas Chrome: pkill chrome)
```

- Evidencia: Pega la captura del comando y verifica con ps aux \| grep firefox que la lista esté vacía.

10\. "Suicidio" de terminal (Cuidado)

- GUARDA TU DOCUMENTO WORD AHORA. Este comando cerrará tus terminales.

- Vamos a matar todos los procesos de tu usuario que contengan "bash":

```bash
pkill -u $USER bash # ⚠️ cierra TODAS tus terminales, incluida esta
```

- Evidencia: Intenta tomar la captura antes de dar Enter. Si se cierra todo, toma captura de tu escritorio vacío o pantalla de inicio de sesión y explica qué pasó en el documento.

EJERCICIO 5: Trabajos en Segundo Plano (jobs)

11\. Gestión de tareas

- Abre una terminal nueva y crea 3 trabajos de fondo:

```bash
ping google.com > /dev/null & # Trabajo [1]
ping cloudflare.com > /dev/null & # Trabajo [2]
ping 8.8.8.8 > /dev/null & # Trabajo [3]
```

- Ejecuta la siguiente secuencia:

```bash
jobs # 1. Ver lista inicial
kill %2 # 2. Matar el trabajo 2
fg %1 # 3. Traer el 1 al frente
# (Presiona Ctrl+Z para pausarlo y mandarlo al limbo)
bg %1 # 4. Mandar el 1 al fondo de nuevo
jobs # 5. Ver lista final
```

- Evidencia: Pega la captura final del comando jobs.

BONUS (+10 Puntos Extra)

12\. El Asesino Visual (htop)

- Abre htop.

- Busca cualquier proceso que esté consumiendo CPU (o usa un sleep de prueba).

- Presiona F9 (Kill).

- Selecciona la señal SIGTERM (15) en el menú lateral y dale Enter.

- Evidencia: Captura del momento exacto en htop (ANTES y DESPUÉS de matarlo).

### Bloque 3: Sistema y permisos (Clases 9-12)

---

[← Clase 7](07-pipes-y-redirecciones.md) · [📚 Índice](../README.md) · [Clase 9 →](09-disco-y-sistema.md)
