# Cheatsheet de Git — Brayan

**Repo:** https://github.com/Donker-OSS/ruta-de-estudio
**Para qué es:** la hoja que consulto cuando no me acuerdo qué hace cada comando. Sirve para Notion, Obsidian y para subirla al repo como `cheatsheet-git.md`.
**Regla de oro:** un comando a la vez, leo qué salió y luego sigo con el siguiente.

---

## El ciclo que repito siempre

Es el mismo orden en la laptop y en Termux. Si me lo aprendo, ya tengo el 80%.

| Paso | Comando | Para qué sirve |
|---|---|---|
| 1. Revisar | `git status` | Foto del momento. Me dice qué archivos cambiaron. En rojo: todavía no están preparados. En verde: ya están listos para guardar. |
| 2. Preparar | `git add .` | Prepara los cambios para guardarlos. El punto significa todo lo de esta carpeta. Ojo: es `git`, espacio, `add`, espacio, punto. Sin el espacio, Git no lo entiende. |
| 3. Guardar | `git commit -m "mensaje"` | Guarda esa foto en el historial de mi computadora, con un mensaje que explique qué hice. Ejemplo: `git commit -m "Dia 2: estructura del repo"`. |
| 4. Subir | `git push` | Sube mis commits guardados a GitHub. Si al final veo `main -> main`, ya quedó arriba. |
| 5. Bajar | `git pull` | Al revés: baja a mi laptop o celular lo que ya está en GitHub. Lo uso antes de trabajar si ya subí algo desde el otro aparato. |

**Para recordarlo:** status revisa, add prepara, commit guarda, push sube.

---

## Identidad y verificación

Estos solo se configuran una vez por aparato.

- `git --version` — comprueba que Git está instalado y qué versión tengo.
- `git config --global user.name "Brayan"` — mi nombre como firma de mis commits. Global es para todo el aparato.
- `git config --global user.email "tu correo"` — mi correo como firma. Debe ser el de mi cuenta de GitHub, Donker-OSS.
- `git config --list` — muestra lo que tengo configurado, para comprobar que quedó bien.

---

## Moverse por carpetas y traer el repo

- `cd carpeta` — entrar a una carpeta. `cd ~` es ir a mi casa en Termux. `cd ..` es salir una carpeta hacia atrás.
- `pwd` — me dice en qué carpeta estoy parado.
- `ls` — lista lo que hay dentro de la carpeta donde estoy.
- `mkdir nombre-carpeta` — crea una carpeta nueva. La voy a usar esta noche para la estructura del repo.
- `git clone git@github.com:Donker-OSS/ruta-de-estudio.git` — descarga una copia completa del repo por SSH.
- `git clone https://github.com/Donker-OSS/ruta-de-estudio.git` — lo mismo, pero por HTTPS. Usa el puerto 443 y casi siempre pasa cuando el puerto 22 de SSH se bloquea.

---

## Termux en el celular

- `pkg update && pkg upgrade` — actualiza la lista de programas y luego actualiza los instalados. El `&&` significa: haz esto y, si sale bien, sigue con lo otro.
- `pkg install git openssh` — instala Git y SSH en el celular.
- `nano diario.md` — abre un editor de texto en la terminal para escribir el diario. En nano, Ctrl + O guarda, Enter confirma, y Ctrl + X sale.
- `rm nombre-archivo` — borra un archivo, sin papelera. Lo uso con cuidado, solo cuando estoy seguro.
- `git config --global --add safe.directory '/storage/emulated/0/ESTUDIO DONKER-OSS/ruta-de-estudio'` — le dice a Git que confíe en esa carpeta del celular, porque está en el almacenamiento compartido. Es la solución al error "dubious ownership".

---

## La llave SSH, mi credencial para GitHub

- `ssh-keygen -t ed25519 -C "tu correo"` — crea mi par de llaves: una privada, que nunca se comparte, y una pública.
- `cat ~/.ssh/id_ed25519.pub` — muestra mi llave pública para copiarla en GitHub, en Settings, SSH and GPG keys, New SSH key.
- `ssh -T git@github.com` — prueba la conexión. Si me saluda como Donker-OSS, ya quedó.

---

## Cuando algo falla, primero reviso esto

| Lo que pasó | Qué era | Cómo se resolvió |
|---|---|---|
| Escribí `C:\User\...` y el `cd` no encontró la ruta | Faltaba la s de Users | Ruta correcta: `C:\Users\...` |
| Escribí `git add.` todo junto | Git no entendió el comando | Es `git add .`, con espacios |
| El clone por SSH se quedó sin conexión, puerto 22 | El puerto 22 estaba bloqueado | Clone por HTTPS |
| En Termux, "dubious ownership" | Git no confiaba en la carpeta del celular | `safe.directory` con la ruta entre comillas simples |

---

## Proyecto de fin de semana, parte 1

**Estado:** estructura cerrada el 8 dic 2026 (commit `26d6f40`), cheatsheet subida el 9 dic 2026 como `fase-0-base/git-cheatsheet.md`.

1. **Estructura del repo:** carpetas `fase-0-base`, `fase-1-redes-linux` y `diario` dentro de `ruta-de-estudio`, con `mkdir`.
2. **Cheatsheet:** este archivo en el repo como `fase-0-base/git-cheatsheet.md`.
3. **Práctica:** repetir el ciclo completo (status → add → commit → push), una vez por cada cambio.
4. **Cierre:** escribir el diario del Día 2 en `diario/diario.md` y subirlo, igual que el Día 1.
