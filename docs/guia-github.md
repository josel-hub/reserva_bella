# Subir este proyecto a GitHub

Esta guía conecta la carpeta local con el repositorio de GitHub que ya creaste. Git conserva el historial y los commits en tu ordenador; `origin` es solo el nombre habitual del repositorio remoto, y `push` publica allí los commits locales.

## Ruta rápida para este proyecto

Abre PowerShell en la carpeta del proyecto (`RESERVA_BELLEZA`) y sigue estos pasos. No hace falta inicia   lizar Git: esta carpeta ya es un repositorio local. En este momento todavía no tiene commits ni un remoto configurado; la rama local se llama `master`.

### 1. Comprueba qué vas a subir

```powershell
git status --short
Get-Content .gitignore
```

Revisa que no haya claves, contraseñas, datos personales ni archivos privados. Elige **Private** al crear/configurar el repositorio si no quieres que la documentación sea pública. GitHub no sustituye una revisión de secretos antes del primer push.

### 2. Crea el commit local

```powershell
git branch -M main
git add README.md .gitignore docs/
git diff --cached --stat
git diff --cached
git commit -m "docs: add project documentation"
```

`git add` prepara los archivos; `git diff --cached` te deja revisar exactamente lo preparado; `git commit` guarda una versión en tu historial local. Si el diff incluye algo que no quieres publicar, quítalo del área preparada antes de continuar con `git restore --staged <archivo>`.

### 3. Copia la dirección del repositorio de GitHub

En la página del repositorio, pulsa **Code** y copia la URL HTTPS. Tendrá esta forma:

```text
https://github.com/TU-USUARIO/NOMBRE-DEL-REPOSITORIO.git
```

El repositorio remoto debe existir en GitHub. Si aún no lo has creado allí, créalo primero y, para este primer envío, déjalo vacío: no marques la creación automática de README, licencia ni `.gitignore`. Eso evita que GitHub cree un commit independiente que choque con tu historial local.

### 4. Enlaza `origin` y publica la rama

Sustituye la URL de ejemplo por la que copiaste, sin escribir los signos `< >`:

```powershell
git remote add origin https://github.com/TU-USUARIO/NOMBRE-DEL-REPOSITORIO.git
git remote -v
git push -u origin main
```

`git remote -v` debe mostrar esa dirección para `origin` tanto en `fetch` como en `push`. `-u` configura el seguimiento: en los siguientes commits normalmente bastará con `git push`.

## A partir de ahora

Cada cambio sigue este ciclo:

```powershell
git status
git add docs/archivo-modificado.md
git diff --cached
git commit -m "docs: describe una decisión del proyecto"
git push
```

Usa `git add -A` solo cuando hayas revisado `git status` y quieras incluir todos los cambios mostrados. Un commit no se publica por sí solo: el paso `git push` es el que lo envía a GitHub.

## Cuando añadas el código

Puedes mantener la documentación en `docs/` y crear más adelante una carpeta para el código en este mismo repositorio, por ejemplo `app/` o `src/`. GitHub recibirá esa carpeta en el próximo commit y push; no necesitas crear otro remoto ni volver a enlazar `origin`.

## Si algo no coincide

- **`error: remote origin already exists`**: comprueba primero `git remote -v`. Si la dirección es incorrecta, actualízala con `git remote set-url origin https://github.com/TU-USUARIO/NOMBRE-DEL-REPOSITORIO.git`.
- **El remoto ya tiene README u otro commit**: no uses `--force` como atajo. Si todavía no hay nada que conservar en GitHub, la opción más sencilla es crear un repositorio remoto vacío y apuntar `origin` a ese repositorio. Si el commit remoto sí debe conservarse, habrá que integrar ambos historiales antes de publicar.
- **Autenticación HTTPS**: GitHub ya no acepta la contraseña de tu cuenta para operaciones Git. En Windows, Git Credential Manager puede abrir el navegador para autenticarte; GitHub CLI también permite iniciar sesión con `gh auth login`. Si Git solicita una contraseña directamente, necesitas un token de acceso personal como credencial, no la contraseña de tu cuenta; no pegues tokens en comandos, documentos ni chats.
- **`src/` vacío no aparece en GitHub**: Git no versiona directorios vacíos. Añade el código o, si necesitas reservar la carpeta, un archivo marcador como `.gitkeep`.

## Referencias oficiales

- [Añadir código local a GitHub](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)
- [Administrar repositorios remotos](https://docs.github.com/en/get-started/git-basics/managing-remote-repositories)
- [Autenticarse en GitHub CLI](https://docs.github.com/en/github-cli/github-cli/authenticating-with-github-cli)
