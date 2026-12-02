# Publicación de LIFT

GitHub Pages publica la landing en https://pc-922.github.io/lift/ y la app en https://pc-922.github.io/lift/web/.

Una vez configurada la GitHub App, la landing solicita un despliegue al actualizar `main` en `PC-922/lift-landing`. La web lo solicita cuando el build de `main` en `PC-922/lift-web` termina correctamente. **Publish LIFT** reúne ambos sitios y guarda los archivos compilados de la web en `web-production` después de que Pages confirme la publicación. Si un artefacto ha caducado, el publicador puede reutilizar esa copia.

Puedes lanzar **Publish LIFT** desde Actions en `main`. El ID del build es opcional. Un ID explícito debe corresponder a un artefacto disponible.

## Configuración de GitHub

- En `PC-922/lift`, configura Pages con **GitHub Actions**. El secreto `LIFT_WEB_ARTIFACT_TOKEN` debe tener **Actions: Read** en `PC-922/lift-web`.
- Instala una GitHub App privada únicamente en `PC-922/lift`, con **Actions: Read and write**. En `lift-landing` y `lift-web`, añade la variable de Actions `LIFT_PUBLISH_APP_CLIENT_ID` y el secreto de Actions `LIFT_PUBLISH_APP_PRIVATE_KEY`.
