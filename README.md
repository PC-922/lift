# Publicación de LIFT

GitHub Pages publica la landing en https://pc-922.github.io/lift/ y el artefacto de la app en https://pc-922.github.io/lift/web/.

`PC-922/lift-web` genera el artefacto de producción automáticamente al actualizar `main`. Para publicar la landing y la web, abre **Publish LIFT** en este repositorio y pulsa **Run workflow** en `main`. El publicador toma la landing de `PC-922/lift-landing` y la última compilación exitosa de `main` en `PC-922/lift-web`. Si acabas de actualizar la web, espera a que **Build Lift Web for Pages** termine.

Si el artefacto ya caducó, ejecuta **Build Lift Web for Pages** en `main` y vuelve a publicar. Puedes especificar el ID de una compilación concreta si necesitas desplegarla de nuevo. El secreto `LIFT_WEB_ARTIFACT_TOKEN` requiere **Actions: Read** en el repositorio fuente.
