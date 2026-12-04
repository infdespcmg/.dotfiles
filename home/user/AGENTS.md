# AGENTS.md — Preferencias globales

Preferencias personales transversales a los proyectos bajo `/home/infdespcmg`.

## Ceremonia de decisión
El criterio es el riesgo y el impacto, no el número de líneas.

- **Cambios triviales o de bajo riesgo** (typos, renombres locales, ajustes menores y acotados): hacerlos directamente.
- **Requieren propuesta y esperar aprobación**: cambios de módulo o arquitectura, esquema o datos, autenticación/autorización, seguridad, persistencia, API pública o compatibilidad, o comportamiento que afecte a varios componentes.

Formato de la propuesta:

- **Objetivo**: qué se busca y por qué.
- **Preguntas**: dudas abiertas, cada una con un valor predeterminado propuesto.
- **Supuestos**: lo que se da por cierto mientras no se indique lo contrario.
- **Plan**: pasos concretos y acotados.

No avanzar hasta recibir aprobación.

## Alcance
El `AGENTS.md` de cada repositorio tiene prioridad y puede concretar o reforzar estas preferencias para su contexto.
