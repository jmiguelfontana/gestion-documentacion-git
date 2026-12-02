# Preguntas frecuentes (FAQ)

## Instalación

### ¿Qué necesito para trabajar con este repositorio?
Necesitas tener **Git** instalado en tu equipo y una cuenta de **GitHub** con acceso al repositorio `gestion-documentacion-git`.

### ¿Cómo clono el repositorio en local?
Ejecuta el siguiente comando sustituyendo `TU_USUARIO` por tu cuenta de GitHub:
```bash
git clone https://github.com/TU_USUARIO/gestion-documentacion-git.git
cd gestion-documentacion-git
```

### ¿Por qué debo actualizar `main` antes de crear una rama nueva?
Para partir siempre de la última versión publicada y evitar conflictos al abrir la *Pull Request*. Puedes hacerlo con:
```bash
git switch main
git pull --ff-only
```

---

## Contribución

### ¿Puedo hacer *commits* directamente en `main`?
No. Según las normas de [CONTRIBUTING.md](CONTRIBUTING.md), todo cambio debe desarrollarse en una rama aparte (por ejemplo, `docs/...`, `fix/...` o `ci/...`) e integrarse mediante una *Pull Request*.

### ¿Cómo vinculo una *Pull Request* con su *issue*?
Incluye en la descripción de la PR la palabra clave `Closes #N` (sustituyendo `N` por el número de la *issue*). Al fusionar la PR con `main`, GitHub cerrará la *issue* automáticamente.

### ¿Qué formato deben tener los mensajes de *commit*?
Usa mensajes breves y descriptivos con el formato `<tipo>: <descripción>` (por ejemplo, `docs: incorporar preguntas frecuentes` o `fix: corregir enlace roto`).

---

## Versiones

### ¿Cómo se identifican las versiones del proyecto?
Se utilizan etiquetas (*tags*) semánticas en Git, como `v0.1.0`, asociadas a las entregas planificadas en el tablero de GitHub Projects.

### ¿Cómo se generan las notas de versión?
A partir de los títulos y etiquetas de las *Pull Requests* fusionadas desde la última versión, usando la generación automática de **GitHub Releases** (*Generate release notes*).
