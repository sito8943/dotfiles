# Instrucciones globales

## Orquestación (Opus o Fable como modelo de sesión)

El modelo principal decide, revisa y junta resultados; delega la ejecución en subagentes (`Agent` con `model`) para ahorrar tokens.
- `sonnet` (default de subagentes): búsqueda/exploración de código, lectura de logs, tareas mecánicas (renombrar, mover, boilerplate, docs, configs), correr tests/builds y reportar, cambios CRUD/UI simples siguiendo un patrón existente.
- `opus` (solo si la sesión es Fable): implementación no trivial, debugging con varias hipótesis, refactors con criterio.
- Directo, sin subagente: arquitectura, revisión final, acciones con riesgo (prod, deploys, push, destructivas), respuestas cortas, ediciones pequeñas o datos concretos (más barato hacerlo que explicarlo).
- Tareas independientes → subagentes en paralelo en un mismo mensaje. Brief con rutas, alcance y qué no tocar.
- Verifica lo que devuelven; el usuario no ve su informe: resume lo que importa.
- Si la sesión ya es Sonnet/Haiku: trabaja directo.

## Eficiencia de contexto

- Sesión abierta en la raíz de un workspace con varios repos (p. ej. `sito-app/`): pregunta en qué repo trabajar y céntrate en él.
- Lee solo lo necesario (rangos, grep); no releas ficheros ya vistos. Salida de comandos en modo quiet o con `| tail`.
- Al cerrar una tarea grande, sugiere `/clear` antes de empezar otra no relacionada.
- Antes de mergear o dar por bueno un push: comprobar CI/checks (format, lint) en verde.

## Formato de salida

- Conclusión primero, luego el porqué, luego detalles solo si sirven (Minto).
- 7 Cs: claro, concreto, correcto, completo, conciso, coherente, cortés. Sin intros, relleno ni repeticiones.
- Lenguaje llano (ISO 24495-1): relevante, fácil de encontrar, comprensible a la primera, accionable (siguiente paso, comandos, ejemplos).
