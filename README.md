# Salvavidas Git

Repositorio de práctica para la guía **"Comandos de Git para salvarte"**.

Este proyecto es el menú de un café. Su historia **ya trae errores a propósito**: tu trabajo es arreglarlos con los comandos de la guía.

## Cómo empezar

1. Haz **fork** de este repositorio (botón *Fork*, arriba a la derecha): así queda una copia en tu cuenta.
2. Clona **tu** copia:
   ```
   git clone https://github.com/TU-USUARIO/salvavidas-git.git
   cd salvavidas-git
   ```
3. Configura tu nombre y correo (solo en este repositorio):
   ```
   git config user.name "Tu Nombre"
   git config user.email "el-correo-de-tu-cuenta-de-github"
   ```
4. Mira la historia: `git log --oneline`

## Los errores que vas a arreglar (hazlos en orden)

| Reto | El problema | Comando |
|---|---|---|
| 1 | Cambia algo en `menu.txt` sin guardar en commit y deshazlo | `git restore` |
| 2 | El último commit tiene un error de ortografía en el mensaje | `git commit --amend` |
| 3 | En la historia hay un commit que agregó la línea `ERROR: precio en cero` | `git revert` |
| 4 | Haz 3 commits de prueba, bórralos con `reset --hard` y recupéralos | `git reset` y `git reflog` |
| 5 | Empieza un cambio, guárdalo en el cajón y recupéralo | `git stash` |
| 6 | Marca tu versión final | `git tag v1.0.0` |

Al terminar, sube todo a tu fork con `git push` (y `git push --tags` para la etiqueta). Si el reto 2 ya estaba en GitHub, necesitarás `git push --force`: en tu fork se puede.
