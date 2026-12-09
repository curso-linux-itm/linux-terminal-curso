# Clase 6 · Filtros básicos de texto

[← Clase 5](05-busqueda-de-archivos.md) · [📚 Índice](../README.md) · [Clase 7 →](07-pipes-y-redirecciones.md)

---

### Objetivo de la clase

- Aprender a buscar texto dentro de archivos con grep.

- Contar, ordenar y filtrar líneas duplicadas (wc, sort, uniq).

- Combinar con búsqueda de archivos (find), navegación (cd) y verificación (pwd, ls).

- Entender piping básico (\|) para encadenar comandos.

- Filtrar resultados para análisis práctico.

Conceptos previos

- Ya sabes encontrar archivos (find, locate).

- Ahora analizarás su contenido: buscar palabras, contar líneas, ordenar resultados.

- Piping \|: salida de un comando → entrada del siguiente.

Comandos de la clase

1. pwd, ls, cd, find (repaso)

Para: ubicarte y crear archivos de prueba.

2. cat

- Significado: catenate (concatenar).

- Qué hace: muestra contenido completo de archivos en terminal.

- Para qué sirve: leer archivos de texto rápidamente.

- Ejemplo:

```bash
echo "línea 1" > prueba.txt
```

```bash
cat prueba.txt
# línea 1
```

3. echo

- Significado: echo (eco, repetir).

- Qué hace: imprime texto en pantalla o lo guarda en archivo.

- Para qué sirve: crear archivos de prueba, mostrar mensajes.

- Ejemplo:

```bash
echo "Hola mundo" # imprime en pantalla
```

```bash
echo "Línea 1" > archivo.txt # guarda en archivo (sobrescribe)
echo "Línea 2" >> archivo.txt # agrega al final (>> no sobrescribe)
```

```bash
cat archivo.txt
```

4. \>\> (redirección de salida)

- Qué es: redirige salida de comando a archivo.

- \>: sobrescribe archivo.

- \>\>: agrega al final.

- Ejemplo:

```bash
echo "Primera línea" > log.txt
echo "Segunda línea" >> log.txt
```

```bash
cat log.txt
```

5. grep

- Significado: global regular expression print.

- Qué hace: busca texto dentro de archivos.

- Sintaxis:

```bash
grep "TEXTO" ARCHIVO
```

Casos:

```bash
# Crear archivo de prueba
echo -e "ERROR conexión\nINFO servidor\nERROR disco" > log.txt
```

```bash
grep "ERROR" log.txt
# ERROR conexión
# ERROR disco
grep -i "error" log.txt # insensible a mayúsculas
grep -n "ERROR" log.txt # con número de línea
grep -r "ERROR" . # recursivo (todos archivos)
```

6. wc

- Significado: word count.

- Qué hace: cuenta líneas (-l), palabras (-w), caracteres (-c).

- Ejemplo:

```bash
grep "ERROR" log.txt | wc -l
# 2
```

7. sort

- Significado: sort (ordenar).

- Qué hace: ordena líneas alfabéticamente (sort) o numéricamente (sort -n).

- Ejemplo:

```bash
echo -e "beta\nalfa\ngamma" | sort
# alfa
# beta
# gamma
```

8. uniq

- Significado: unique (único).

- Qué hace: elimina líneas duplicadas consecutivas.

- Requiere sort antes.

- Ejemplo:

```bash
echo -e "a\na\nb" | sort | uniq
# a
# b
```

Piping (\|)

text

comando1 \| comando2

│

Salida1 ──────→ Entrada2

Ejemplo:

text

```bash
grep "ERROR" log.txt | wc -l
```

│

Líneas con ERROR → Contarlas

Ejemplos

Ejemplo 1 – Crear datos de prueba

```bash
cd curso_linux/clase6/
mkdir datos/
cd datos/
# echo + redirección
```

```bash
echo "ERROR conexión fallida" > log.txt
```

```bash
echo "INFO servidor OK" >> log.txt
echo "ERROR disco lleno" >> log.txt
echo "WARNING memoria baja" >> log.txt
cat log.txt # verificar
```

Ejemplo2 – grep básico

```bash
grep "ERROR" log.txt
# ERROR conexión fallida
# ERROR disco lleno
grep "INFO" log.txt
# INFO servidor OK
```

Ejemplo 3 – grep con opciones

```bash
grep -i "error" log.txt # mayúsculas/minúsculas
grep -n "ERROR" log.txt # número de línea
grep -r "ERROR" . # recursivo
```

Ejemplo 4 – Pipeline paso a paso

```bash
# Contar errores
```

```bash
grep "ERROR" log.txt | wc -l
# 2
# Errores únicos ordenados
grep "ERROR" log.txt | sort | uniq
# ERROR conexión fallida
# ERROR disco lleno
```

Ejemplo 5 – Combinar con Clases anteriores

```bash
cd ..
```

```bash
pwd # /home/usuario/curso_linux/clase6/
# Buscar archivos .txt con errores
find datos/ -name "*.txt" -exec grep "ERROR" {} \;
# Crear backup de logs problemáticos
mkdir logs_problematicos
cp datos/log.txt logs_problematicos/
```

TAREA 3: BÚSQUEDA Y FILTROS DE TEXTO

Instrucciones de entrega:

1.  Genera un documento (Word/PDF).

2.  En cada ejercicio, incluye la captura de pantalla (screenshot) donde se vea el comando ejecutado y su resultado.

3.  Responde las preguntas de texto debajo de cada imagen.

4.  Nota: En esta tarea usaremos mucho el símbolo \| (pipe). Asegúrate de saber escribirlo en tu teclado (Generalmente está cerca del número 1 o al lado de la Z).

### Bloque A – Preparar el Entorno

1\. Crear carpeta de trabajo

- Vamos a crear una ruta específica para organizar esta práctica:

```bash
cd
mkdir -p curso_linux/tarea_clase6/datos
cd curso_linux/tarea_clase6/datos
pwd
ls
```

- Evidencia: Pega la captura de pantalla. (El ls no debe mostrar nada aún).

- Responde en el documento: Copia y pega la ruta completa que te mostró el comando pwd.

2\. Crear archivo de logs (Simulación)

- Usaremos nano para crear un archivo con datos falsos:

```bash
nano log_miapp.txt
```

- Dentro del editor, escribe el siguiente texto (respeta las mayúsculas en ERROR, INFO, WARNING):

2024-01-10 ERROR: fallo de conexión

2024-01-10 INFO: inicio correcto

2024-01-11 WARNING: uso alto de memoria

2024-01-11 ERROR: disco casi lleno

2024-01-12 INFO: proceso completado

2024-01-12 ERROR: tiempo de espera agotado

- Guarda (Ctrl+O, Enter) y Sal (Ctrl+X).

- Verifica el contenido:

```bash
ls -l
cat log_miapp.txt
```

- Evidencia: Pega la captura del cat donde se lean todas las líneas.

### Bloque B – Buscar con Grep

3\. Buscar errores

- Filtra solo las líneas que contienen problemas:

```bash
grep "ERROR" log_miapp.txt
```

- Evidencia: Pega la captura.

- Responde en el documento: ¿Cuántas líneas de resultado aparecieron?

4\. Buscar con número de línea

- Repite la búsqueda, pero pidiendo la ubicación exacta:

```bash
grep -n "ERROR" log_miapp.txt
```

- Evidencia: Pega la captura.

- Responde en el documento: ¿En qué números de línea (1, 2, 3...) se encuentran los errores?

5\. Búsqueda insensible a mayúsculas

- Busca la palabra "info" aunque en el archivo esté escrita como "INFO":

```bash
grep -i "info" log_miapp.txt
```

- Evidencia: Pega la captura.

- Explica en el documento: ¿Qué función cumple la opción -i en este comando?

### Bloque C – Contar con wc y Tuberías (\|)

6\. Conteo simple

- Cuenta cuántas líneas tiene tu archivo en total:

```bash
wc -l log_miapp.txt
```

- Evidencia: Pega la captura.

7\. Conteo filtrado (Pipeline)

- Ahora combinaremos dos comandos. Primero buscamos, y luego contamos el resultado:

```bash
grep "ERROR" log_miapp.txt | wc -l
```

- Evidencia: Pega la captura con el número final.

- Análisis: Explica con tus propias palabras qué hace cada parte de esta tubería:

  - grep "ERROR" log_miapp.txt → (¿Qué hace esta parte?)

  - \| → (¿Qué hace el tubo?)

  - wc -l → (¿Qué hace esta parte con lo que recibió?)

### Bloque D – Ordenar y Eliminar Duplicados

8\. Crear lista de usuarios

- Crea un nuevo archivo con nombres repetidos a propósito:

```bash
nano usuarios.txt
```

(Escribe dentro: ana, juan, pedro, ana, juan, maria, ana - uno por línea).

- Guarda y muestra el contenido desordenado:

```bash
cat usuarios.txt
```

- Evidencia: Pega la captura del cat.

9\. Limpiar la lista

- Ordena alfabéticamente y elimina los repetidos en un solo paso:

```bash
sort usuarios.txt | uniq
```

- Evidencia: Pega la captura con la lista limpia.

10\. Contar repeticiones

- Averigua cuántas veces aparece cada persona:

```bash
sort usuarios.txt | uniq -c
```

- Evidencia: Pega la captura.

- Responde en el documento: ¿Qué significa el número que aparece a la izquierda de cada nombre?

### Bloque E – Combinar Todo (Mini Análisis)

11\. Unir archivos (Redirección)

- Junta los logs y los usuarios en un solo archivo maestro:

```bash
cat log_miapp.txt usuarios.txt > mix_logs.txt
cat mix_logs.txt
```

- Evidencia: Pega la captura del archivo combinado.

12\. Búsqueda de palabra exacta

- Busca "ana" asegurándote de que sea la palabra completa:

```bash
grep -w "ana" mix_logs.txt
```

- Evidencia: Pega la captura.

- Explica en el documento: ¿Para qué sirve la opción -w? (Intenta pensar qué pasaría si buscaras "ana" y existiera un usuario llamado "mariana" sin usar -w).

13\. Búsqueda masiva (Wildcards)

- Busca la palabra "ERROR" en todos los archivos de texto de la carpeta al mismo tiempo:

```bash
grep "ERROR" *.txt
```

- Evidencia: Pega la captura.

- Responde en el documento: Observa la salida. ¿En qué archivo(s) encontró la palabra ERROR?

### Bloque F – Reflexión Final

14\. Historial de herramientas

- Muestra tus últimos comandos:

```bash
history | tail -n 15
```

- Evidencia: Pega la captura.

- Tabla de Análisis: Elige 5 comandos de la lista donde uses grep, wc, sort o uniq y explica para qué los usaste.

  - Ejemplo: grep "ERROR" ... -\> Lo usé para encontrar fallos en el log.

---

[← Clase 5](05-busqueda-de-archivos.md) · [📚 Índice](../README.md) · [Clase 7 →](07-pipes-y-redirecciones.md)
