# Clase 16 · Gestión de paquetes (apt)

[← Clase 15](15-compresion-y-empaquetado.md) · [📚 Índice](../README.md) · [Clase 17 →](17-scripts-basicos.md)

---

### Objetivo de la clase

- Actualizar lista de paquetes disponibles (apt update).

- Instalar software nuevo (apt install).

- Actualizar sistema completo (apt upgrade).

- Buscar paquetes (apt search).

- Limpiar caché innecesario (apt autoremove).

Conceptos previos

Repositorio: "tienda online" de software para Ubuntu (servidores oficiales Canonical).
Paquete .deb: archivo instalable de Ubuntu (ej. htop_3.2.1-1_amd64.deb).
Dependencias: paquetes que necesita otro paquete para funcionar.
apt: herramienta moderna que reemplaza apt-get (más fácil).

Comandos de la clase

1. apt update – Actualizar lista paquetes

Qué hace: descarga lista actualizada de paquetes disponibles desde repositorios.

```bash
sudo apt update
```

Siempre antes de instalar/actualizar.

2. apt upgrade – Actualizar sistema

Qué hace: instala versiones nuevas de paquetes ya instalados.

```bash
sudo apt upgrade
```

Opciones:

```bash
sudo apt upgrade -y # Automático (sin preguntar)
```

3. apt install – Instalar software

Qué hace: descarga + instala paquete + todas sus dependencias.

```bash
sudo apt install nombre-paquete
```

Tabla comandos clave

<table>
<colgroup>
<col style="width: 27%" />
<col style="width: 43%" />
<col style="width: 29%" />
</colgroup>
<thead>
<tr class="header">
<th><blockquote>
<p>Comando</p>
</blockquote></th>
<th><blockquote>
<p>Función</p>
</blockquote></th>
<th><blockquote>
<p>Ejemplo</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>apt update</p>
</blockquote></td>
<td><blockquote>
<p>Actualiza lista paquetes <a href="https://blog.packagecloud.io/you-need-apt-get-update-and-apt-get-upgrade/">packagecloud</a></p>
</blockquote></td>
<td><blockquote>
<p>sudo apt update</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>apt upgrade</p>
</blockquote></td>
<td><blockquote>
<p>Instala actualizaciones <a href="https://itsfoss.com/apt-update-vs-upgrade/">itsfoss</a></p>
</blockquote></td>
<td><blockquote>
<p>sudo apt upgrade -y</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>apt autoremove</p>
</blockquote></td>
<td><blockquote>
<p>Elimina dependencias huérfanas <a href="https://stackoverflow.com/questions/68635646/what-are-the-differences-between-apt-clean-remove-purge-etc-commands">stackoverflow</a></p>
</blockquote></td>
<td><blockquote>
<p>sudo apt autoremove</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>apt autoclean</p>
</blockquote></td>
<td><blockquote>
<p>Limpia caché obsoleto <a href="https://techpiezo.com/linux/difference-between-apt-clean-apt-autoclean-in-ubuntu/">techpiezo</a></p>
</blockquote></td>
<td><blockquote>
<p>sudo apt autoclean</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>apt clean</p>
</blockquote></td>
<td><blockquote>
<p>Borra todo caché <a href="https://stackoverflow.com/questions/68635646/what-are-the-differences-between-apt-clean-remove-purge-etc-commands">stackoverflow</a></p>
</blockquote></td>
<td><blockquote>
<p>sudo apt clean</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>df -h</p>
</blockquote></td>
<td><blockquote>
<p>Uso disco humano <a href="https://forums.opensuse.org/t/hidden-files-df-command-shows-much-more-disk-usage-than-du-command/57436">opensuse</a></p>
</blockquote></td>
<td><blockquote>
<p>df -h /</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>neofetch</p>
</blockquote></td>
<td><blockquote>
<p>Info sistema visual itsfoss+1</p>
</blockquote></td>
<td><blockquote>
<p>neofetch</p>
</blockquote></td>
</tr>
</tbody>
</table>

Ejemplos:

```bash
sudo apt install htop tree jq
sudo apt install nginx
sudo apt install curl wget # Si faltan (raro)
```

4. apt search – Buscar paquetes

Qué hace: busca paquetes por nombre/descripción.

```bash
apt search nombre
apt search "texto descriptivo"
```

Ejemplos:

```bash
apt search htop
apt search "editor de texto"
apt search vim
```

5. apt autoremove y apt autoclean – Limpiar

Qué hace: elimina paquetes innecesarios y limpia caché.

```bash
sudo apt autoremove # Paquetes huérfanos
sudo apt autoclean # Archivos .deb viejos
sudo apt clean # TODO el caché
```

Ejemplos

Ejemplo 1: Flujo completo actualización

```bash
sudo apt update
sudo apt list --upgradable | head -5 # Qué se puede actualizar
sudo apt upgrade
```

Ejemplo 2: Instalar software nuevo

```bash
# Buscar
```

```bash
apt search htop
# Instalar
sudo apt install htop tree
# Verificar
htop --version
tree ~/
```

Ejemplo 3: Buscar + instalar editor

```bash
apt search "editor"
sudo apt install vim nano
```

vim --version

Ejemplo 4: Limpiar sistema

```bash
sudo apt autoremove
sudo apt autoclean
df -h /var/cache/apt # Ver espacio liberado
```

Ejemplo 5: Instalación servidor web

```bash
sudo apt update
sudo apt install nginx
sudo systemctl status nginx
curl localhost # Verifica funciona
```

Orden LÓGICO siempre:

1\. sudo apt update \# Lista fresca

2\. sudo apt upgrade \# Actualiza actual

3\. sudo apt install paquete \# Instala nuevo

4\. sudo apt autoremove \# Limpia basura

Comandos adicionales útiles:

```bash
apt list --installed | grep nombre # Ver si ya está instalado
apt show paquete # Info detallada paquete
sudo apt remove paquete # Desinstalar (sin config)
sudo apt purge paquete # Desinstalar TODO
```

Preguntas clase

1.  ¿Por qué apt update ANTES de upgrade?

> explicacion
>
> ❌ SIN update primero:
>
> \$ sudo apt upgrade
>
> "0 actualizaciones disponibles"
>
> ¿Por qué? → Lista DESACTUALIZADA (del mes pasado)
>
> ✅ CON update primero:
>
> \$ sudo apt update \# Lista NUEVA
>
> \$ sudo apt upgrade \# Ahora SÍ sabe qué instalar
>
> Lo que pasa técnicamente:
>
> APT funciona con 2 archivos clave:
>
> /etc/apt/sources.list ← Dónde buscar paquetes
>
> /var/lib/apt/lists/ ← LISTA DESCARGADA de paquetes
>
> 1\. apt update:
>
> \- Descarga /var/lib/apt/lists/ ← NUEVA (5 min)
>
> \- Lista: firefox 121.0, htop 3.2.2...
>
> 2\. apt upgrade:
>
> \- LEE /var/lib/apt/lists/ ← Lista RECIÉN bajada
>
> \- Compara tu sistema vs lista nueva
>
> \- Descarga + instala
>
> Prueba en vivo (demostración):
>
> \# Lista VIEJA → 0 upgrades
>
> sudo apt upgrade
>
> \# Lista NUEVA → 127 upgrades
>
> sudo apt update
>
> \# Ahora SÍ instala
>
> sudo apt upgrade
>
> Regla de oro (1 línea):
>
> \*\*SIEMPRE\*\*: update → upgrade
>
> \*\*NUNCA\*\*: upgrade sin update previo
>
> Es como revisar el menú ANTES de pedir comida. ¡Sin menú actualizado, el mesero no sabe qué ofrecerte!

2.  ¿apt install instala dependencias automáticamente?

> "Sí, apt es INTELIGENTE"
>
> Cuando instalas un programa, apt dice:
>
> "htop necesita: ncurses + libxyz + fontconfig"
>
> → Los instala AUTOMÁTICAMENTE
>
> Sin apt → tendrías que buscar/instalar 10 paquetes manualmente
>
> Ejemplo real:
>
> sudo apt install htop
>
> \# Salida:
>
> \# Leyendo lista paquetes... Hecho
>
> \# htop (3.2.1) + 8 dependencias automáticas ✓
>
> Comparación:
>
> ❌ Windows: "Falta DLL" → buscar manual
>
> ✅ Ubuntu: apt resuelve TODO automáticamente

3.  ¿Qué hace apt autoremove?

> "apt autoremove = recolector de basura inteligente"
>
> 1\. Instalas Firefox → instala librerías (libxyz, libabc)
>
> 2\. Desinstalas Firefox → librerías quedan "abandonadas"
>
> 3\. apt autoremove → "Estas librerías ya no las usa nadie → BORRAR"
>
> Resultado: libera GB de espacio
>
> Ejemplo paso a paso:
>
> sudo apt install some-package \# Instala + 5 dependencias
>
> sudo apt remove some-package \# Quita programa, dependencias quedan
>
> sudo apt autoremove \# Elimina 5 dependencias huérfanas ✓
>
> ¡Siempre hazlo después de desinstalar!

4.  ¿apt search vim encuentra nano también?

> ❌ NO → apt search es LITERAL
>
> apt search vim → busca "vim" en:
>
> \- Nombre paquete
>
> \- Descripción paquete
>
> nano NO contiene "vim" → NO aparece
>
> Demostración:
>
> apt search vim \# vim, gvim, neovim (3 resultados)
>
> apt search nano \# nano, nano-syntax (2 resultados)
>
> apt search "editor" \# vim, nano, emacs, gedit (50+ resultados)
>
> apt search "texto" \# nano, vim, gedit (editor de texto)
>
> Truco para encontrar editores:
>
> apt search "editor de texto"
>
> apt search "text editor"
>
> Lección: Usa palabras clave descriptivas, no esperes sinónimos automáticos.

> TAREA 8: GESTIÓN DE PAQUETES Y LIMPIEZA (Clases 15-16)
>
> Instrucciones de entrega:

1.  Genera un documento (Word/PDF) llamado Tarea8_TuNombre.pdf.

2.  Ejecuta TODOS los comandos en tu terminal.

3.  Incluye las capturas de pantalla solicitadas.

4.  Responde las preguntas de texto debajo de cada imagen.

> EJERCICIO 1: Actualización del Sistema (apt update)
>
> 1\. Actualizar lista de repositorios

- Primero, descargamos la lista más reciente de paquetes disponibles:

> sudo apt update

- Captura 1: Toma la foto donde se vea que el proceso terminó (generalmente dice "Done" o "Hecho").

- Responde en el documento: Mira la última línea de la salida. ¿Te dice cuántos paquetes se pueden actualizar (upgradable)?

> 2\. Aplicar actualizaciones

- Ahora instalamos las nuevas versiones:

> sudo apt upgrade -y

- Captura 2: Toma la foto del proceso o del final cuando termine.

> EJERCICIO 2: Información del Sistema (neofetch)
>
> 3\. Instalar y usar Neofetch

- Vamos a instalar una herramienta visual para ver la info del sistema:

> \# 1. Instalamos el paquete
>
> sudo apt install neofetch -y
>
> \# 2. Ejecutamos la herramienta
>
> neofetch

- Captura 3: ¡Esta es la foto obligatoria del curso! Captura el logo de Linux y las especificaciones que aparecen a la derecha.

- Responde en el documento: Según neofetch, ¿qué versión del Kernel estás usando?

> EJERCICIO 3: Limpieza de Paquetes (autoremove)
>
> 4\. Verificar espacio antes

- Mira cuánto espacio tienes usado en el disco raíz (/):

> df -h /

- Captura 4: Resultado del espacio antes de limpiar.

> 5\. Limpieza automática

- Eliminamos dependencias que ya no sirven y paquetes huérfanos:

> sudo apt autoremove -y
>
> sudo apt autoclean

- Captura 5: Captura del proceso de limpieza.

> 6\. Verificar espacio después

- Veamos si recuperamos algo de espacio:

> df -h /

- Captura 6: Resultado final del espacio.

- Responde en el documento: Compara la Captura 4 y la 6. ¿Disminuyó el porcentaje de uso (Use%) o aumentó el espacio disponible (Avail)?

> EJERCICIO 4: Limpieza de Caché (apt clean)
>
> 7\. Verificar el peso de la caché

- Cada vez que instalas algo, APT guarda el archivo .deb en una carpeta. Vamos a ver cuánto pesan esos archivos temporales:

> sudo du -sh /var/cache/apt/archives/
>
> Captura 7: El tamaño de la carpeta antes de limpiar.
>
> 8\. Borrado profundo

- Vaciamos esa carpeta de caché:

> sudo apt clean
>
> Ahora verificamos de nuevo el tamaño:
>
> sudo du -sh /var/cache/apt/archives/

- Captura 8: El tamaño de la carpeta después de limpiar (debería ser muy pequeño).

- Responde en el documento: ¿Cuánto espacio recuperaste en este paso? (Resta el tamaño inicial menos el final).

>

### Bloque 5: Automatización

---

[← Clase 15](15-compresion-y-empaquetado.md) · [📚 Índice](../README.md) · [Clase 17 →](17-scripts-basicos.md)
