# Clase 7 · Pipes y redirecciones

[← Clase 6](06-filtros-de-texto.md) · [📚 Índice](../README.md) · [Clase 8 →](08-procesos-y-recursos.md)

---

### Objetivo de la clase

- Entender cómo conectar comandos con pipes (\|).

- Usar redirecciones para guardar salida en archivos (\>, \>\>) y manejar errores (2\>).

- Encadenar comandos ya vistos (grep, wc, sort, uniq, ls, find) para resolver tareas reales.

Conceptos previos

- Hasta ahora: ejecutar comandos uno por uno.

- A partir de hoy: hacer que la salida de un comando sea la entrada de otro.

- Pensar en “tuberías” de datos: los datos fluyen de izquierda a derecha a través de comandos.

1\. Pipes (\|)

¿Qué es \|?

- Es el pipe o “tubería”.

- Toma la salida de un comando (izquierda) y la pasa como entrada a otro (derecha).

Forma general

comando1 \| comando2

- comando1: produce texto (por ejemplo ls, grep, cat).

- comando2: consume texto (por ejemplo grep, wc, sort, uniq).

Ejemplos básicos

1.  Contar cuántos archivos hay en un directorio:

```bash
ls | wc -l
```

- ls → lista archivos.

- wc -l → cuenta cuántas líneas = cuántos archivos.

2.  Contar cuántas líneas contienen “ERROR”:

```bash
grep "ERROR" log_miapp.txt | wc -l
```

- grep → filtra líneas con ERROR.

- wc -l → las cuenta.

3.  Ordenar y quitar duplicados:

```bash
sort usuarios.txt | uniq
```

4.  Pipeline de 3 comandos:

```bash
grep "ERROR" log_miapp.txt | sort | uniq
```

- grep → filtra.

- sort → ordena.

- uniq → quita duplicados (consecutivos).

2\. Redirección de salida (\>, \>\>)

\> – Sobrescribir archivo

- Redirige la salida estándar (lo que normalmente verías en pantalla) a un archivo.

- Si el archivo existe, lo sobrescribe.

- Ejemplo:

```bash
ls > listado.txt
# No ves nada en pantalla, pero listado.txt contiene la salida de ls
cat listado.txt
```

\>\> – Agregar al final

- Igual que \>, pero agrega al final del archivo sin borrarlo.

- Ejemplo:

```bash
echo "Nueva línea" >> listado.txt
```

```bash
cat listado.txt # ahora incluye la nueva línea al final
```

Combinar pipes + \>

Ejemplo: guardar en un archivo SOLO los errores únicos ordenados:

```bash
grep "ERROR" log_miapp.txt | sort | uniq > errores_unicos.txt
cat errores_unicos.txt
```

3\. Redirección de errores (2\>)

En Linux, hay dos “canales” de salida importantes:

- 1 → salida estándar (stdout) – lo normal.

- 2 → salida de error (stderr) – mensajes de error.

2\> – mandar errores a archivo

Ejemplo: guardar solo los errores de find en un archivo:

```bash
find / -name "algo_que_no_existe" 2> errores_find.txt
```

- Los resultados (si hubiera) salen en pantalla.

- Los errores de permisos se guardan en errores_find.txt.

&\> – salida y errores juntos (opcional)

comando &\> salida_y_errores.txt

4\. Resumen de símbolos

| Símbolo | Nombre                 | Para qué sirve                     |
|---------|------------------------|------------------------------------|
| \`      | \`                     | Pipe                               |
| \>      | Redirección            | Sobrescribir archivo con la salida |
| \>\>    | Redirección append     | Añadir al final del archivo        |
| 2\>     | Redirección de errores | Enviar errores a archivo           |

5\. Ejemplos de Clase 7

Ejemplo 1 – Contar archivos .txt en un directorio

```bash
cd curso_linux/tarea_clase6/datos/
ls *.txt | wc -l
```

- Objetivo: saber cuántos .txt hay.

Ejemplo 2 – Guardar un reporte de errores

```bash
grep "ERROR" log_miapp.txt | sort | uniq > reporte_errores.txt
cat reporte_errores.txt
```

Ejemplo 3 – Buscar una palabra en varios archivos y contar

```bash
grep "ERROR" *.txt | wc -l
```

Ejemplo 4 – Manejar errores de find

```bash
cd /
find . -name "log_miapp.txt" > resultados_find.txt 2> errores_find.txt
```

- \> → guarda rutas encontradas.

- 2\> → guarda errores de permisos.

---

[← Clase 6](06-filtros-de-texto.md) · [📚 Índice](../README.md) · [Clase 8 →](08-procesos-y-recursos.md)
