# Clase 5 · Búsqueda de archivos

[← Clase 4](04-copiar-mover-y-eliminar.md) · [📚 Índice](../README.md) · [Clase 6 →](06-filtros-de-texto.md)

---

### Objetivo de la clase

- Aprender a buscar archivos por nombre, tipo, tamaño, fecha usando find.

- Usar locate para búsquedas rápidas (base de datos preindexada).

- Combinar búsqueda con navegación (cd), verificación (pwd, ls) y manipulación (cp, mv).

- Entender la diferencia entre búsqueda recursiva (find) y rápida (locate).

- Usar opciones básicas de find: -name, -type, -size.

Conceptos previos (para explicar antes de los comandos)

- Ya sabes crear y mover archivos en tu estructura personal.

- Ahora aprenderás a encontrarlos cuando:

  - Olvidas dónde los guardaste.

  - Necesitas buscar archivos por patrón (.txt, .sh).

  - Quieres encontrar archivos grandes para limpiarlos.

- Dos enfoques:

  - find: búsqueda en tiempo real (lenta pero precisa).

  - locate: búsqueda rápida en base de datos pregenerada (puede no estar actualizada).

Comandos de la clase

1. pwd, ls, cd (repaso como contexto)

- Para qué sirve en esta clase: ubicarte antes de buscar y verificar resultados de búsqueda.

- Ejemplo:

```bash
cd curso_linux/clase3/
pwd
ls -la
```

2. find

- Significado: find (encontrar).

- Qué hace: busca archivos y directorios recursivamente en tiempo real según criterios.

- Para qué sirve: encontrar archivos cuando no recuerdas dónde están o por patrón específico.

- Sintaxis básica:

```bash
find DONDE BUSCAR CRITERIO
```

- DONDE BUSCAR: ruta de partida (. = directorio actual, / = todo el sistema).

- CRITERIO: -name, -type, -size, etc.

Criterios principales:

1.  -name "patrón": busca por nombre exacto.

```bash
find . -name "notas*.txt"
# encuentra notas.txt, notas_clase3.txt, etc.
```

2.  -iname "patrón": busca por nombre sin distinguir mayúsculas/minúsculas.

```bash
find . -iname "*.TXT"
# encuentra Notas.txt, NOTAS.TXT, etc.
```

3.  -type f: solo archivos regulares (no directorios).

```bash
find . -type f
```

4.  -type d: solo directorios.

```bash
find . -type d
```

5.  -size +10M: archivos mayores a 10MB.

```bash
find . -type f -size +10M
```

Ejemplos prácticos:

```bash
# Buscar todos los .txt en directorio actual y subdirectorios
```

```bash
find . -name "*.txt"
# Buscar archivos grandes (> 1MB)
find . -type f -size +1M
# Solo directorios que contengan "backup"
find . -type d -name "*backup*"
```

3. locate

- Significado: locate (ubicar).

- Qué hace: busca archivos usando una base de datos preindexada (mucho más rápido que find).

- Para qué sirve: búsquedas rápidas cuando no necesitas resultados 100% actualizados.

- Sintaxis:

```bash
locate NOMBRE_O_PATRON
```

- Ejemplo:

```bash
locate nano
# muestra todas las rutas donde está nano en el sistema
```

Diferencias clave find vs locate:

| Aspecto       | find                                  | locate                                 |
|---------------|---------------------------------------|----------------------------------------|
| Velocidad     | Lenta (busca en tiempo real)          | Muy rápida (usa base de datos)         |
| Actualización | Siempre actual                        | Necesita sudo updatedb para actualizar |
| Precisión     | Puede filtrar por tamaño, fecha, tipo | Solo por nombre                        |
| Uso típico    | Búsquedas precisas/complejas          | Búsquedas rápidas simples              |

Actualizar base de datos (solo si es necesario):

```bash
sudo updatedb
```

```bash
locate patrón
```

sudo updatedb actualiza la base de datos local de locate llamada mlocate.db.

locate "patrón" → devuelve TODAS las rutas de archivos que contengan ese texto en su nombre

Comparación práctica

```bash
# Preparar archivos de prueba
```

```bash
mkdir -p prueba_find/{docs,imagenes}
touch prueba_find/docs/notas.txt prueba_find/imagenes/foto.jpg
# find (tiempo real)
find prueba_find -name "*.txt"
# ./prueba_find/docs/notas.txt
find prueba_find -type f
# lista TODOS los archivos (aunque estén vacíos)
# locate (base de datos)
locate nano # instantáneo, pero puede no ver archivos nuevos
```

Ejemplos

Ejemplo 1 – Búsqueda básica con find

```bash
cd curso_linux/
pwd
# Crear algunos archivos para practicar
mkdir -p documentos/notas
touch documentos/notas/clase1.txt documentos/notas/clase2.txt
touch documentos/importante.txt
# Buscar .txt
find . -name "*.txt"
# ./documentos/notas/clase1.txt
# ./documentos/notas/clase2.txt
# ./documentos/importante.txt
```

Ejemplo 2 – Filtrar por tipo y tamaño

```bash
# Solo archivos (no directorios)
```

```bash
find . -type f
# Solo directorios
find . -type d
# Archivos grandes (si tienes alguno)
find . -type f -size +100k
```

Ejemplo 3 – Combinar con navegación

```bash
# Buscar y mover resultado
```

```bash
find . -name "clase*.txt"
# ./documentos/notas/clase1.txt
cp $(find . -name "clase1.txt") backup/
ls backup/
```

Ejemplo 4 – locate en acción

```bash
# Buscar dónde está nano en el sistema
```

```bash
locate nano
# Buscar configuraciones específicas
locate bashrc
```

---

[← Clase 4](04-copiar-mover-y-eliminar.md) · [📚 Índice](../README.md) · [Clase 6 →](06-filtros-de-texto.md)
