# 🛡️ Rootkit sencillo para Linux

**Autor:** Jesús Núñez Sánchez

---

## 📝 Descripción

Práctica educativa que implementa un rootkit sencillo para Linux basado en técnicas descritas por `xcellerator`.

El módulo intercepta la syscall `kill()`. Al recibir la señal `SIGUSR1` (número 10) desde un proceso, el hook modifica las credenciales de dicho proceso para otorgarle privilegios de root.

El objetivo es entender la mecánica de este tipo de amenazas y cómo detectarlas en análisis forense.

---

## 📚 Tabla de contenidos

- [Entorno de pruebas](#entorno-de-pruebas)
- [Funcionamiento](#funcionamiento)
- [Estructura](#estructura)
- [Compilación](#compilación)
- [Carga y uso](#carga-y-uso)
- [Detección y análisis forense](#detección-y-análisis-forense)
- [Aviso](#aviso)

---

## 🖥️ Entorno de pruebas

Este rootkit se ha probado en:

- Sistema operativo: `CentOS 7`
- Kernel: `3.10.0-1160.108.1.el7.x86_64`

No se garantiza compatibilidad con otros kernels o distribuciones.

---

## ⚙️ Funcionamiento

El módulo realiza los siguientes pasos:

1. Localiza la `sys_call_table` (por ejemplo con `kallsyms_lookup_name`).
2. Desactiva la protección de escritura del kernel (modifica `CR0`).
3. Sustituye la syscall `kill()` por una función hook (`hook_kill()`).
4. Cuando `hook_kill()` detecta la señal 10 (`SIGUSR1`), modifica las credenciales del proceso (UID, GID, EUID, EGID, SUID, SGID, FSUID, FSGID) a `0`.
5. Al descargar el módulo, restaura la syscall original en la `sys_call_table`.

---

## 📂 Estructura del proyecto

```
.
├── rootkit.c
└── Makefile
```

![Ficheros](./imagenes/img1.png)<br><br>

---

## 🧱 Compilación

En el directorio del proyecto:

```bash
make
```

Se generará el módulo `rootkit.ko`.

![Make](./imagenes/img2.png)<br><br>

---

## 🚀 Carga y uso

Requiere privilegios de root:

```bash
sudo insmod rootkit.ko
```

Comprobar que está cargado:

```bash
lsmod | grep rootkit
```

![Carga](./imagenes/img3.png)<br><br>


Demostración básica:

1. Comprobar el usuario actual:

```bash
id
```

2. Enviar la señal especial al propio proceso (ejemplo desde el shell):

```bash
kill -10 $$
```

3. Volver a comprobar:

```bash
id
```

El proceso debería aparecer con privilegios `root`.

![Escalado](./imagenes/img4.png)<br><br>

---

## 🔍 Detección y análisis forense

Evidencias que facilitan la detección:

- Mensajes del kernel (`dmesg`).

![dmesg](./imagenes/img5.png)<br><br>

- El módulo listado en `lsmod`.

![lsmod](./imagenes/img6.png)<br><br>

- Modificaciones en `sys_call_table`, detectables con herramientas de integridad del kernel o comparativas de símbolos.

---

## ⚠️ Aviso

Código creado únicamente con fines educativos y de investigación en seguridad informática y análisis forense. No usar en sistemas de producción ni con fines maliciosos.

---

## 📚 Referencias

- Entrada técnica de `xcellerator` (blog)
