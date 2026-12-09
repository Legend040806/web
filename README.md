# Web personal de Antonio Marín Casas

Sitio web estático desplegado de forma automática en Alwaysdata mediante Git y un gancho `post-receive`.

## URL pública
- https://amarcas.alwaysdata.net/web/

## Clonar el repositorio
```bash
git clone alwaysdata:repos/web.git
```

## Publicar cambios
Cada `git push` sobre la rama `main` actualiza automáticamente el contenido de `~/www/web` en el servidor.
