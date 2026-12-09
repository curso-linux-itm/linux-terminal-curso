<h1 align="center">🐧 Introducción a Linux y la Terminal</h1>

<p align="center">
  Curso práctico de comandos básicos de Linux (Ubuntu), de cero hasta automatizar tareas con scripts y <code>cron</code>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Linux-Ubuntu-E95420?logo=ubuntu&logoColor=white" alt="Ubuntu">
  <img src="https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white" alt="Bash">
  <img src="https://img.shields.io/badge/Clases-20-blue" alt="20 clases">
  <img src="https://img.shields.io/badge/Duraci%C3%B3n-30%20horas-orange" alt="30 horas">
  <img src="https://img.shields.io/badge/Idioma-Espa%C3%B1ol-red" alt="Español">
  <img src="https://img.shields.io/badge/Licencia-MIT-lightgrey" alt="MIT">
</p>

---

## 📖 Sobre el curso

Material de un curso de **30 horas** impartido en el **Instituto Tecnológico de Morelia** a estudiantes de **Ingeniería en Tecnologías de la Información y Comunicaciones (ITICS)** (febrero–marzo 2026). Está pensado para quien nunca ha abierto una terminal: cada clase explica **qué significa** el comando, **qué hace**, **para qué sirve** y trae **ejemplos y prácticas** para ejecutar en tu propio equipo.

> 💡 Todo está pensado para **Ubuntu**, pero casi todo funciona igual en Debian, Kali, Linux Mint y derivados.

## 🎯 Qué vas a aprender

- Moverte por el sistema de archivos y manejar archivos y carpetas desde la terminal.
- Buscar, filtrar y encadenar comandos con *pipes* y redirecciones.
- Monitorear procesos, disco, memoria y servicios.
- Administrar usuarios, grupos y **permisos**.
- Trabajar con red, transferir archivos, comprimir y gestionar paquetes con `apt`.
- Escribir **scripts en Bash** y programarlos con **cron**.
- Cerrar con un **proyecto final** tipo SysAdmin (TechCorp).

## 🗂️ Contenido

### 🟢 Bloque 1 · Fundamentos

| # | Clase | Comandos / temas |
|:-:|-------|------------------|
| 1 | [Introducción y primeros comandos](clases/01-introduccion-y-primeros-comandos.md) | `whoami` `pwd` `ls` `clear` `uname` `history` |
| 2 | [Navegación con rutas y `cd`](clases/02-navegacion-con-rutas-y-cd.md) | Rutas absolutas y relativas, `cd`, `pwd`, `ls` |
| 3 | [Crear y eliminar directorios y archivos](clases/03-crear-y-eliminar-directorios-y-archivos.md) | `mkdir` `rmdir` `touch` `nano` |
| 4 | [Copiar, mover y eliminar archivos](clases/04-copiar-mover-y-eliminar.md) | `cp` `mv` `rm` |

### 🔎 Bloque 2 · Texto y búsqueda

| # | Clase | Comandos / temas |
|:-:|-------|------------------|
| 5 | [Búsqueda de archivos](clases/05-busqueda-de-archivos.md) | `find` `locate` |
| 6 | [Filtros básicos de texto](clases/06-filtros-de-texto.md) | `echo` `cat` `grep` `sort` `uniq` `wc` |
| 7 | [Pipes y redirecciones](clases/07-pipes-y-redirecciones.md) | `\|` `>` `>>` `2>` `&>` |

### ⚙️ Bloque 3 · Administración del sistema

| # | Clase | Comandos / temas |
|:-:|-------|------------------|
| 8 | [Procesos y recursos básicos](clases/08-procesos-y-recursos.md) | `ps` `top` `htop` `kill` `pkill` `jobs` `fg` `bg` |
| 9 | [Información de disco y sistema](clases/09-disco-y-sistema.md) | `df` `du` `free` `uptime` |
| 10 | [Usuarios, grupos y privilegios](clases/10-usuarios-grupos-y-privilegios.md) | `id` `who` `last` `su` `sudo` |
| 11 | [Permisos de archivos](clases/11-permisos-de-archivos.md) | `ls -l` `chmod` `chown` |
| 12 | [Servicios básicos con `systemctl`](clases/12-servicios-con-systemctl.md) | `systemctl` start, stop, restart, enable |

### 🌐 Bloque 4 · Red, archivos y paquetes

| # | Clase | Comandos / temas |
|:-:|-------|------------------|
| 13 | [Red básica](clases/13-red-basica.md) | `ip` `ping` `traceroute` `nslookup` `dig` |
| 14 | [Transferencia de archivos](clases/14-transferencia-de-archivos.md) | `wget` `curl` `scp` `ssh` |
| 15 | [Compresión y empaquetado](clases/15-compresion-y-empaquetado.md) | `tar` `zip` `unzip` · gz y bz2 |
| 16 | [Gestión de paquetes (`apt`)](clases/16-gestion-de-paquetes-apt.md) | `apt` update, install, remove, autoremove |

### 🤖 Bloque 5 · Scripts y automatización

| # | Clase | Comandos / temas |
|:-:|-------|------------------|
| 17 | [Scripts básicos](clases/17-scripts-basicos.md) | `nano` `chmod +x` variables |
| 18 | [Variables y alias](clases/18-variables-y-alias.md) | Variables, `alias`, `.bashrc` |
| 19 | [Tareas programadas con `cron`](clases/19-tareas-programadas-con-cron.md) | `crontab` y sintaxis de cron |
| 20 | [Proyecto final: TechCorp](clases/20-proyecto-final.md) | Monitoreo + respaldos automáticos |

## 🚀 Cómo usar este material

1. Ten a mano una máquina con Ubuntu (instalada, en **VirtualBox** o con **WSL** en Windows).
2. Sigue las clases **en orden**: cada una se apoya en la anterior.
3. **Escribe los comandos tú mismo**, no copies y pegues. Se aprende con los dedos.
4. Haz las prácticas y los ejercicios de cada clase antes de pasar a la siguiente.

> ⚠️ Algunos comandos (`rm`, `chmod`, `sudo`...) pueden borrar o romper cosas. Practica en una **máquina virtual** o en una carpeta de pruebas.

## 📁 Estructura del repositorio

```text
.
├── README.md
├── LICENSE
├── clases/        # Las 20 clases en Markdown
├── assets/images/ # Capturas usadas en las clases
└── original/      # Documento Word original del curso (.docx)
```

## 👥 Créditos

Curso impartido por:

- **Martin Guadalupe Villanueva Reyes** — [@w0rmd4rk](https://github.com/w0rmd4rk) · autor, diseñador de todo el material e instructor del curso.
- **Emmanuel Vega Duarte** — [@VegaFK04](https://github.com/VegaFK04) · co-instructor · colaboró en la revisión y exposición del curso.
- **Jose Alberto Velazquez Flores** — [@Darkusp0w3r](https://github.com/Darkusp0w3r) · co-instructor · colaboró en la revisión y exposición del curso.

## 📄 Licencia

Distribuido bajo la licencia **MIT**. Consulta el archivo [`LICENSE`](LICENSE).

---

<p align="center">Hecho con ☕ y mucha terminal · Si te sirvió, deja una ⭐ al repositorio</p>
