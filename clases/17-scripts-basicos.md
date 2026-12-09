# Clase 17 · Scripts básicos

[← Clase 16](16-gestion-de-paquetes-apt.md) · [📚 Índice](../README.md) · [Clase 18 →](18-variables-y-alias.md)

---

Objetivos de la Clase

1.  Crear y ejecutar tu primer script en Bash.

2.  Manejar permisos de ejecución (chmod +x).

3.  Solucionar errores comunes de formato (dos2unix, shebang).

4.  Uso de Variables y Colores para scripts profesionales.

5.  Crear Alias permanentes en el sistema.

Concepto Clave

Script: Es un archivo de texto plano que contiene una serie de comandos que el sistema ejecuta automáticamente, uno tras otro, de arriba a abajo. Es como una "receta de cocina" para el sistema operativo.

1\. Preparación del Entorno

Antes de empezar, instalamos la herramienta de reparación que usaremos.

```bash
sudo apt update && sudo apt install dos2unix -y
```

2\. Estructura Básica y el "Shebang"

Todo script en Bash debe empezar con una línea mágica. Vamos a crear el primero.

A. Crear el archivo:

```bash
nano ~/hola.sh
```

B. Escribir el contenido (Explicación línea por línea):

```bash
#!/bin/bash
# ^ ESTO ES EL SHEBANG. Indica que usaremos BASH para interpretar el código.
```

```bash
echo "Hola mundo"
echo "Este es mi primer script."
```

(Guarda con Ctrl + O, Enter y Sal con Ctrl + X)

3\. Permisos y Ejecución (chmod y ./)

Si intentas correr el script ahora, fallará. Linux protege el sistema impidiendo que cualquier archivo de texto se ejecute como programa.

A. El Error (Intento sin permisos):

```bash
./hola.sh
```

Salida: bash: ./hola.sh: Permission denied

B. La Solución (chmod +x): Damos permiso de eXecute (Ejecución).

```bash
chmod +x ~/hola.sh
```

C. Ejecución correcta:

```bash
./hola.sh
```

¿Por qué ./? Por seguridad, Linux no busca programas en la carpeta actual. Debes decirle explícitamente: "Ejecuta el archivo hola.sh que está en este directorio (.)".

4\. Diagnóstico de Errores: El problema dos2unix

Este es el error más común cuando copias código de internet o lo escribes en Windows y lo pasas a Linux.

A. Simulación del Error (Script con formato Windows/DOS): Creamos intencionalmente un archivo dañado (con caracteres ocultos \r).

```bash
printf '#!/bin/bash\r\necho "Script roto"\r\n' > ~/error.sh
chmod +x ~/error.sh
```

B. El Fallo:

```bash
./error.sh
```

Salida: /bin/bash^M: bad interpreter: No such file or directory Explicación: Linux ve bash^M en lugar de bash. No encuentra ese programa.

C. La Solución:

```bash
dos2unix ~/error.sh
```

```bash
./error.sh
```

Resultado: El comando limpia los caracteres ocultos y el script funciona.

5\. Nivel Pro: Variables y Colores

Vamos a crear un script , usando colores y datos dinámicos.

A. Crear script avanzado:

```bash
nano ~/estado_sistema.sh
```

B. Código (Copia y pega con atención):

```bash
#!/bin/bash
# 1. DEFINICIÓN DE VARIABLES (Datos y Colores)
```

```bash
USUARIO=$USER # Variable de entorno (ya existe)
FECHA=$(date '+%Y-%m-%d') # Variable creada por comando (subshell)
VERDE='\033[0;32m' # Código ANSI para color verde
ROJO='\033[0;31m' # Código ANSI para color rojo
FIN='\033[0m' # Código para resetear color
# 2. EJECUCIÓN DEL REPORTE
# Esta sección imprime en pantalla el reporte del sistema
echo -e "${VERDE}=== REPORTE DE SISTEMA ===${FIN}" # Imprime el título del reporte en color verde y luego regresa al color normal
echo "Hola, $USUARIO. Hoy es $FECHA" # Muestra un saludo usando las variables USUARIO y FECHA
echo -e "${ROJO}[ CONSUMO DE DISCO ]${FIN}" # Imprime el encabezado de la sección de disco en color rojo
df -h / | tail -1 # Muestra solo la línea importante del uso del disco raíz (/)
echo -e "${ROJO}[ MEMORIA RAM ]${FIN}" # Imprime el encabezado de la sección de memoria RAM en color rojo
free -h | head -2 | tail -1 # Muestra únicamente la línea con el uso actual de la memoria RAM
chmod +x ~/estado_sistema.sh
./estado_sistema.sh
```

6\. Alias: Creando tus propios comandos

Para no tener que buscar la carpeta y escribir ./estado_sistema.sh cada vez, crearemos un alias permanente.

A. Editar la configuración de Bash (.bashrc):

```bash
echo 'alias estado="~/estado_sistema.sh"' >> ~/.bashrc
```

B. Recargar la configuración: Para que el cambio surta efecto inmediatamente sin reiniciar la terminal.

```bash
source ~/.bashrc
```

C. ¡Prueba tu nuevo comando! Desde cualquier carpeta, simplemente escribe:

estado

---

[← Clase 16](16-gestion-de-paquetes-apt.md) · [📚 Índice](../README.md) · [Clase 18 →](18-variables-y-alias.md)
