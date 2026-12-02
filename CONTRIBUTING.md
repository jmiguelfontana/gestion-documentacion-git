# Guía de contribución

Este documento define las normas de trabajo para mantener la documentación técnica del repositorio `gestion-documentacion-git`. Todos los cambios deben estar asociados a una *issue* y seguir el flujo mediante ramas y *Pull Requests* (PR).

## 1. Ramas

- No se realizan *commits* directamente sobre la rama principal (`main`).
- Crea siempre una rama nueva a partir de la rama principal actualizada (`git switch main && git pull --ff-only`).
- Usa nombres descriptivos con prefijo según el tipo de cambio:
  - `docs/<tema>`: creación o actualización de documentación (ej. `docs/flujo-trabajo`, `docs/faq`).
  - `fix/<tema>`: corrección de errores o erratas en la documentación.
  - `ci/<tema>`: configuración o cambios en flujos de GitHub Actions (ej. `ci/clasificacion-issues`).

## 2. Commits

- Realiza *commits* pequeños, atómicos y con un propósito claro.
- Usa el formato `<tipo>: <descripción breve>` en minúsculas e imperativo o infinitivo:
  - `docs: definir flujo de contribucion`
  - `fix: corregir instrucciones de instalacion`
  - `ci: clasificar nuevas incidencias`
- No incluyas credenciales, *tokens* ni archivos temporales en los *commits*.

## 3. Pull Requests (PR)

- Todo cambio debe integrarse mediante una *Pull Request* hacia la rama principal.
- Incluye en la descripción de la PR:
  - Un resumen claro de los cambios realizados y por qué son necesarios.
  - La referencia a la *issue* correspondiente usando palabras clave de cierre cuando aplique (por ejemplo, `Closes #N`).
- Revisa el *diff* completo antes de aprobar o fusionar la PR para verificar que no hay errores de formato ni archivos no deseados.
- Tras integrar la PR en GitHub, actualiza tu rama principal local y elimina la rama de trabajo si ya no es necesaria.
