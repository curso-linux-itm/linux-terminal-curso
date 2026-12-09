# Clase 4 · Copiar, mover y eliminar archivos

[← Clase 3](03-crear-y-eliminar-directorios-y-archivos.md) · [📚 Índice](../README.md) · [Clase 5 →](05-busqueda-de-archivos.md)

---

### Objetivo de la clase

- Aprender a copiar archivos y directorios (cp).

- Saber mover o renombrar archivos y directorios (mv).

- Eliminar archivos y directorios con contenido (rm, rm -r).

- Combinar estos comandos con navegación (cd), verificación (pwd, ls) y edición (nano, touch).

- Entender la diferencia entre copiar (original queda) y mover (original desaparece).

- Ser extremadamente cuidadoso con rm -rf (poder destructivo).

Conceptos previos (para explicar antes de los comandos)

- Ya sabes crear directorios y archivos con mkdir, touch, nano.

- Ahora vas a:

  - Duplicar archivos/carpetas en otros lugares (cp).

  - Reubicar o renombrar archivos/carpetas (mv).

  - Eliminar archivos y directorios con contenido (rm).

- Reglas de oro:

  - Siempre verifica con pwd + ls antes y después.

  - rm no pregunta ni tiene papelera: cuando borras, se va para siempre.

  - rm -rf es extremadamente peligroso (borra todo recursivamente sin preguntar).

Comandos de la clase

1. pwd, ls -l, ls -la (repaso como verificación)

- Para qué sirve en esta clase: confirmar que las operaciones de copiar/mover/borrar funcionaron correctamente (tamaños, ubicaciones, existencia).

- Ejemplo:

```bash
pwd
ls -la
```

2. cp

- Significado: copy (copiar).

- Qué hace: copia archivos o directorios a una nueva ubicación dejando el original intacto.

- Para qué sirve: duplicar archivos/carpetas para backups, pruebas, o trabajar en copias sin tocar originales.

- Sintaxis básica:

```bash
cp ORIGEN DESTINO
```

Casos:

1.  Copiar archivo:

```bash
cp archivo_original.txt copia.txt
ls -l *.txt # ambos archivos aparecen
```

2.  Copiar archivo a otro directorio:

```bash
cp notas.txt ../backup/
```

3.  Copiar directorio:

```bash
cp -r directorio1 directorio2/
```

Opciones importantes:

- -r (recursive):

  - Qué hace: copia directorios recursivamente (incluye todo el contenido, subdirectorios y archivos).

  - Sin -r: solo copia archivos, falla con directorios.

  - Ejemplo:

```bash
mkdir dir1
touch dir1/archivo.txt
cp dir1 dir2 # ERROR: es un directorio
cp -r dir1 dir2 # OK: copia todo
ls -la dir2/ # contiene archivo.txt
```

- -i (interactive):

  - Qué hace: pregunta antes de sobrescribir un archivo que ya existe.

  - Ejemplo:

```bash
cp -i archivo.txt copia.txt # "¿Sobrescribir? (y/n)"
```

- -v (verbose):

  - Qué hace: muestra en pantalla qué está copiando.

  - Ejemplo:

```bash
cp -v archivo.txt copia.txt
# "'archivo.txt' -> 'copia.txt'"
```

3. mv

- Significado: move (mover).

- Qué hace: mueve archivo/directorio a nueva ubicación o lo renombra (el original desaparece).

- Para qué sirve: reorganizar archivos, cambiar nombres, mover entre carpetas.

- Sintaxis:

```bash
mv ORIGEN DESTINO
```

Casos:

1.  Mover archivo a otro directorio:

```bash
mv notas.txt ../backup/
ls *.txt # notas.txt desapareció
ls ../backup/ # ahora está ahí
```

2.  Renombrar archivo:

```bash
mv notas.txt notas_clase4.txt
ls *.txt # ahora se llama notas_clase4.txt
```

3.  Mover directorio:

```bash
mv carpeta1 ../backup/
```

Opciones:

- -i: pregunta antes de sobrescribir.

- -v: muestra qué está moviendo.

- Ejemplo:

```bash
mv -iv archivo.txt nuevo_nombre.txt
```

4. rm

- Significado: remove (eliminar).

- Qué hace: elimina archivos de forma permanente (sin papelera).

- Para qué sirve: borrar archivos que ya no necesitas.

- Sintaxis:

```bash
rm NOMBRE_ARCHIVO
```

- Ejemplo:

```bash
touch archivo_prueba.txt
ls -l
rm archivo_prueba.txt
ls -l # desapareció
```

- ¡ADVERTENCIA!: No pregunta confirmación.

5. rm -r (recursivo)

- Significado: rm con -r = recursive (recursivo).

- Qué hace: elimina directorios con todo su contenido (archivos y subdirectorios).

- Para qué sirve: borrar carpetas completas.

- ¡PELIGRO EXTREMO!: Puede borrar mucho contenido rápidamente.

- Ejemplo:

```bash
mkdir carpeta_con_contenido
touch carpeta_con_contenido/arch1.txt carpeta_con_contenido/arch2.txt
ls -la carpeta_con_contenido/
rm -r carpeta_con_contenido
ls # desapareció completamente
```

Opciones de rm:

- -f (force): fuerza el borrado sin preguntar (ignora errores menores).

- -i: pregunta antes de cada borrado (modo seguro).

- -v: muestra qué está borrando.

COMANDOS ABSOLUTAMENTE PROHIBIDOS – Explicación detallada

```bash
rm -rf /
rm -rf /
```

Qué hace paso a paso:

-r = recursivo (todo lo que encuentre dentro de cada subdirectorio)

-f = fuerza (sin preguntar ni confirmar nada)

/ = RAÍZ DEL SISTEMA COMPLETO

Consecuencias:

1.  Borra /bin → no quedan comandos ejecutables (ls, cd, rm, nada funciona).

2.  Borra /etc → todas las configuraciones del sistema destruidas.

3.  Borra /home → todos los usuarios pierden sus archivos personales.

4.  Borra /lib → el kernel y librerías desaparecen, sistema colapsa.

Resultado: sistema operativo completamente inutilizable, necesita reinstalación desde cero.

```bash
rm -rf ~
rm -rf ~
```

Qué hace:

-r = recursivo (borra todo tu árbol personal)

-f = fuerza sin preguntar

~ = TU DIRECTORIO PERSONAL COMPLETO (/home/tu_usuario)

Consecuencias:

1.  Borra Documentos, Descargas, Imágenes, etc.

2.  Borra proyectos, notas, archivos personales.

3.  Borra configuraciones (.bashrc, .ssh, historial, etc.).

Resultado: pierdes todo tu espacio de trabajo personal.

Comparación: cp vs mv vs rm

| Acción                | cp              | mv                   | rm             |
|-----------------------|-----------------|----------------------|----------------|
| Qué pasa con original | Se queda        | Desaparece           | Desaparece     |
| Resultado             | Duplicado       | Reubicado/renombrado | Eliminado      |
| Directorio            | cp -r           | Sí                   | rm -r          |
| Ejemplo               | cp a.txt b.txt  | mv a.txt b.txt       | rm b.txt       |
| Cuándo usar           | Backup, pruebas | Reorganizar          | Limpiar basura |

Ejemplos

Ejemplo 1 – Copiar archivo (con opciones)

```bash
cd curso_linux/clase3/ejemplos/tareas/
pwd
# Crear archivo original
nano original.txt
# escribir algo, Ctrl+O, Ctrl+X
ls -l original.txt
# Copia simple
cp original.txt copia.txt
ls -l *.txt # ambos aparecen
# Copia con opciones seguras
cp -riv original.txt copia_segura.txt
# verbose + interactivo + recursivo (aunque sea archivo)
```

Ejemplo 2 – Mover y renombrar

```bash
# Mover archivo
```

```bash
cp original.txt ../backup/
ls *.txt # original.txt sigue aquí
ls ../backup/ # copia está en backup
# Renombrar
mv copia.txt copia_renombrada.txt
ls *.txt # ahora se llama copia_renombrada.txt
```

Ejemplo 3 – Eliminar archivo

```bash
touch basura.txt
ls -l basura.txt
rm basura.txt
ls -l basura.txt # No existe
```

Ejemplo 4 – Eliminar directorio con contenido (SEGURO)

```bash
mkdir carpeta_con_contenido
touch carpeta_con_contenido/arch1.txt carpeta_con_contenido/arch2.txt
ls -la carpeta_con_contenido/
# Borrado seguro (con -i)
rm -riv carpeta_con_contenido/
# Pregunta antes de cada archivo: y/n
```

Ejemplo 5 – Comparación cp vs mv en acción

```bash
# Preparar archivos
```

```bash
touch archivo1.txt archivo2.txt
# cp: duplicado
cp archivo1.txt archivo1_copia.txt
ls archivo1*
# mv: original desaparece
mv archivo2.txt archivo2_movido.txt
ls archivo2* # archivo2.txt ya no existe
```

TAREA 2: GESTIÓN DE ARCHIVOS Y DIRECTORIOS

Instrucciones de entrega:

1.  Genera un documento (Word/PDF).

2.  En cada ejercicio, incluye la captura de pantalla (screenshot) donde se vea el comando ejecutado y su resultado.

3.  Responde las preguntas de texto debajo de cada imagen.

4.  ADVERTENCIA: Ten mucho cuidado con el comando rm. Si tienes dudas, revisa bien la ruta antes de dar Enter.

### Bloque A – Preparación y Verificación Inicial

1\. Contexto del usuario

- Ejecuta la siguiente secuencia para saber quién eres y dónde estás:

```bash
whoami
cd
pwd
ls -la
```

- Evidencia: Pega la captura de pantalla.

- Responde en el documento:

  - ¿Cuál es tu usuario?

  - ¿Cuál es la ruta exacta de tu directorio home?

  - Aproximadamente, ¿cuántos elementos (carpetas + archivos) te mostró el comando ls -la?

2\. Navegación al sistema

- Sal de tu casa un momento y vuelve:

```bash
cd /
cd home
pwd
ls
cd
pwd
```

- Evidencia: Pega la captura de pantalla.

- Responde en el documento:

  - Cuando estuviste en /home, ¿cuántas carpetas de usuario viste listadas?

### Bloque B – Crear Estructura de Trabajo (Clase 3)

3\. Crear el árbol de directorios

- Vamos a crear una estructura profunda con un solo comando. Escribe con cuidado:

```bash
cd
mkdir -p practica_clases/tareas_clase4/{backup,originales,copias}
cd practica_clases/tareas_clase4/
pwd
ls -la
```

- Evidencia: Pega la captura. Es vital que se vean las carpetas backup, originales y copias creadas.

> Responde en el documento: Confirma copiando y pegando aquí la ruta completa que te mostró pwd.

4\. Crear y editar archivos

- Vamos a crear contenido real:

```bash
cd originales/
touch archivo1.txt archivo2.txt
nano archivo1.txt
# (Escribe dentro: "Contenido de prueba 1", Guarda con Ctrl+O, Sal con Ctrl+X)
nano archivo2.txt
# (Escribe dentro: "Contenido de prueba 2", Guarda y Sal)
ls -l
```

- Evidencia: Pega la captura del ls -l final.

- Responde en el documento: Mira la columna de tamaño (bytes) en tu captura. ¿Cuánto pesa cada archivo aproximadamente? (Debe ser mayor a 0).

### Bloque C – Copiar Archivos (Clase 4)

5\. Copias simples y recursivas

- Vamos a duplicar información:

```bash
cd .. # (Volvemos a tareas_clase4/)
cp originales/archivo1.txt copias/
cp -r originales/ backup/
ls -la copias/
ls -la backup/
```

- Evidencia: Pega la captura donde se vea el contenido de copias y backup.

- Responde en el documento: ¿Qué comando usaste para copiar la carpeta entera originales dentro de backup?

6\. Copia interactiva (Seguridad)

- Intenta sobrescribir un archivo para ver la advertencia:

```bash
touch copias/archivo2.txt
cp -i originales/archivo2.txt copias/archivo2.txt
```

- Evidencia: Pega la captura justo cuando el sistema te hace la pregunta de confirmación.

- Responde en el documento: ¿Qué te preguntó exactamente el sistema? ¿Qué letra escribiste para aceptar?

### Bloque D – Mover y Renombrar (Clase 4)

7\. Mover (Cortar y Pegar)

- Vamos a mover un archivo de lugar:

```bash
mv originales/archivo1.txt backup/
ls originales/
ls backup/
```

- Evidencia: Pega la captura de pantalla.

> Observación: Verifica en tu imagen: ¿El archivo1.txt desapareció de la carpeta originales? (Sí/No).

8\. Renombrar

- Cambiemos el nombre de un archivo existente:

```bash
cd copias/
mv archivo1.txt archivo1_renombrado.txt
ls -l *.txt
```

- Evidencia: Pega la captura donde se vea el nuevo nombre.

### Bloque E – Eliminar con Cuidado (Clase 4)

9\. Borrado simple

- Elimina el archivo que acabas de renombrar:

```bash
cd ..
```

```bash
rm copias/archivo1_renombrado.txt
ls copias/
```

- Evidencia: Pega la captura demostrando que la carpeta copias ya no tiene ese archivo.

10\. Borrado de directorios (Vacíos vs Llenos)

- Ejecuta esta secuencia para probar los dos tipos de borrado:

```bash
mkdir carpeta_vacia
rmdir carpeta_vacia
mkdir carpeta_llena
touch carpeta_llena/test.txt
rm -ri carpeta_llena/
```

- Evidencia: Pega la captura del proceso de rm -ri.

- Responde en el documento: El comando rm -ri te hizo varias preguntas. ¿Cuántas veces tuviste que confirmar con "y" (yes) o "s" (sí)?

### Bloque F – Reflexión Final

11\. Historial de comandos

- Filtra tu historial para ver qué has hecho:

```bash
history | grep -E "(cp|mv|rm|mkdir)" | tail -10
```

- Evidencia: Pega la captura del historial.

- Tabla de Análisis: Elige 3 comandos de esa lista y explica para qué sirven con tus propias palabras.

12\. Estado Final

- Muestra cómo quedó tu trabajo:

```bash
cd
ls -R practica_clases/tareas_clase4/
```

- Evidencia: Pega la captura final de la estructura

### Bloque 2: Búsqueda y texto (Clases 5-8)

---

[← Clase 3](03-crear-y-eliminar-directorios-y-archivos.md) · [📚 Índice](../README.md) · [Clase 5 →](05-busqueda-de-archivos.md)
