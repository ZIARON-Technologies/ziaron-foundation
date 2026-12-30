# Reglas generales

Aplican a todo archivo de código de cualquier producto, además de las de su tecnología. Cómo se revisan y cómo se
marca cada resultado: [peer review](../PEER-REVIEW.md).

**Verificación:** *Auto* = compilador, analizador, lint, prueba o control del flujo (sin interpretación); *IA* =
revisión automática con IA; *Persona* = el revisor del PR.

## Código

| Código | Regla | Nivel | Verificación |
|---|---|---|---|
| GEN-01 | Compila sin errores y sin advertencias; las pruebas pasan. | Obligatoria | Auto |
| GEN-02 | **Sin valores escritos a mano** (*hardcode*): textos para el usuario, URLs, rutas, plazos, límites, códigos de negocio y claves van en configuración o en una **constante con nombre**, nunca sueltos en la lógica ni en una variable común. Se permiten valores obvios (`0`, `1`, `""`). | Obligatoria | Auto + IA |
| GEN-03 | **Comentarios:** cada método o función, y cada tipo público, tiene un comentario que dice para qué sirve; los bloques no evidentes, un comentario breve de **por qué**. No se comenta cada línea ni se repite el nombre del método. | Obligatoria | Auto + IA |
| GEN-04 | Nombres claros, en español y **neutrales** (no atados a un canal, proveedor o caso: `IEnvioMensajes`, no `ISms`). | Obligatoria | IA |
| GEN-05 | Sin código muerto: ni variables o funciones sin uso, ni código comentado. | Obligatoria | Auto |
| GEN-06 | Sin llamadas lentas (base de datos, red, archivos) dentro de ciclos ni en la condición de un `if`: el resultado se obtiene antes, en una variable con nombre. Métodos en memoria (`Any`, `Count`, `Contains`, `includes`, `isEmpty`, `TryParse`…) sí se permiten. | Obligatoria | IA |
| GEN-07 | Validaciones primero y luego el caso normal; condiciones simples y legibles. | Recomendada | IA |
| GEN-08 | Funciones cortas y con pocos parámetros (hasta 7; si son un mismo concepto, agruparlos en un tipo con significado). | Recomendada | Auto + IA |

## Seguridad

| Código | Regla | Nivel | Verificación |
|---|---|---|---|
| SEG-01 | Ningún secreto en el código, en la configuración del repo ni en el historial (contraseñas, claves, tokens, certificados). | Obligatoria | Auto (escaneo de secretos) |
| SEG-02 | En logs, trazas, auditoría, URLs y almacenamiento del navegador nunca van tokens, contraseñas, códigos de verificación, datos de tarjeta ni cuerpos de peticiones. | Obligatoria | IA |
| SEG-03 | Toda entrada del usuario se valida en el servidor; el frontend solo ayuda. | Obligatoria | IA |
| SEG-04 | Operaciones con dinero o con entes externos (emitir, anular, pagar) son **idempotentes** y resisten el doble clic y la concurrencia. | Obligatoria | IA + Persona |

## Pruebas

| Código | Regla | Nivel | Verificación |
|---|---|---|---|
| PRU-01 | Lo nuevo o corregido tiene su prueba: una regla de negocio o un error corregido se cubre con una prueba que fallaría sin el cambio. | Obligatoria | IA + Persona |
| PRU-02 | Las pruebas no dependen de servicios externos reales ni del orden de ejecución. | Obligatoria | IA |

## Pull request

| Código | Regla | Nivel | Verificación |
|---|---|---|---|
| PR-01 | Título con su tipo y que coincida con la rama ([flujo de Git](../FLUJO-GIT.md)); `!` si rompe un contrato. | Obligatoria | Auto + IA |
| PR-02 | La rama cumple su propósito. Un `fix/*` o `hotfix/*` **puede** mover código, optimizar o reestructurar lo necesario para resolver el error (por ejemplo, juntar consultas de un ciclo en una sola), pero **no agrega funcionalidad nueva** visible para el usuario o para la API (pantallas, campos, endpoints). | Obligatoria | IA + Persona |
| PR-03 | **No rompe un contrato** existente (rutas, campos, tipos, códigos de respuesta) sin `!` en el título y aprobación del Release Manager. Agregar algo opcional sí se permite. | Obligatoria | IA |
| PR-04 | Resuelve lo que pide su issue y no mezcla cambios ajenos; los cambios visuales llevan capturas. | Obligatoria | Persona |
