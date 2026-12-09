# Clase 15 · Compresión y empaquetado

[← Clase 14](14-transferencia-de-archivos.md) · [📚 Índice](../README.md) · [Clase 16 →](16-gestion-de-paquetes-apt.md)

---

### Objetivo de la clase

- Empaquetar carpetas en archivos con tar.

- Comprimir archivos con tar.gz, tar.bz2.

- Usar zip/\`unzip\*\* (formato Windows-compatible).

- Preparar para gestión de paquetes (apt).

Conceptos previos

Empaquetar: unir muchos archivos en 1 solo archivo (como ZIP de carpetas).
Comprimir: reducir tamaño de archivos (gzip, bzip2).
.tar: solo empaquetado (no comprimido).
.tar.gz: empaquetado + comprimido gzip.
.zip: formato estándar Windows/Mac/Linux.

Comandos de la clase

1. tar – Empaquetar y comprimir (Linux estándar)

Sintaxis:

```bash
tar [opciones] archivo.tar directorio/
```

Opciones clave:

| Opción     | Acción                        |
|------------|-------------------------------|
| -c         | Crear archivo tar             |
| -x         | Extraer (desempaquetar)       |
| -f         | Nombre del archivo            |
| -z         | Comprimir gzip (.tar.gz)      |
| -j         | Comprimir bzip2 (.tar.bz2)    |
| -v         | Verbose (mostrar progreso)    |
| -C carpeta | Extraer en carpeta específica |

CREAR:

```bash
tar -czvf backup.tar.gz -C ~ Documentos # gz comprimido
tar -cjvf backup.tar.bz2 -C ~ Documentos # bz2 (mejor compresión)
tar -cvf solo.tar -C ~ Documentos # Solo empaquetado
```

EXTRAER:

```bash
tar -xzvf backup.tar.gz # Descomprimir gz
tar -xjvf backup.tar.bz2 # Descomprimir bz2
tar -xvf solo.tar # Desempaquetar
tar -xzvf backup.tar.gz -C /tmp/ # Extraer en /tmp
```

2. zip / unzip – Formato universal

Sintaxis:

```bash
zip archivo.zip archivos/
unzip archivo.zip
```

Banderas:

| Comando  | Acción               |
|----------|----------------------|
| zip -r   | Recursivo (carpetas) |
| unzip -l | Listar contenido     |

Ejemplos:

```bash
zip -r proyecto.zip ~/proyecto/
ls -lh proyecto.zip
unzip proyecto.zip
unzip -l proyecto.zip # Ver contenido sin extraer
```

Ejemplos encadenados

Ejemplo 1: Empaquetar carpeta básica

```bash
mkdir ~/prueba-compresion
echo "archivo1" > ~/prueba-compresion/a.txt
echo "archivo2" > ~/prueba-compresion/b.txt
ls -lh ~/prueba-compresion/
# Tamaños originales
du -sh ~/prueba-compresion/
# Comprimir
tar -czvf prueba.tar.gz -C ~ prueba-compresion
ls -lh prueba.tar.gz
# Comprobar compresión ✓
```

Ejemplo 2: Diferentes formatos

```bash
# gz (rápido)
```

```bash
tar -czvf prueba-gz.tar.gz -C ~ prueba-compresion
ls -lh prueba-gz.tar.gz
# bz2 (mejor compresión, más lento)
tar -cjvf prueba-bz2.tar.bz2 -C ~ prueba-compresion
ls -lh prueba-bz2.tar.bz2
# zip (Windows)
(cd ~ && zip -r prueba.zip prueba-compresion)
ls -lh prueba.zip
```

Ejemplo 3: Extraer con control

```bash
# Extraer en lugar específico
```

```bash
mkdir ~/extraccion
tar -xzvf prueba-gz.tar.gz -C ~/extraccion/
ls ~/extraccion/prueba-compresion/
# Listar sin extraer
tar -tzvf prueba-gz.tar.gz | head
unzip -l prueba.zip
```

Ejemplo 4: Uso práctico – Backup

```bash
# Backup home (¡cuidado con tamaño!)
```

```bash
tar -czvf ~/backup-home-$(date +%Y%m%d).tar.gz -C ~ Documentos Escritorio
# Ver tamaño
ls -lh ~/backup-home-*.tar.gz
```

Ejemplo 5: Restaurar desde backup

```bash
# Supongamos que tienes backup viejo
```

```bash
mkdir ~/recuperacion
tar -xzvf ~/backup-home-20260117.tar.gz -C ~/recuperacion/
ls ~/recuperacion/
```

Comparación formatos

| Formato  | Comando crear | Comando extraer | Ventajas               |
|----------|---------------|-----------------|------------------------|
| .tar.gz  | tar -czvf     | tar -xzvf       | Linux estándar, rápido |
| .tar.bz2 | tar -cjvf     | tar -xjvf       | Mejor compresión       |
| .zip     | zip -r        | unzip           | Windows/Mac compatible |

Preguntas clase

1.  ¿tar -czvf qué hace cada letra?

2.  ¿Cuándo usar .gz vs .bz2?

3.  ¿Por qué zip es útil con Windows?

4.  ¿Qué hace -C /tmp/ en tar?

---

[← Clase 14](14-transferencia-de-archivos.md) · [📚 Índice](../README.md) · [Clase 16 →](16-gestion-de-paquetes-apt.md)
