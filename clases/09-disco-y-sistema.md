# Clase 9 · Información de disco y sistema

[← Clase 8](08-procesos-y-recursos.md) · [📚 Índice](../README.md) · [Clase 10 →](10-usuarios-grupos-y-privilegios.md)

---

### Objetivo de la clase

- Ver el uso de disco (qué tan llenos están tus discos).

- Medir cuánto ocupan tus carpetas.

- Revisar memoria RAM disponible y usada.

- Revisar tiempo encendido y carga del sistema.

- Preparar base para luego entender rendimiento y servicios.

Conceptos previos

- Sistema de archivos: estructura donde se guardan archivos y carpetas (/, /home, /var, etc.).

- Partición / disco: sección del disco físico que el sistema ve como unidad (ej. /dev/sda1).

- RAM: memoria rápida donde viven los programas mientras corren.

- Swap: espacio en disco usado como "RAM de emergencia" cuando se llena la RAM.

- Carga del sistema (load average): qué tan ocupado está el CPU (número de procesos esperando ejecutar).

Comandos de la clase

1. df – Uso de disco

Significado: disk free.
Qué hace: muestra cuánto espacio de disco hay usado y libre por cada sistema de archivos.

Sintaxis básica:

```bash
df -h
```

-h: formato "humano" (KB, MB, GB). ⭐ SIEMPRE USAR.

Banderas completas:

| Bandera | Efecto                        | Ejemplo       |
|---------|-------------------------------|---------------|
| -h      | Formato humano (GB, MB)       | df -h ⭐      |
| -T      | Tipo filesystem (ext4, NTFS)  | df -hT /      |
| -i      | Inodos (archivos disponibles) | df -i /       |
| --total | Resumen total al final        | df -h --total |

Ejemplos prácticos:

```bash
df -h # BÁSICO humano
df -hT / # Humano + tipo filesystem
df -h --total # Humano + total general
df -i / # Inodos disco raíz
```

Salida típica:

```text
Filesystem Size Used Avail Use% Mounted on
/dev/sda1 100G 60G 36G 63% /
tmpfs 2.0G 2.0M 2.0G 1% /run
/dev/sdb1 500G 100G 400G 20% /home
```

Campos clave:

- Filesystem: /dev/sda1, /dev/sdb1.

- Size: tamaño total.

- Used / Avail: usado / disponible.

- Use%: \>90% = ALERTA ROJA.

- Mounted on: /, /home, /var.

2. du – Tamaño de carpetas/archivos

Significado: disk usage.
Qué hace: calcula cuánto espacio ocupan carpetas y archivos específicos.

Sintaxis:

```bash
du [banderas] [ruta]
```

Banderas completas:

| Bandera       | Efecto              | Ejemplo      |
|---------------|---------------------|--------------|
| -s            | Solo resumen final  | du -sh . ⭐  |
| -h            | Formato humano      | du -sh \* ⭐ |
| -c            | Total al final      | du -shc \*   |
| -d 1          | Profundidad 1 nivel | du -d 1 \*   |
| --max-depth=1 | Igual que -d 1      |              |

. vs \* explicado:

| Símbolo | Significado                            | Ejemplo                                 |
|---------|----------------------------------------|-----------------------------------------|
| .       | Carpeta actual completa                | du -sh . = 2.5G total /home/tuusuario   |
| \*      | TODO el contenido de la carpeta actual | du -sh \* = Videos 1.5G, Descargas 500M |

Ejemplos prácticos:

```bash
cd ~
du -sh . # ⭐ TOTAL carpeta actual (tu /home)
du -sh * # ⭐ CADA subcarpeta de /home
du -shc * # Con total final
du -d 1 /home # 1er nivel /home
cd Descargas
du -sh . # Total Descargas
du -sh * # Cada archivo/carpeta dentro Descargas
```

Salida típica:

```text
# du -sh .
```

2.5G .

```bash
# du -sh *
```

1.5G Videos

500M Descargas

200M Documentos

3. free – Memoria RAM y swap

Significado: free memory.
Qué hace: memoria total/usada/libre + swap.

Banderas:

| Bandera | Efecto            | Ejemplo    |
|---------|-------------------|------------|
| -h      | Formato humano    | free -h ⭐ |
| -s 3    | Actualiza cada 3s | free -s 3  |

Ejemplo básico:

```bash
free -h
```

Salida típica:

```text
total used free shared buff/cache available
Mem: 8.0G 3.2G 1.0G 300M 3.8G 4.1G
Swap: 2.0G 200M 1.8G
```

Interpretación:

- available: lo que realmente puedes usar.

- Swap usado \> 500MB: máquina va lenta.

4. uptime – Tiempo encendido y carga

Qué hace: tiempo desde arranque + carga CPU + usuarios.

Banderas:

| Bandera | Efecto             |
|---------|--------------------|
| -p      | Tiempo en palabras |

Ejemplos:

```bash
uptime
uptime -p
```

Salida:

```text
text
14:30 up 3 days, 4:21, 2 users, load average: 0.45, 0.60, 0.70
```

Interpretación:

- up 3 days: 3 días encendida.

- load average: últimos 1/5/15 minutos.

- Regla: carga \> núcleos CPU = saturado (ej. 8.0 en 4 núcleos).

Ejemplos encadenados para la clase

Ejemplo 1 – ¿Cuánto disco me queda?

```bash
df -hT # Ver todo
df -hT | grep " /$" # Solo disco raíz
```

Interpretación: Use% \> 90% = disco lleno.

Ejemplo 2 – ¿Qué llena mi /home?

```bash
cd ~
du -sh . # TOTAL /home
du -sh * # CADA subcarpeta
# Resultado: Descargas 500M ← culpable
cd Descargas
du -sh . # Total Descargas
du -sh * # Qué hay dentro
```

Objetivo: encontrar y limpiar gigantes.

Ejemplo 3 – RAM bajo presión

```bash
free -h # Antes
```

firefox & \# Navegador pesado

```bash
free -h # Después
free -s 3 # Monitoreo live (Ctrl+C parar)
```

Interpretación: Swap subiendo = falta RAM.

Ejemplo 4 – Sistema saturado?

```bash
uptime # Carga alta?
top # Qué proceso come CPU (Shift+P)
```

Interpretación: load \> núcleos = optimizar.

Ejemplo 5 – Diagnóstico COMPLETO (ejecutar todo)

```bash
echo "=== 1. DISCO RAÍZ ==="; df -hT | grep " /$";
echo "=== 2. HOME PESADO ==="; cd ~; du -sh .; du -shc *;
echo "=== 3. RAM ==="; free -h;
echo "=== 4. SISTEMA ==="; uptime;
```

Preguntas para responder en clase:

1.  ¿Tu disco raíz está \<80% o \>90% usado?

2.  ¿Qué subcarpeta pesa MÁS en tu /home?

3.  ¿Cuánta RAM "available" tienes?

¿Load average alta o baja comparada con tus núcleos CPU?

---

[← Clase 8](08-procesos-y-recursos.md) · [📚 Índice](../README.md) · [Clase 10 →](10-usuarios-grupos-y-privilegios.md)
