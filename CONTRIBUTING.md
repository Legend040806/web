# Guía de contribución

## Configuración inicial de Git
```bash
git config user.name "TuNombre"
git config user.email "tu.correo@ejemplo.com"
```

## Flujo de ramas
1. Crea una rama descriptiva desde `main` (`git switch -c nombre-rama`).
2. Realiza commits pequeños y atómicos.
3. Fusiona en `main`, publica con `git push` y borra la rama auxiliar.

## Convenio de mensajes (Conventional Commits)
- `feat:` para nuevas funcionalidades o secciones.
- `fix:` para correcciones de errores.
- `docs:` para documentación del proyecto.

## Pull requests
Envía tu rama con `git push -u origin rama`,
abre una pull request en GitHub y pide una
revisión. Se fusiona cuando está aprobada.
