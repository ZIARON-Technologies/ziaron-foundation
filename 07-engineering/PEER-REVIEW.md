# Peer review

Toda modificación de código pasa por un peer review **antes** de integrarse. Es automático (controles y revisión con
IA) y lo completa una persona. Aplica a todos los repositorios de ZIARON.

## Qué se revisa

- **Solo lo que cambia el PR:** las diferencias contra la rama destino. El código que ya existía y no se tocó **no se
  revisa ni se observa**, aunque no cumpla una regla.
- **Cada archivo modificado**, con las reglas de su tecnología:
  - [Generales](development-rules/GENERALES.md): todo archivo de código.
  - [.NET](development-rules/DOTNET.md), [Angular](development-rules/ANGULAR.md) y [SQL](development-rules/SQL.md).
  - Las **reglas propias de cada producto**, en su repositorio (`docs/REGLAS-DESARROLLO.md`).
- **Fuera de la lista** (no tienen reglas de estilo): archivos de proyecto y de configuración (`.csproj`,
  `appsettings*.json`, `package.json`, `angular.json`…), documentación (`*.md`) y código generado. Igual pasan por la
  compilación, las pruebas y la búsqueda de secretos: una clave escrita en un `appsettings.json` se rechaza igual.

## Las tres capas

| Capa | Qué revisa | Cómo |
|---|---|---|
| 1. Controles automáticos | Compilación, analizadores (0 advertencias), lint y formato, pruebas, migraciones, secretos, título del PR | GitHub Actions; ✅ o ❌ sin interpretación |
| 2. Revisión con IA | Las reglas que piden criterio (arquitectura, contratos, nombres claros, que la rama cumpla su propósito…) | Claude (API de Anthropic) sobre el diff, con estas reglas; deja la tabla en el PR |
| 3. Persona | Que el cambio resuelva lo que se pidió y tenga sentido | El revisor aprueba el PR |

Con una capa en rojo, el PR no se puede integrar.

## Resultado de cada regla

Tres resultados, iguales para reglas obligatorias y recomendadas:

| Resultado | Cuándo | Qué se escribe |
|---|---|---|
| ✅ **Cumple** | La regla aplica al cambio y se cumple | Nada |
| ❌ **No cumple** | La regla aplica al cambio y no se cumple | Comentario y acción correctiva |
| ➖ **No aplica** | El cambio no toca lo que la regla revisa | Motivo breve |

**No aplica** es por categoría: si se agregó un procedimiento almacenado, sus reglas se marcan Cumple o No cumple, y
las de triggers, índices o jobs (que el cambio no toca) se marcan No aplica.

**Veredicto del PR:**

- **Aprobado:** ninguna regla **obligatoria** en No cumple. Si alguna **recomendada** quedó en No cumple, se integra
  igual y su comentario queda a la vista para corregirlo en el mismo PR o anotarlo como issue.
- **Rechazado:** al menos una obligatoria en No cumple. No se puede integrar hasta corregirla en la misma rama.

**Excepción justificada:** si una regla no puede cumplirse, el código lleva el motivo junto al punto (comentario o
`[SuppressMessage(..., Justification = "...")]`). La revisión la acepta como Cumple si el motivo es válido; si no, la
decide el revisor.

## Formato en el PR

Un bloque por archivo, solo con las reglas que le corresponden:

| Regla | Resultado | Comentario | Acción correctiva |
|---|---|---|---|
| NET-02 | ✅ Cumple | | |
| NET-05 | ❌ No cumple | `"Pendiente"` escrito en `EmisionService.cs:120` | Usar la constante `EstadosEnvio.Pendiente` |
| NET-10 | ❌ No cumple (recomendada) | Tres `if` sobre `tipo` | Considerar un `switch` |
| SQL-02 | ➖ No aplica | No toca migraciones | |

El PR, con sus controles, el comentario de la revisión y la aprobación, queda como evidencia permanente (con fecha y
autor). Si un cliente o una auditoría lo pide, el flujo adjunta la tabla a la *Release* como `peer-review-<PR>.md`.

## Antes de programar

Las personas y los agentes (Claude, Codex) leen estas reglas **antes** de escribir código: así el código nace
cumpliendo y la revisión casi nunca rechaza. Cada repositorio lo indica en su `CLAUDE.md`.
