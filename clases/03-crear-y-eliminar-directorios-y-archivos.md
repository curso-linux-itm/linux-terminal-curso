# Clase 3 · Crear y eliminar directorios y archivos

[← Clase 2](02-navegacion-con-rutas-y-cd.md) · [📚 Índice](../README.md) · [Clase 4 →](04-copiar-mover-y-eliminar.md)

---

### Objetivo de la clase

- Aprender a crear directorios y archivos vacíos en el sistema.

- Saber eliminar directorios vacíos y archivos.

- Usar mkdir -p para crear rutas completas de una vez.

- Editar archivos con nano.

- Verificar siempre con pwd y ls que las operaciones funcionaron.

- Entender la importancia de ser cuidadoso al eliminar cosas.

Conceptos previos (para explicar antes de los comandos)

- Ahora que sabes moverte con cd, puedes crear tu propio espacio de trabajo dentro de tu directorio personal (~).

- Todo lo que crees estará dentro de tu home (por ejemplo /home/tu_usuario/).

- Siempre verifica con pwd y ls después de crear/borrar algo.

- Cuidado al borrar: rm no tiene papelera de reciclaje; cuando borras, se va para siempre (salvo recuperación avanzada).

Comandos de la clase

1. pwd y ls (repaso como verificación)

- Significado: print working directory y “list”.

- Qué hace: mostrar dónde estás y qué hay ahí.

- Para qué sirve en esta clase: siempre antes y después de crear/borrar para confirmar que la operación funcionó.

- Ejemplo:

```bash
pwd
ls
```

2. mkdir

- Significado: make directory (crear directorio).

- Qué hace: crea un nuevo directorio en el lugar donde estás actualmente.

- Para qué sirve: organizar tu trabajo en carpetas antes de crear archivos dentro.

- Sintaxis:

```bash
mkdir NOMBRE_DIRECTORIO
```

- Ejemplo:

```bash
cd
pwd # /home/juan
ls # ver qué había antes
mkdir curso_linux
ls # ahora aparece curso_linux
ls -l curso_linux # detalles del directorio nuevo
```

3. mkdir -p

- Significado: mkdir con -p = parents (crear padres si no existen).

- Qué hace: crea un directorio y todos los directorios padre que no existan en la ruta.

- Para qué sirve: crear rutas completas de una vez (por ejemplo proyectos/clase3/ejemplos) sin tener que crear cada carpeta por separado.

- Ejemplo:

```bash
cd curso_linux
pwd # /home/juan/curso_linux
mkdir -p clase3/ejemplos/tareas
ls -la # ver la estructura creada
cd clase3/ejemplos/tareas/
pwd # /home/juan/curso_linux/clase3/ejemplos/tareas
```

4. touch

- Significado: touch (tocar, actualizar fecha).

- Qué hace: crea un archivo vacío o actualiza la fecha de modificación de un archivo existente.

- Para qué sirve: crear archivos de texto vacíos para notas, scripts, o simplemente para “marcar” una fecha.

- Sintaxis:

```bash
touch NOMBRE_ARCHIVO
```

- Ejemplo:

```bash
pwd # /home/juan/curso_linux/clase3/ejemplos/tareas
ls -l # vacío
touch notas.txt
ls -l # notas.txt con tamaño 0
```

5. rmdir

- Significado: remove directory (eliminar directorio).

- Qué hace: elimina un directorio vacío (sin archivos ni subdirectorios dentro).

- Para qué sirve: limpiar directorios que ya no necesitas y están vacíos.

- Sintaxis:

```bash
rmdir NOMBRE_DIRECTORIO
```

- Ejemplo:

```bash
cd ..
```

```bash
pwd # /home/juan/curso_linux/clase3/ejemplos
mkdir prueba_vacia
ls
rmdir prueba_vacia
ls # desapareció
```

- Importante: si el directorio tiene contenido, da error. No borra recursivamente.

6. nano

- Significado: nano (editor de texto minimalista para terminales).

- Qué hace: abre un editor de texto dentro de la terminal para crear o editar archivos.

- Para qué sirve: escribir contenido en archivos de texto directamente desde la terminal (notas, scripts simples, configuraciones).

- Sintaxis:

```bash
nano NOMBRE_ARCHIVO
```

- Cómo funciona:

  1.  Abre el archivo (si existe) o crea uno nuevo (si no existe).

  2.  Escribir normalmente como en cualquier editor de texto.

  3.  Guardar: Ctrl + O (O de “Output”), Enter para confirmar nombre.

  4.  Salir: Ctrl + X.

  5.  Al fondo siempre hay una barra con atajos (^O = Ctrl + O).

- Ejemplo:

```bash
cd tareas/
pwd
nano notas_clase3.txt
# dentro de nano:
# escribir: "Notas de Clase 3 - Creación de archivos"
# Ctrl + O, Enter (para guardar)
# Ctrl + X (para salir)
ls -l notas_clase3.txt # ahora tiene tamaño > 0
```

Comparación: touch vs nano

| Aspecto                 | touch                                                    | nano                                                      |
|-------------------------|----------------------------------------------------------|-----------------------------------------------------------|
| Significado             | touch (tocar, actualizar fecha)                          | nano (editor de texto)                                    |
| Qué hace                | Crea archivo vacío o actualiza fecha                     | Crea archivo y permite escribir contenido                 |
| Cuándo usar             | Cuando solo necesitas el archivo vacío o marcar fecha    | Cuando quieres escribir algo dentro del archivo           |
| Contenido resultante    | Archivo de tamaño 0 bytes                                | Archivo con tamaño \> 0 según lo que escribas             |
| Ejemplo de salida ls -l | -rw-r--r-- 1 usuario usuario \*\*0\*\* fecha archivo.txt | -rw-r--r-- 1 usuario usuario \*\*45\*\* fecha archivo.txt |
| Uso típico              | touch notas.txt (luego editas con nano)                  | nano notas.txt (crea y edita de una vez)                  |

Ejemplo práctico de comparación

```bash
cd curso_linux/clase3/ejemplos/
# Método 1: touch + nano
touch archivo_vacio.txt
ls -l archivo_vacio.txt # tamaño 0
nano archivo_vacio.txt # ahora escribes
ls -l archivo_vacio.txt # tamaño > 0
# Método 2: nano directo
nano archivo_con_contenido.txt
# escribes directamente
ls -l archivo_con_contenido.txt # tamaño > 0
```

Ejemplos clase 3.

Ejemplo 1 – Crear un directorio simple

```bash
cd # ir al home
pwd # /home/juan
ls # ver qué había antes
mkdir curso_linux
ls # ahora aparece curso_linux
ls -l curso_linux # detalles del directorio nuevo
```

Ejemplo 2 – Crear ruta completa con mkdir -p

```bash
cd curso_linux
pwd # /home/juan/curso_linux
mkdir -p clase3/ejemplos/tareas
ls -la # ver la estructura creada
cd clase3/ejemplos/tareas/
pwd # /home/juan/curso_linux/clase3/ejemplos/tareas
```

Ejemplo 3 – Crear archivo con touch

```bash
pwd # /home/juan/curso_linux/clase3/ejemplos/tareas
ls -l # vacío
touch notas.txt
ls -l # notas.txt con tamaño 0
```

Ejemplo 4 – Editar con nano

```bash
nano notas.txt
# escribir: "Mis notas de Clase 3"
# Ctrl+O, Enter, Ctrl+X
ls -l notas.txt # ahora tamaño > 0
```

Ejemplo 5 – Eliminar directorio vacío

```bash
cd .. # subir a ejemplos
pwd # /home/juan/curso_linux/clase3/ejemplos
mkdir directorio_para_borrar
ls # aparece
rmdir directorio_para_borrar
ls # desapareció
```

---

[← Clase 2](02-navegacion-con-rutas-y-cd.md) · [📚 Índice](../README.md) · [Clase 4 →](04-copiar-mover-y-eliminar.md)
