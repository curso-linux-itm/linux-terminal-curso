# Clase 19 · Tareas programadas con cron

[← Clase 18](18-variables-y-alias.md) · [📚 Índice](../README.md) · [Clase 20 →](20-proyecto-final.md)

---

### Objetivos de la clase

Al final de esta clase el alumno podrá:

- Explicar qué es cron y cuándo usarlo.

- Usar crontab -e, crontab -l y saber qué hace cada uno.

- Entender la sintaxis de cron: minuto hora día-mes mes día-semana.

- Crear tareas simples (jobs) que escriben en archivos y ejecutan scripts.

- Aplicar buenas prácticas: rutas completas, permisos, redirecciones.

Frase para explicar:

“Un buen administrador no hace lo mismo todos los días a mano. Programa a Linux para que lo haga solo. Cron es el despertador de Linux.”

### Bloque 1 – ¿Qué es cron y cuándo se usa?

¿Qué es cron?

- Cron es un servicio que corre en segundo plano y revisa el reloj cada minuto.

- Cuando la hora actual coincide con una tarea programada, ejecuta el comando correspondiente.

Ejemplos reales de uso (menciónalos):

- Respaldos automáticos cada noche.

- Limpiar archivos temporales cada semana.

- Generar reportes diarios de disco y RAM.

- Reiniciar servicios problemáticos de madrugada.

- Ejecutar scripts pesados por la noche.

### Idea clave

Cron ejecuta cosas aunque tú no estés conectado ni tengas la terminal abierta.

### Bloque 2 – Comandos básicos de crontab

Aquí se ve la “agenda” de cada usuario.

1.crontab -e – Editar tu agenda

```bash
crontab -e
```

- Qué hace: Abre tu archivo personal de tareas programadas.

- La primera vez, preguntará qué editor usar (elige nano).

- Dentro de ese archivo, cada línea será una tarea programada (un “job”).

2.crontab -l – Listar tu agenda

```bash
crontab -l
```

- Qué hace: Muestra todas las tareas que ya tienes programadas, sin editarlas.

- Útil para revisar “qué cosas hace cron por mí en este usuario”.

3.crontab -r – Borrar tu agenda

```bash
crontab -r
```

- Qué hace: Borra TODO tu crontab de ese usuario.

- Peligroso: No pide confirmación, por eso se menciona pero no se usa en vivo.

### Bloque 3 – Sintaxis de cron, muy despacio

Cada tarea tiene esta forma:

```text
* * * * * comando
```

Se leen SIEMPRE en este orden:

<p align="center"><img src="../assets/images/image10.png" width="560" alt="Captura del material"></p>

¿Qué significa \*?

El asterisco significa “cualquier valor” o “siempre”:

- \* \* \* \* \* → cada minuto de cada hora de cada día.

- 0 \* \* \* \* → cuando el minuto es 0, o sea al inicio de cada hora.

- 0 3 \* \* \* → cuando minuto=0 y hora=3 → 3:00 AM todos los días.

Valores permitidos por campo

| Campo       | Rango típico | Ejemplo | Significa               |
|-------------|--------------|---------|-------------------------|
| Minuto      | 0–59         | 0       | minuto 0                |
| Hora        | 0–23         | 14      | 14:00 (2 PM)            |
| Día del mes | 1–31         | 1       | Día 1 de cada mes       |
| Mes         | 1–12         | 12      | Diciembre               |
| Día semana  | 0–7          | 1       | Lunes (0 y 7 = domingo) |

Otros símbolos útiles

- \*/5 → “cada 5 unidades” (minutos, horas, etc.).

  - Ejemplo: \*/5 \* \* \* \* = cada 5 minutos.

- 1,15 → lista de valores (por ejemplo minutos 1 y 15).

- 1-5 → rango (por ejemplo lunes a viernes en día de semana 1-5).

### Bloque 4 – Ejemplos simples muy explicados

Ejemplo 1: “Dejar huella” cada minuto

Objetivo: Ver que cron está vivo y ejecutando cosas.

1.  Abrir el crontab:

```bash
crontab -e
```

2.  Agregar al final:

```text
* * * * * echo "Cron estuvo aquí: $(date)" >> /tmp/huella_cron.txt
```

Explicación línea:

- \* \* \* \* \* → se ejecuta una vez cada minuto.

- echo "Cron estuvo aquí: \$(date)" → genera un texto con la fecha actual.

- \>\> /tmp/huella_cron.txt → agrega (no sobrescribe) esa línea al archivo /tmp/huella_cron.txt.

3.  Verificar después de 1–2 minutos:

```bash
cat /tmp/huella_cron.txt
```

- Deberían verse varias líneas con fechas distintas, una por cada minuto.

Ejemplo 2: Ver claramente el uso de \>\>

Cambia solo el comando, dejando el tiempo igual:

```text
* * * * * date >> /tmp/fechas.txt
```

Qué se hace aquí:

- date imprime la fecha y hora actuales.

- Cron lo ejecuta cada minuto.

- \>\> /tmp/fechas.txt guarda todas las fechas en ese archivo.

Ver después de 3–4 minutos:

```bash
cat /tmp/fechas.txt
```

Se verá una lista de fechas, creciendo con el tiempo.

Ejemplo 3: Ejecutar un script propio (muy importante)

Supongamos que ya existe ~/clase18-vars.sh.

1.  Revisar que el script sea ejecutable:

```bash
chmod +x ~/clase18-vars.sh
```

Qué hace:

- chmod +x agrega permiso de ejecución, para que Linux lo trate como programa.

2.  Probar el script a mano:

```bash
~/clase18-vars.sh
```

Debe funcionar sin errores ANTES de meterse a cron.

3.  Programar en cron (con ruta completa):

```bash
crontab -e
```

Agregar:

```text
* * * * * /home/usuario/clase18-vars.sh >> /tmp/reporte_vars.log 2>&1
```

Desglose:

- /home/usuario/clase18-vars.sh → ruta completa al script; cron no sabe qué es ~.

- \>\> /tmp/reporte_vars.log → manda la salida normal (stdout) al archivo de log.

- 2\>&1 → manda también los errores (stderr) al mismo archivo.

Después de unos minutos, ver el log:

```bash
tail /tmp/reporte_vars.log
```

Verás las salidas del script ejecutadas automáticamente.

### Bloque 5 – Horarios comunes listos para copiar

1.  Todos los días a las 8:00 AM

```text
0 8 * * * comando
```

Interpretación:

- Minuto 0 → justo al inicio de la hora.

- Hora 8 → a las 08:00.

- Día mes \* → cualquier día.

- Mes \* → cualquier mes.

- Día semana \* → cualquier día de la semana.

2.  Cada viernes a las 18:30

```text
30 18 * * 5 comando
```

- Minuto 30 → minuto 30.

- Hora 18 → 18:00 (6 PM).

- Día mes \* → cualquier día.

- Mes \* → cualquier mes.

- Día semana 5 → viernes.

3.  Cada 5 minutos

```text
*/5 * * * * comando
```

- \*/5 en el campo minuto = minuto 0,5,10,15,20… hasta 55.

4.  Solo los domingos a las 10:00

```text
0 10 * * 0 comando
```

- Día semana 0 o 7 = domingo, según implementación.

### Bloque 6 – Buenas prácticas (explicadas)

1\. Usar rutas completas

Mal (no lo hagas):

```text
* * * * * ./script.sh
```

```text
* * * * * ~/script.sh
```

- Cron no sabe en qué directorio estás (no hay “directorio actual” igual al tuyo).

- El símbolo ~ puede no expandirse igual que en tu shell interactiva.

Bien (recomendado):

```text
* * * * * /home/usuario/script.sh
```

2\. Redirigir salida y errores

```text
* * * * * /home/usuario/script.sh >> /tmp/cron.log 2>&1
```

- \>\> /tmp/cron.log → guarda la salida normal al archivo cron.log.

- 2\>&1 → manda los errores al mismo archivo, así todo queda en un solo log.

3\. Cron NO usa tu terminal

Cuando cron ejecuta algo:

- No tiene tu alias (ll, actualizar, etc.).

- No tiene todas tus variables personalizadas.

- Su variable PATH suele ser muy corta (/usr/bin:/bin).

Por eso:

- Usa comandos por ruta completa si es necesario (ej. /usr/bin/python3).

- O define PATH al inicio de tu crontab:

```bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

```text
*/5 * * * * /home/usuario/script.sh
```

### Bloque 7 – Práctica

Paso 1 – Crear archivo de prueba

```bash
echo "Inicio cron" > /tmp/practica_cron.txt
```

- Crea el archivo /tmp/practica_cron.txt con una línea inicial.

Paso 2 – Programar date cada minuto

```bash
crontab -e
```

Agregar:

```text
* * * * * date >> /tmp/practica_cron.txt
```

- Cada minuto, cron ejecutará date y agregará la fecha al archivo.

Paso 3 – Verificar después de 2–3 minutos

```bash
cat /tmp/practica_cron.txt
```

Se verá algo como:

Inicio cron

Mon Jan 19 07:40:01 CST 2026

Mon Jan 19 07:41:01 CST 2026

Mon Jan 19 07:42:01 CST 2026

Se puede usar también:

```bash
tail -f /tmp/practica_cron.txt
```

- tail -f permite ver en tiempo real cómo se agregan nuevas líneas

---

[← Clase 18](18-variables-y-alias.md) · [📚 Índice](../README.md) · [Clase 20 →](20-proyecto-final.md)
