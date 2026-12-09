# Clase 11 · Permisos de archivos

[← Clase 10](10-usuarios-grupos-y-privilegios.md) · [📚 Índice](../README.md) · [Clase 12 →](12-servicios-con-systemctl.md)

---

### Objetivo de la clase

- Entender notación de permisos (ls -l: drwxr-xr-x).

- Cambiar permisos con chmod (números y símbolos).

- Cambiar propietario con chown.

- Verificar y diagnosticar problemas de permisos.

Conceptos previos

Permisos: quién puede leer/ejecutar/escribir cada archivo.
Propietario: usuario dueño del archivo.
Grupo: grupo asociado al archivo.
Otros: todos los demás usuarios que no son dueño ni están en el grupo.
Tipos: archivo normal (-), directorio (d), enlace (l).

Comandos de la clase

1. ls -l – Ver permisos y dueños

1.1 ¿Qué es ls -l?

- ls = lista archivos.

- -l = lista con información completa: tipo, permisos, dueño, grupo, tamaño, fecha, nombre.

- Traducción mental: "Muéstrame quién es el dueño, qué permisos tiene y cuánto pesa cada cosa".

Banderas útiles:

<p align="center"><img src="../assets/images/image1.png" width="560" alt="Captura del material"></p>

Ejemplo en tu terminal:

```bash
ls -l
```

Salida típica:

```bash
-rw-r--r-- 1 martin martin 1200 archivo.txt
drwxr-xr-x 2 martin martin 4096 carpeta
```

1.2 Leer la primera columna: tipo + permisos

Primera columna de cada línea:

```bash
-rw-r--r-- archivo.txt
drwxr-xr-x carpeta
```

Se divide así:

Carácter 1 = TIPO:

<p align="center"><img src="../assets/images/image2.png" width="560" alt="Captura del material"></p>

Caracteres 2 a 10 = PERMISOS (9 letras):
Se agrupan de 3 en 3:

- 1er grupo: dueño (propietario).

- 2º grupo: grupo.

- 3er grupo: otros (todos los demás usuarios).

Estructura:

\[TIPO\] \[DUEÑO\] \[GRUPO\] \[OTROS\]

<p align="center"><img src="../assets/images/image3.png" width="560" alt="Captura del material"></p>

1.3 Significado de r, w, x, -

<p align="center"><img src="../assets/images/image4.png" width="560" alt="Captura del material"></p>

1.4 Ejemplo 1: Archivo

```bash
ls -l
-rw-r--r-- 1 martin alumnos 120 archivo.txt
```

Desglose:

<p align="center"><img src="../assets/images/image5.png" width="560" alt="Captura del material"></p>

 Traducción humana: "Solo Martín puede modificar el archivo; los demás solo pueden verlo."

1.5 Ejemplo 2: Carpeta

```bash
drwxr-x--- 2 martin alumnos 4096 carpeta
```

Desglose:

<p align="center"><img src="../assets/images/image6.png" width="560" alt="Captura del material"></p>

 En carpetas: x = puedes entrar, w = puedes crear/borrar, r = ver archivos.

1.6 ¿Quiénes son "otros"?

"Otros" = TODOS los usuarios que NO son:

- ❌ el dueño del archivo

- ❌ ni pertenecen al grupo del archivo

Ejemplo real:

```bash
ls -l /etc/passwd
-rw-r--r-- 1 root root ...
```

- Dueño: root.

- Grupo: root.

- TÚ: normalmente no eres root → eres "otros".

- Por eso: puedes leerlo pero no editarlo.

Regla de oro: Linux siempre pregunta en este orden:

1.  ¿Eres el dueño? → usa permisos del dueño.

2.  ¿Estás en el grupo? → usa permisos del grupo.

3.  Si no → eres otros.

1.7 Regla mental rápida

Siempre lee la primera columna como:

\[TIPO\] \[PERMISOS DUEÑO\] \[PERMISOS GRUPO\] \[PERMISOS OTROS\]

Ejemplos:

<p align="center"><img src="../assets/images/image7.png" width="560" alt="Captura del material"></p>

2. chmod – CAMBIAR permisos

Qué hace: modifica permisos rwx de dueño/grupo/otros.

2 FORMAS de usarlo:

2.1 Método NÚMEROS (755, 644)

<p align="center"><img src="../assets/images/image8.png" width="560" alt="Captura del material"></p>

Cada permiso tiene un valor:

<p align="center"><img src="../assets/images/image9.png" width="560" alt="Captura del material"></p>

SUMAR para combinar:

| Número | Permisos | Cálculo |
|--------|----------|---------|
| 7      | rwx      | 4+2+1   |
| 6      | rw-      | 4+2     |
| 5      | r-x      | 4+1     |
| 4      | r--      | 4       |
| 3      | -wx      | 2+1     |
| 2      | -w-      | 2       |
| 1      | --x      | 1       |
| 0      | ---      | 0       |

Combinaciones COMUNES:

| Número | Resultado | Uso típico                |
|--------|-----------|---------------------------|
| 755    | rwxr-xr-x | Scripts, carpetas         |
| 644    | rw-r--r-- | Archivos texto            |
| 700    | rwx------ | Secreto (solo dueño)      |
| 777    | rwxrwxrwx | ⚠️ PELIGROSO (todos todo) |

Ejemplos:

```bash
chmod 755 mi-script.sh # Dueño rwx, otros rx
chmod 644 documento.txt # Dueño rw, otros solo leen
chmod 700 secreto # SOLO dueño ve/ejecuta
chmod 777 publico # ⚠️ PELIGROSO: todos rwx
```

Cada dígito define SUS rwx

- Primer dígito → permisos del dueño

- Segundo dígito → permisos del grupo

- Tercer dígito → permisos de otros

2.2 Método SÍMBOLOS (fácil recordar)

Quién:

- u = user (dueño/propietario)

- g = group (grupo)

- o= other (otros)

- a = all (todos)

Acción:

- \+ = AGREGAR permiso

- \- = QUITAR permiso

- = = PONER exactamente

Permiso:

- r = leer

- w = escribir

- x = ejecutar

Ejemplos:

```bash
chmod u+x script.sh # Dueño PUEDE ejecutar
chmod go-w archivo.txt # Grupo/otros NO escriben
chmod a+r publico.txt # TODOS pueden leer
chmod u=rwx,go=rx carpeta # Dueño rwx, grupo/otros rx
```

Equivalencias:

| Símbolos        | = Números |
|-----------------|-----------|
| chmod u+x,go+rx | chmod 755 |
| chmod a=r       | chmod 444 |
| chmod u=rwx,go= | chmod 700 |

3. chown – Cambiar propietario/grupo

  Para cambiar el dueño siempre necesitas sudo (un usuario normal no puede regalar sus archivos).
Si eres el dueño, puedes cambiar el grupo sin sudo, pero solo a un grupo al que tú pertenezcas.

En Linux cada archivo tiene:

- un dueño (usuario)

- un grupo

chown sirve para cambiar uno, el otro o ambos.

Banderas:

| Bandera     | Efecto                             |
|-------------|------------------------------------|
| Sin bandera | Básico                             |
| -R          | Recursivo (carpetas y todo dentro) |

Regla para ver la sintaxis:

dueño : grupo

ejemplo:

```bash
ls -l
-rw-r--r-- 1 martin alumnos archivo.txt
```

Donde:

- martin es el dueño

- alumnos es el grupo

Sintaxis

1\. chown usuario archivo

```bash
chown usuario archivo
```

- Cambia SOLO el dueño

- El grupo se queda igual

Ejemplo

```bash
ls -l archivo.txt
-rw-r--r-- 1 root root archivo.txt
sudo chown martin archivo.txt
```

Resultado:

```bash
-rw-r--r-- 1 martin root archivo.txt
```

- Cambió dueño

- Grupo sigue siendo root

2\. chown usuario:grupo archivo

```bash
chown usuario:grupo archivo
```

- Cambia dueño Y grupo al mismo tiempo

Ejemplo

```bash
sudo chown martin:alumnos archivo.txt
```

Resultado:

```bash
-rw-r--r-- 1 martin alumnos archivo.txt
```

- Dueño cambiado

- Grupo cambiado

3\. chown :grupo archivo

```bash
chown :grupo archivo
```

- Solo cambia el grupo

- El dueño NO cambia

Ejemplo

```bash
ls -l archivo.txt
-rw-r--r-- 1 martin root archivo.txt
sudo chown :alumnos archivo.txt
```

Resultado:

```bash
-rw-r--r-- 1 martin alumnos archivo.txt
```

- Grupo cambiado

- Dueño igual

El “: “ al principio significa:

“no toques el dueño”

4\. chown -R usuario:grupo carpeta/

```bash
chown -R usuario:grupo carpeta/
```

- -R = recursivo

Cambia dueño y grupo:

- a la carpeta

- a TODO lo que esté dentro

Ejemplo real

```bash
sudo chown -R www-data:www-data /var/www/
```

Resultado:

- carpetas

- archivos

- subcarpetas
  TODO queda con ese dueño y grupo

EJEMPLOS

Ejemplo 1: Ver y entender permisos

```bash
ls -la ~
```

¿Qué hace?

- ~ = tu home (tu carpeta personal)

- -l = vista detallada

- -a = incluye archivos ocultos

Te muestra todo lo que es tuyo, con permisos.

```bash
ls -l /etc/passwd
```

Salida típica:

```bash
-rw-r--r-- 1 root root 2500 /etc/passwd
```

Léelo así:

- \- → archivo

- rw- → dueño (root) puede leer y escribir

- r-- → grupo solo leer

- r-- → otros solo leer

❓Preguntar y dar retroalimentación:

¿TÚ puedes escribir /etc/passwd?

NO
Porque:

- tú eres “otros”

- otros = r-- (solo leer)

Por eso:

```bash
nano /etc/passwd
```

Permission denied

Ejemplo 2: Hacer un script ejecutable

```bash
echo 'echo "¡Funciona!"' > prueba.sh
```

Crea un archivo llamado prueba.sh

```bash
ls -l prueba.sh
-rw-r--r-- prueba.sh
```

Traducción:

- archivo

- dueño: leer y escribir

- nadie tiene permiso de ejecutar

```bash
chmod u+x prueba.sh
```

Le agregas x solo al dueño

```bash
ls -l prueba.sh
-rwxr--r-- prueba.sh
```

Ahora:

- dueño → rwx

- grupo → r--

- otros → r--

```bash
./prueba.sh
```

Funciona porque:

- el archivo es ejecutable

- tú eres el dueño

Ejemplo 3: Diagnosticar "Permission denied"

```bash
ls /root
```

Permission denied

```bash
ls -la /root
drwx------ root root
```

Traducción HUMANA:

- d → carpeta

- rwx → root puede todo

- --- → grupo nada

- --- → otros nada

Tú eres “otros”
No puedes entrar

```bash
sudo ls /root
```

Ahora sí, porque actúas como root

Ejemplo 4: chmod símbolos vs números

```bash
touch prueba
chmod u+x,go+r prueba
```

Esto significa:

- u+x → dueño puede ejecutar

- g+r → grupo puede leer

- o+r → otros pueden leer

```bash
ls -l prueba
-rwxr--r--
chmod 755 prueba
ls -l prueba
-rwxr-xr-x
```

NO es lo mismo, ojo

- símbolos: rwx r-- r--

- números: rwx r-x r-x

Enseña que los números son más rápidos, pero hay que saber qué hacen.

Ejemplo 5: chown práctico

```bash
sudo touch /tmp/archivo-root
```

Root crea el archivo

```bash
ls -l /tmp/archivo-root
-rw-r--r-- root root
sudo chown $USER /tmp/archivo-root
```

Cambia solo el dueño

tuuser root

```bash
sudo chown $USER:$USER /tmp/archivo-root
```

Cambia dueño y grupo

tuuser tuuser

Ejemplo 6: Diagnóstico COMBINADO

```bash
echo "=== PERMISOS /etc ==="
ls -lh /etc | head -5
```

Ves archivos:

- de root

- con permisos restringidos

- tamaño legible

```bash
echo "=== TU HOME ==="
ls -la ~ | head -5
```

Ves:

- tus archivos

- tú eres dueño

- más permisos

```bash
echo "=== PRUEBA SCRIPT ==="
echo 'echo "Hola"' > test.sh
chmod 755 test.sh
./test.sh
```

Flujo completo:

1.  Crear archivo

2.  Dar permisos

Ejemplo 6: Diagnóstico COMBINADO

```bash
echo "=== PERMISOS /etc ==="
ls -lh /etc | head -5
```

Ves archivos:

- de root

- con permisos restringidos

- tamaño legible

```bash
echo "=== TU HOME ==="
ls -la ~ | head -5
```

Ves:

- tus archivos

- tú eres dueño

- más permisos

```bash
echo "=== PRUEBA SCRIPT ==="
echo 'echo "Hola"' > test.sh
chmod 755 test.sh
./test.sh
```

Flujo completo:

1.  Crear archivo

2.  Dar permisos

3.  Ejecutar

---

[← Clase 10](10-usuarios-grupos-y-privilegios.md) · [📚 Índice](../README.md) · [Clase 12 →](12-servicios-con-systemctl.md)
