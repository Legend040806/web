# Web personal de Antonio Marín Casas

Sitio web estático desplegado de forma automática en Alwaysdata mediante Git y un gancho `post-receive`.

## URL pública
- https://amarcas.alwaysdata.net/web/

## Clonar la web
Registra tu clave pública en GitHub (`Settings` > `SSH and GPG keys` > `New SSH key`) y usa
`git clone git@github.com:Legend040806/web.git`.

## Publicar cambios
Cada `git push` sobre la rama `main` actualiza automáticamente el contenido de `~/www/web` en el servidor.
