# Curso de Árabe Moderno Estándar (AME)

Curso autodidacta de AME, por escrito y en español, con Claude como profesor. El foco es entender la **estructura** del idioma; no se trabajan la comprensión oral ni la expresión oral.

## Cómo se usa

- **Sesión interactiva**: abre Claude Code en este repo y escribe `siguiente lección`. Claude coge el siguiente issue abierto, da la clase (unos 15 minutos), guarda la lección en `lecciones/`, apunta el progreso y cierra el issue.
- **Lección programada**: martes, jueves y domingo a las 6:39 se abre una sesión de Claude con la lección y 1-2 ejercicios. Se responde en ese mismo chat. Si queda algo sin hacer, la siguiente vez llega un recordatorio en vez de lección nueva.

## Qué hay aquí

| Ruta | Contenido |
|---|---|
| `CLAUDE.md` | Instrucciones permanentes para Claude: perfil del alumno, pedagogía, protocolos y plantilla de lección |
| `temario.md` | Temario completo en 4 bloques |
| `progreso.md` | Registro de sesiones, una línea por sesión |
| `lecciones/bloque-N/` | Lecciones cerradas en sesión interactiva, una por fichero (`NN-tema.md`) |
| `scripts/crear-issues.sh` | Crea (o actualiza) los milestones, las labels y los issues. Es idempotente |

El plan de trabajo vive en los **issues**, agrupados por milestone (un bloque por trimestre).
