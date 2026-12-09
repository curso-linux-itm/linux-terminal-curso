# Clase 18 · Variables y alias

[← Clase 17](17-scripts-basicos.md) · [📚 Índice](../README.md) · [Clase 19 →](19-tareas-programadas-con-cron.md)

---

### Objetivos de la clase

- Dominar el uso de echo para salida de datos.

- Diferenciar entre Variables de Entorno y Variables Propias.

- Crear Alias para ahorrar tiempo (Atajos de teclado).

- Aprender a hacer cambios permanentes en Linux (.bashrc).

Conceptos Clave (Para la pizarra)

- Variable: Una "caja" con nombre que guarda un valor.

- Variable de Entorno: Datos que Linux ya conoce sobre ti (\$USER, \$HOME).

- Alias: Un apodo para un comando largo.

- \$ (Dólar): La llave para abrir la "caja" y ver qué hay dentro.

### BLOQUE 1: Variables de Entorno (Lo que Linux ya sabe)

Estas variables ya están creadas por el sistema.

```bash
echo "Usuario actual: $USER" # Muestra el nombre de tu usuario
echo "Tu hogar es: $HOME" # Muestra la ruta de tu carpeta personal
echo "Terminal en uso: $SHELL" # Muestra la ruta del intérprete (bash)
```

```bash
echo "Ruta de búsqueda: $PATH" # Directorios donde Linux busca comandos
```

Regla: Siempre usa \$ para llamar a la variable. Sin el \$, Linux cree que es solo texto normal.

Ejemplos:

Pregunta 1: ¿Qué comando muestra SOLO tu nombre de usuario?
Respuesta: `echo $USER`

Pregunta 2: Si tecleas echo \$HOME, ¿qué esperas ver? (Pide que lo ejecuten)
Respuesta: /home/\[su_usuario\] como /home/juan

Pregunta 3: ¿Qué hace echo \$PATH? ¿Es útil para sysadmin?
Respuesta: Muestra rutas donde busca comandos; sí, para diagnosticar "command not found"

Pregunta 4: Escribe UN comando que muestre usuario + fecha en UNA línea.
Respuesta: `echo "Usuario: $USER - $(date +%H:%M)"`

Pregunta 5: ¿Por qué falla echo USER (sin \$)?
Respuesta: Linux busca comando "USER", no variable

### BLOQUE 2: Crear TUS propias Variables

Aquí es donde tú guardas tus propios datos.

```bash
# 1. Crear variable simple (OJO: Sin espacios junto al =)
CURSO="Linux Clase 18" # Guarda texto en la variable CURSO
# 2. Usar la variable
echo "Bienvenidos a $CURSO" # Muestra el contenido de la caja CURSO
# 3. Guardar el resultado de un comando (Subshell)
FECHA=$(date) # Ejecuta 'date' y guarda el resultado
echo "Hoy es: $FECHA" # Muestra el resultado guardado
```

Regla de Oro:

```bash
NOMBRE="Juan" # Correcto
```

NOMBRE = "Juan" (Error: Linux pensará que NOMBRE es un comando)

Ejemplos:

Pregunta 6: Crea una variable MAESTRO="Carlos" y muéstrala. (Ejecutar en vivo)
Respuesta: `MAESTRO="Carlos" && echo $MAESTRO`

Pregunta 7: ¿Por qué falla MAESTRO = "Carlos"? Escribe la forma correcta.
Respuesta: Espacios alrededor =; correcto: MAESTRO="Carlos"

Pregunta 8: Guarda TU IP en variable IP y muéstrala: IP=\_\_\_
Respuesta: `IP=$(hostname -I) && echo $IP`

### BLOQUE 3: Script con Variables (Práctica Real)

Vamos a unificar todo en un archivo ejecutable.

1\. Crear el archivo: nano ~/clase18-vars.sh

2\. Contenido del script:

```bash
#!/bin/bash # Indica que el script usa Bash
# --- Variables Propias ---
```

```bash
TEMA="Variables y Alias" # Definimos el tema
ESTUDIANTE=$USER # Copiamos una variable de entorno a una propia
# --- Variables con Comandos ---
IP=$(hostname -I) # Guarda tu dirección IP local
```

```bash
# --- Mostrar Reporte ---
```

```bash
echo "============================="
echo "CLASE: $TEMA" # Usa la variable TEMA
echo " Alumno: $ESTUDIANTE" # Usa la variable ESTUDIANTE
echo " Tu IP es: $IP" # Usa el resultado del comando
echo "============================="
```

3\. Dar permisos y ejecutar:

```bash
chmod +x ~/clase18-vars.sh # Da permiso de ejecución
```

```bash
dos2unix ~/clase18-vars.sh # Limpia formatos de Windows si existen
```

```bash
./clase18-vars.sh # Ejecuta el script
```

Ejemplos:

Script Práctico

Pregunta 9: Abre nano ~/test-vars.sh, escribe variable GRUPO="Clase18" y ejecuta. ¿Funciona?
Respuesta: Sí tras chmod +x y ./test-vars.sh

Pregunta 10: En el script clase18-vars.sh, ¿qué hace ESTUDIANTE=\$USER?
Respuesta: Copia variable entorno a variable local

### BLOQUE 4: ALIAS (Atajos Personalizados)

A. Temporales (Se borran al cerrar la terminal)

```bash
alias ll='ls -la' # Crea el atajo 'll' para lista detallada
alias red='ip a' # Crea el atajo 'red' para ver interfaces
alias ..='cd ..' # Crea el atajo '..' para subir de carpeta
alias # Muestra TODOS los alias activos en el sistema
```

B. Permanentes (Para siempre en tu "mochila" .bashrc)

```bash
# 1. Guardar en el archivo de configuración (.bashrc)
echo 'alias ll="ls -la"' >> ~/.bashrc # Agrega 'll' al final del archivo
echo 'alias sysinfo="~/clase18-vars.sh"' >> ~/.bashrc # Alias para tu script
# 2. Activar cambios inmediatamente
source ~/.bashrc # Recarga el archivo sin cerrar la terminal
```

Ejemplos:

Pregunta 11: Crea alias rapido='ls -la' y prueba. ¿Funciona rapido?
Respuesta: `alias rapido='ls -la' → rapido`

Pregunta 12: Haz ll permanente. Escribe los 2 comandos.
Respuesta: `echo 'alias ll="ls -la"' >> ~/.bashrc → source ~/.bashrc`

Pregunta 13: Abre NUEVA terminal. ¿Funciona ll? ¿Por qué?
Respuesta: Sí, porque .bashrc permanente

### BLOQUE 5: unalias (Borrar lo que creaste)

```bash
unalias ll # Borra el alias 'll' de esta sesión
unalias -a # Borra TODOS los alias (limpieza total)
```

Nota: Si borras un alias con unalias pero está escrito en el .bashrc, volverá a aparecer la próxima vez que abras la terminal.

Ejemplo:

Pregunta 14: Borra alias ll. ¿Qué comando usas?
Respuesta: unalias ll

TAREA 9: MI PRIMER SCRIPT Y ATAJOS

### Objetivo

Crear un script que nos dé la bienvenida y convertirlo en un comando personalizado.

PASO 1: El Error de Formato (dos2unix)

A veces, al copiar código de internet, el script no funciona porque tiene caracteres ocultos de Windows.

1.  Instrucción: Ejecuta este comando para crear un script con errores intencionales:

> printf '#!/bin/bash\r\necho "Reparando..."\r\n' \> ~/reparar.sh

2.  Pregunta: Intenta ejecutarlo con ./reparar.sh. Si te da error, escribe el comando para limpiarlo y que funcione:

Respuesta Correcta: dos2unix ~/reparar.sh

PASO 2: Crear el Script de Bienvenida

Instrucción: Crea un script llamado bienvenida.sh usando nano con el siguiente contenido:

```bash
#!/bin/bash
```

```bash
NOMBRE="Tu_Nombre_Aqui"
echo "Hola $NOMBRE, bienvenido a Linux."
echo "Hoy es: $(date)"
```

1.  Pregunta: ¿Qué comando usas para darle permisos de ejecución al script?

Respuesta Correcta: chmod +x bienvenida.sh

2.  Pregunta: ¿Cómo se ejecuta el script estando dentro de la carpeta?

Respuesta Correcta: ./bienvenida.sh (Nota: Es vital que recuerden el ./)

PASO 3: Crear un Alias Permanente

Queremos que el comando se llame simplemente “hola”.

1.  Pregunta: Completa el comando para guardar el alias dentro del archivo .bashrc:

Respuesta Correcta: `echo 'alias hola="~/bienvenida.sh"' >> ~/.bashrc`

2.  Pregunta: ¿Qué comando usas para activar el alias sin cerrar la terminal?

Respuesta Correcta: source ~/.bashrc

PASO 4: Conceptos Rápidos

1\. Une con una línea el símbolo con su función:

- \$

Respuesta Correcta: Se pone antes de una variable para ver su valor (Ej: \$USER).

- \#

Respuesta Correcta: Sirve para poner comentarios en el script (Linux ignora estas líneas).

- .bashrc

Respuesta Correcta: Sirve para guardar un alias para siempre (es la "mochila" de configuración).

2\. Reto Extra: Crea un alias temporal llamado “limpiar” que sirva para borrar todo lo que hay en la pantalla de la terminal.

Respuesta Correcta: `alias limpiar="clear"`

---

[← Clase 17](17-scripts-basicos.md) · [📚 Índice](../README.md) · [Clase 19 →](19-tareas-programadas-con-cron.md)
