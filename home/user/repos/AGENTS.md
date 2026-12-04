# AGENTS.md — Reglas comunes de `/home/infdespcmg/repos`

Estas reglas aplican a los repositorios bajo `/home/infdespcmg/repos`, salvo que el `AGENTS.md` propio del repositorio indique otra cosa (el específico tiene prioridad).

## Commits y ramas
- Usa commits convencionales: `<type>: <desc>`.
- Ramas: `feat/`, `fix/` o `chore/`.
- Si el repositorio usa PR, ábrelo como borrador temprano y complétalo antes de marcar listo.

## Estilo y dependencias
- Respeta el lint, formato y estilo ya existentes.
- Minimiza dependencias nuevas; justifícalas si son necesarias.
- Comenta solo la lógica no obvia.

## Pruebas y documentación
- Añade o actualiza pruebas con cada cambio.
- Actualiza el README cuando el cambio afecte funcionalidad visible o uso.

## Alcance
- Haz cambios pequeños y acotados; evita refactors fuera del alcance del encargo.
- No incluyas artefactos generados, datos temporales ni binarios en los commits.

## Veracidad y reporte
- Comunica qué comprobaciones ejecutaste y qué falló.
- No afirmes que algo pasó si no lo ejecutaste.
- Mantén secretos, claves y credenciales fuera de los commits.
