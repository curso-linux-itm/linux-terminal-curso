# Clase 2 · Navegación con rutas y cd

[← Clase 1](01-introduccion-y-primeros-comandos.md) · [📚 Índice](../README.md) · [Clase 3 →](03-crear-y-eliminar-directorios-y-archivos.md)

---

Clase 2 centrará todo en moverse por el sistema de archivos: entender árbol de directorios, rutas y usar cd apoyándose siempre en pwd y ls.

### Objetivo de la clase

- Entender qué es una ruta (absoluta y relativa) dentro del sistema de archivos.

- Conocer los directorios especiales /, ~, .., ..

- Usar cd para moverse entre directorios de forma segura, siempre verificando con pwd y ls lo que se está haciendo.

Conceptos previos

- Directorio: carpeta en el sistema de archivos.

- Árbol de directorios: estructura jerárquica que empieza en / (raíz).

- Ruta absoluta: empieza con / y muestra el camino completo (ej: /home/juan/Documentos).

- Ruta relativa: se interpreta desde el directorio actual y no empieza con / (ej: Documentos si ya estás en /home/juan).

Tipos de rutas

- Ruta absoluta: empieza en / y muestra el camino completo.

  - Ejemplo: /home/juan/Documentos.

- Ruta relativa: se interpreta “a partir del directorio actual” y no empieza con /.

  - Ejemplo, estando en /home/juan: Documentos o ./Documentos.

Directorios especiales

No son comandos, pero los usarán con cd.

- / (raiz)

  - Qué es: la raíz del sistema de archivos (el inicio del árbol).

  - Qué contiene: subdirectorios como bin, etc, home, var, etc.

  - Importancia: toda ruta absoluta comienza desde /.

  - Para qué sirve: todas las rutas absolutas parten de aquí; contiene directorios como home, etc, bin, etc.

  - Ejemplo (solo para ver):

> cd /
>
> ls

- ~ (home del usuario)

  - Qué es: un alias para el directorio personal del usuario actual (home).

  - Para qué sirve: volver rápidamente al “espacio de trabajo” del usuario (/home/usuario en la mayoría de distros).

  - Ejemplo:

> para el usuario juan, normalmente ~ equivale a /home/juan.
>
> cd ~ pwd \# /home/juan (por ejemplo)

- ..  (padre)

  - Qué es: “directorio padre” del directorio actual.

  - Uso: sirve para subir un nivel en el árbol.

  - Ejemplo:

> pwd
>
> \# /home/juan/Documentos
>
> cd ..
>
> pwd \# /home/juan

- . (actual)

  - Qué es: el directorio actual.

  - Uso: se usa más adelante en scripts y rutas relativas; por ahora, basta con saber que se refiere a “donde estás”.

Comandos principales de la clase

1. pwd (repaso)

- Significado: print working directory.

- Qué hace: muestra la ruta absoluta del directorio en el que estás.

- Uso típico en esta clase: comprobar si el movimiento con cd fue correcto.

- Ejemplo:

```bash
pwd
# /home/juan
```

2. ls (repaso básico)

- Significado: “list”.

- Qué hace: lista el contenido del directorio actual (o de una ruta que le des).

- Uso típico en esta clase:

  - Ver qué directorios hay antes de “entrar”.

  - Ver qué hay después de moverte.

- Ejemplos:

```bash
ls
ls / # lista el contenido de la raíz
ls ~ # lista el contenido del home del usuario
```

1.  cd (sin argumentos)

    - Qué hace: te lleva directamente a tu directorio personal (~).

    - Para qué sirve: volver “a casa” desde cualquier parte del sistema.

    - Ejemplo:

```bash
cd
pwd
# /home/juan
```

2.  cd ~

    - Qué hace: igual que cd solo, te lleva al home explícitamente.

    - Para qué sirve: misma idea, pero dejando claro que vas a ~.

    - Ejemplo:

```bash
cd ~
pwd
```

3.  cd /

    - Qué hace: te lleva a la raíz del sistema.

    - Para qué sirve: empezar una navegación desde el principio del árbol o inspeccionar /.

    - Ejemplo:

```bash
cd /
pwd
# /
ls
```

4.  cd ..

    - Qué hace: te mueve al directorio padre del directorio actual.

    - Para qué sirve: subir un nivel en la jerarquía (por ejemplo, de /home/juan/Documentos a /home/juan).

    - Ejemplo:

```bash
cd /home/juan/Documentos
pwd
# /home/juan/Documentos
```

```bash
cd ..
```

```bash
pwd
# /home/juan
```

5.  cd -

    - Qué hace: te lleva de vuelta al directorio en el que estabas justo antes (conmuta entre dos rutas).

    - Para qué sirve: moverse rápido entre dos ubicaciones que usas mucho (por ejemplo, / y ~).

    - Ejemplo:

```bash
cd /
pwd
# /
cd ~
pwd
# /home/juan
cd -
pwd
# vuelve a /
```

6.  cd con ruta relativa

    - Qué hace: cambia al directorio interpretando la ruta desde donde estás.

    - Para qué sirve: moverte dentro de tu área sin escribir la ruta completa.

    - Ejemplo (suponiendo que estás en /home/juan y existe Documentos):

```bash
pwd
# /home/juan
ls
# ... aparece Documentos ...
cd Documentos
pwd
# /home/juan/Documentos
```

7.  cd con ruta absoluta

    - Qué hace: cambia al directorio usando el camino completo desde /.

    - Para qué sirve: ir a una ruta concreta sin importar dónde estés actualmente.

    - Ejemplo:

```bash
cd /home/juan/Descargas
pwd
# /home/juan/Descargas
```

Ejemplos

Ejemplo 1 – De home a raíz y vuelta

```bash
cd # ir al home
pwd # ver ruta, debería ser algo como /home/usuario
ls # ver contenido
cd / # ir a la raíz
pwd # ahora debe mostrar solo /
ls # ver qué hay en la raíz
cd # volver al home rápidamente
pwd
```

Objetivo didáctico: que vean claramente la diferencia entre ~ y /.

Ejemplo 2 – Subir y bajar niveles con ..

Supongamos que existe Documentos en el home.

```bash
cd # home
pwd # /home/usuario
ls # comprobar que existe Documentos
cd Documentos
pwd # /home/usuario/Documentos
```

```bash
cd ..
```

```bash
pwd # /home/usuario
```

Objetivo: que vean cómo .. siempre significa “padre”, no un nombre concreto.

Ejemplo 3 – Rutas absolutas vs relativas

```bash
cd # home
pwd # /home/usuario
# Ir a Documentos con ruta relativa
cd Documentos
pwd # /home/usuario/Documentos
# Volver al home
cd
pwd # /home/usuario
# Ir a Documentos con ruta absoluta
cd /home/usuario/Documentos
pwd # /home/usuario/Documentos
```

Luego preguntar:

- ¿Qué comando funcionará en cualquier lugar del sistema? (la ruta absoluta).

- ¿Cuál es más corto cuando ya estás en /home/usuario? (la relativa).

Ejemplo 4 – Uso de cd - como “volver atrás”

```bash
cd /
pwd # /
cd
pwd # /home/usuario
cd -
pwd # vuelve a /
```

Objetivo: que entiendan que cd - recuerda la posición anterior.

TAREA 1: NAVEGACIÓN Y COMANDOS BÁSICOS

Instrucciones de entrega:

1.  Crea un documento de texto (Word, Google Docs, etc.).

2.  Para cada ejercicio, pega la captura de pantalla (screenshot) de tu terminal donde se vean los comandos y sus resultados.

3.  Debajo de cada captura, responde las preguntas solicitadas.

### Bloque A – Repaso + Movimiento básico

1\. Verificación de identidad y ubicación

- Ejecuta en tu terminal estos comandos en orden:

```bash
whoami
pwd
ls
```

- Evidencia: Pega la captura de pantalla con los resultados.

- Responde en el documento:

  - ¿Cuál es tu nombre de usuario?

  - ¿Cuál es la ruta actual que mostró pwd?

  - Aproximadamente, ¿cuántos elementos listó el comando ls?

2\. De la raíz al home

- Escribe y ejecuta:

```bash
cd /
pwd
ls
cd
pwd
```

- Evidencia: Pega la captura de pantalla.

- Responde en el documento:

  - ¿Qué ruta mostró pwd cuando estabas en la raíz?

  - ¿Qué ruta mostró pwd después de ejecutar cd (sin argumentos)?

3\. Exploración de /home

- Desde donde estés, ejecuta:

```bash
cd /
cd home
pwd
ls
```

- Evidencia: Pega la captura de pantalla.

- Responde en el documento:

  - ¿Cuántas carpetas ves dentro de /home?

  - ¿Aparece tu usuario ahí?

### Bloque B – Rutas Absolutas y Relativas

4\. Ruta Absoluta

- Usando la ruta exacta de tu usuario (la que viste en el ejercicio 1, ej: /home/juan), ejecuta:

```bash
cd /ruta/completa/de/tu/usuario
pwd
```

- Evidencia: Pega la captura donde se vea que escribiste la ruta completa.

- Responde en el documento: Escribe la ruta absoluta exacta que utilizaste.

5\. Ruta Relativa (Entrar a una carpeta)

- Asegúrate de estar en tu home (cd). Usa ls para ver tus carpetas (ej. Documentos, Descargas, Downloads).

- Entra a una de ellas usando solo su nombre:

```bash
cd NombreDeLaCarpeta
pwd
```

- Evidencia: Pega la captura de pantalla.

- Responde en el documento: ¿Cuál es la ruta completa que te muestra ahora el sistema?

6\. Subir de nivel (..)

- Estando dentro de la carpeta del ejercicio anterior, ejecuta:

```bash
pwd
```

```bash
cd ..
```

```bash
pwd
```

- Evidencia: Pega la captura de pantalla.

- Explica en el documento:

  - ¿Qué sucedió con la ruta al usar cd ..?

  - ¿Cuál era la ruta antes y cuál es ahora?

### Bloque C – Historial y "Volver atrás"

7\. El comando cd -

- Ejecuta esta secuencia paso a paso:

```bash
cd /
pwd
cd
pwd
cd -
pwd
```

- Evidencia: Pega la captura de pantalla.

- Responde en el documento: Escribe las 3 rutas que aparecieron. ¿A qué carpeta te regresó el comando cd -?

8\. Navegación segura

- Desde tu home, entra a una carpeta (ej. Descargas), verifica dónde estás, y sal de ella:

```bash
cd Descargas (o el nombre que tengas)
pwd
ls
```

```bash
cd ..
```

```bash
pwd
```

- Evidencia: Pega la captura de pantalla.

### Bloque D – Recorrido Personal

9\. Mini recorrido libre

- Inventa una secuencia de 6 comandos que incluya obligatoriamente al menos una vez:

  - cd /

  - cd (al home)

  - cd ..

  - cd -

  - Y verificaciones con pwd o ls.

- Ejecuta todo en la terminal.

- Evidencia: Toma un solo screenshot donde se vea toda la secuencia sin limpiar la pantalla y pégalo.

10\. Revisión con history

- Ejecuta el comando:

```bash
history
```

- Evidencia: Pega una captura de los últimos 10 comandos que te muestra el historial.

- Tabla de análisis: Debajo de la imagen, elige 5 comandos de esa lista y explica brevemente qué intentabas hacer en ese momento (Ejemplo: "Comando 45: cd .. -\> Quería salir de la carpeta Documentos").

---

[← Clase 1](01-introduccion-y-primeros-comandos.md) · [📚 Índice](../README.md) · [Clase 3 →](03-crear-y-eliminar-directorios-y-archivos.md)
