# Git y GitHub Desde Cero

![Git](https://img.shields.io/badge/Git-Fundamentos-orange)
![GitHub](https://img.shields.io/badge/GitHub-Desde%20Cero-black)
![Nivel](https://img.shields.io/badge/Nivel-Inicial-brightgreen)
![Estado](https://img.shields.io/badge/Estado-Actualizado-blue)

Aprende Git y GitHub desde los fundamentos hasta el trabajo local, ramas, conflictos, lectura del historial, deshacer cambios y rebase, así como GITHUB, con explicaciones simples, comandos prácticos y laboratorios guiados.

## Cómo Usar Esta Guía

Sigue los temas en orden y ejecuta los comandos en tu propia terminal. Cada bloque explica una idea concreta de Git y luego la refuerza con laboratorios.

1. Lee el tema para entender el concepto.
2. Ejecuta los comandos y observa la salida de `git status`, `git diff` y `git log`.
3. Repite el laboratorio cambiando nombres, archivos o mensajes de commit.
4. Al final, intenta explicar con tus palabras qué cambió en el repositorio y por qué.

La meta no es memorizar comandos: es reconocer en qué estado está tu trabajo y elegir la acción correcta.

## Ruta De Aprendizaje

| Bloque | Tema | Ir |
|---|---|---|
| 01 | Fundamentos de control de versiones | [Abrir](./clases/01-fundamentos.md) |
| 02 | Git y GitHub | [Abrir](./clases/04-git-y-github.md) |
| 03 | Terminal y Linux básico | [Abrir](./clases/02-terminal-linux.md) |
| 04 | Instalación y configuración de Git | [Abrir](./clases/03-instalacion-configuracion.md) |
| 05 | Primer repositorio local | [Abrir](./clases/05-repositorio-local.md) |
| 06 | Estados, staging y commits | [Abrir](./clases/06-estados-staging-commits.md) |
| 07 | Deshacer cambios en Git | [Abrir](./clases/07-deshacer-cambios.md) |
| 08 | .gitignore y buenas prácticas | [Abrir](./clases/08-gitignore.md) |
| 09 | Ramas en Git | [Abrir](./clases/10-ramas.md) |
| 10 | Merge y conflictos | [Abrir](./clases/11-merge-conflictos.md) |
| 11 | Historial, inspección y deshacer con criterio | [Abrir](./clases/09-historial-revert.md) |
| 12 | Rebase y limpieza de historial | [Abrir](./clases/12-rebase-limpieza-historial.md) |
| Bonus | Loki y la Línea Temporal Sagrada | [Abrir](./clases/13-bonus-loki.md) |

> El índice sigue la línea del PPT: introducción, entorno Git, flujo local, ramas/merge/conflictos, historial/deshacer y rebase/limpieza de historial.

## Laboratorio

| Laboratorio | Descripción | Ir |
|---|---|---|
| Terminal y archivos para Git | Practica rutas, carpetas, archivos y preparación de un proyecto | [Abrir](./laboratorios/terminal-y-archivos-para-git.md) |
| Primer flujo local con Git | Practica el ciclo básico: modificar, preparar, confirmar y revisar historial | [Abrir](./laboratorios/primer-flujo-local-con-git.md) |
| Staging y commits atómicos | Separa cambios por intención usando `status`, `diff`, `add` y `commit` | [Abrir](./laboratorios/staging-y-commits-atomicos.md) |
| .gitignore, secretos y limpieza | Evita versionar archivos sensibles, logs y temporales | [Abrir](./laboratorios/gitignore-secretos-y-limpieza.md) |
| Deshacer cambios con criterio | Practica `restore`, `restore --staged`, `amend` y `revert` | [Abrir](./laboratorios/deshacer-cambios-con-criterio.md) |
| Ramas y flujo feature | Trabaja una mejora aislada, intégrala y elimina la rama temporal | [Abrir](./laboratorios/ramas-flujo-feature.md) |
| Merge con conflicto corto | Practica una fusión con conflicto sobre una misma línea | [Abrir](./laboratorios/merge-con-conflicto-corto.md) |
| Merge vs Rebase corto | Compara historial con merge e historial lineal con rebase | [Abrir](./laboratorios/merge-vs-rebase-corto.md) |
| Ejercicio integrador de Git | Repaso general: commits, ramas, conflictos, restore, amend y rebase | [Abrir](./laboratorios/ejercicio-integrador-git.md) |

## Material De Apoyo

| Material | Descripción |
|---|---|
| [Slides completos](./material/programa-completo-git-y-github-9na-edicion.pdf) | Slides Completo del curso |


## Recursos Complementarios

| Recurso | Enlace |
|---|---|
| Ubuntu CLI Cheat Sheet | [Ver PDF](./recursos/ubuntu-cli-cheat-sheet.pdf) |
| Práctica interactiva de Linux | [KodeKloud Labs](https://kodekloud.com/studio/labs/linux/) |
| Descargar Git | [git-scm.com](https://git-scm.com/downloads) |
| Documentación oficial de Git | [git-scm.com/doc](https://git-scm.com/doc) |
| Pro Git (libro gratuito) | [git-scm.com/book](https://git-scm.com/book/en/v2) |

El contenido principal de esta guía llega hasta `git rebase` y limpieza de historial. Temas como `stash`, `cherry-pick`, `reflog`, hooks y flujos avanzados de Pull Request quedan como ampliación para quien quiera seguir profundizando.
