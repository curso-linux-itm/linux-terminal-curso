# Clase 1 · Introducción y primeros comandos

[📚 Índice](../README.md) · [Clase 2 →](02-navegacion-con-rutas-y-cd.md)

---

### Objetivo general de la Clase 1

- Que el alumno entienda qué es la terminal y para qué sirve.

- Que pueda:

  - Abrir una terminal en su sistema.

  - Identificar con qué usuario está trabajando.

  - Saber en qué directorio se encuentra (ruta actual).

  - Listar qué hay en ese directorio (archivos y carpetas, incluyendo ocultos).

  - Limpiar la pantalla cuando lo necesite.

  - Ver información básica del sistema.

  - Consultar el historial de comandos ejecutados.

Todo sin crear ni borrar nada todavía; solo observación y lectura.

Introducción conceptual de la Clase 1

1.  ¿Qué es la terminal?

    - Es una ventana donde se escriben comandos en texto para darle órdenes directas al sistema operativo.

    - Muchas tareas de administración, desarrollo, hacking ético, etc., se hacen más rápido y con más control desde la terminal que con ventanas gráficas.

2.  ¿Qué es un “comando”?

    - Es una palabra (a veces con opciones y argumentos) que el sistema reconoce y ejecuta.

    - Ejemplos de lo que verán en el curso: ls para listar, cd para cambiar de carpeta, cp para copiar, etc.

3.Explicación de comandos

#### 1. whoami “¿Quién soy en este sistema?”

- Significado: “who am I” = “¿quién soy yo?”.

- Qué hace: muestra el nombre del usuario con el que estás actualmente autenticado en el sistema.

- Para qué sirve: para confirmar con qué cuenta estás trabajando (útil si hay varios usuarios o estás en un servidor remoto).

- Ejemplo:

```bash
whoami
# salida posible: juan
```

#### 2. pwd “¿Dónde estoy?”

- Significado: print working directory = “imprimir directorio de trabajo”.

- Qué hace: muestra la ruta completa (absoluta) del directorio en el que estás parado en este momento.

- Para qué sirve: para saber “dónde estás” dentro del sistema de archivos antes de ejecutar comandos que afecten a archivos o carpetas.

- Ejemplo:

```bash
pwd
# /home/juan
```

#### 3. ls, ls -l, ls -a “¿Qué hay aquí?”

- Significado: viene de “list” = “listar”.

- Qué hace:

  - ls: lista los nombres de archivos y directorios en el directorio actual.

  - ls -l: muestra una lista detallada (permisos, propietario, tamaño, fecha, nombre).

  - ls -a: incluye archivos ocultos (los que empiezan con punto, como .bashrc).

- Para qué sirve: ver qué hay en el directorio donde estás y con qué atributos.

- Ejemplos:

```bash
ls
ls -l
ls -a
ls -la # combinación de -l y -a
```

4. clear

- Significado: “clear” = “limpiar”.

- Qué hace: limpia la pantalla de la terminal, desplazando hacia arriba lo que ya se había mostrado.

- Para qué sirve: mantener la vista de la terminal ordenada cuando ya hay muchos comandos y salida.

- Ejemplo:

```bash
clear
```

#### 5. uname -a “¿Qué sistema estoy usando?”

- Significado: “unix name”; con -a = “all”.

- Qué hace: muestra información del sistema: nombre del kernel, versión, hostname, arquitectura, etc.

- Para qué sirve: saber qué sistema y kernel estás usando (útil para diagnósticos y cuando sigues tutoriales que dependen de versión/arquitectura).

- Ejemplo:

```bash
uname -a
# Linux maquina 6.8.0-xx-generic x86_64 ...
```

#### 6. history “¿Qué he hecho ya?”

- Significado: “history” = “historial”.

- Qué hace: muestra una lista numerada con los comandos ejecutados anteriormente en la sesión (y normalmente también de sesiones anteriores).

- Para qué sirve:

  - Recordar cómo hiciste algo.

  - Repetir comandos sin teclearlos de nuevo (flecha arriba o !n).

- Ejemplo:

```bash
history
```

Explicando los comandos

En esta primera sesión, sin pedir que creen rutas ni usen cd, puedes hacer que los estudiantes:

1.  Averigüen quiénes son en el sistema:

```bash
whoami
```

2.  Comprueben dónde están:

```bash
pwd
```

3.  Vean qué hay en ese lugar:

```bash
ls
ls -l
ls -a
```

4.  Limpien la pantalla:

```bash
clear
```

5.  Consulten información del sistema:

```bash
uname -a
```

6.  Vean qué comandos han usado:

```bash
history
```

---

[📚 Índice](../README.md) · [Clase 2 →](02-navegacion-con-rutas-y-cd.md)
