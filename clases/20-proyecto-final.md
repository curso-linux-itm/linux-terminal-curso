# Clase 20 · Proyecto final: TechCorp

[← Clase 19](19-tareas-programadas-con-cron.md) · [📚 Índice](../README.md)

---

🏢 BIENVENIDO A TECHCORP

Tu cargo: Administrador de Sistemas Junior

📩 CORREO DE TU JEFE:

"Hola. Necesito que configures el servidor principal. Tengo miedo de que se llene el disco o se sature la memoria RAM mientras duermo.

Por favor, crea un sistema automático que cumpla estos 4 requisitos:

1.  Vigile la salud del PC: Que anote la fecha, el uso de disco y la memoria RAM.

2.  Guarde un reporte: Esa información debe guardarse en un archivo de texto, sin borrar lo anterior.

3.  Haga copias de seguridad: Crea un segundo script que comprima la carpeta de reportes para ahorrar espacio.

4.  Trabaje solo: Quiero que el reporte se haga cada minuto (para probar) y la copia de seguridad también.

Confío en ti. No me falles."

NOTA: Toma una captura de pantalla en cada fase

🛠️ TU GUÍA DE TRABAJO

### FASE 1: La Oficina (Orden) Un buen SysAdmin es ordenado. No trabajes en el desorden.

1.  Ve a tu carpeta personal.

2.  Crea una carpeta principal llamada TechCorp.

3.  Dentro, crea 3 subcarpetas: scripts, logs y backups.

### FASE 2: El Detective (Script de Monitoreo) Necesitas un script que investigue el sistema.

1.  Crea un archivo monitor.sh dentro de la carpeta scripts.

2.  El código debe hacer esto:

    - Definir una variable con la fecha actual.

    - Escribir en un archivo llamado reporte.txt (dentro de la carpeta logs).

    - Usar \>\> para guardar: La Fecha, El uso de Disco (df -h) y la Memoria RAM (free -h).

3.  ¡Vital! Dale permisos de ejecución o no funcionará.

### FASE 3: El Archivador (Script de Backup) Los reportes ocupan espacio. Vamos a comprimirlos.

1.  Crea un archivo backup.sh dentro de la carpeta scripts.

2.  El código debe hacer esto:

    - Usar el comando tar para comprimir toda la carpeta logs.

    - Guardar el archivo comprimido en la carpeta backups.

3.  Dale permisos de ejecución.

### FASE 4: El Piloto Automático (Cron) Tu jefe quiere que esto funcione mientras duermes.

1.  Abre tu agenda de tareas (crontab).

2.  Programa el monitor.sh para que se ejecute cada minuto.

3.  Programa el backup.sh para que se ejecute cada 2 minutos.

    - Pista: Usa la ruta completa (/home/tu_usuario/...). Si no la sabes, usa pwd.

---

[← Clase 19](19-tareas-programadas-con-cron.md) · [📚 Índice](../README.md)
