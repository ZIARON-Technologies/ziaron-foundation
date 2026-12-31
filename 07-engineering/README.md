# Ingeniería

Esta sección define los principios, estándares y prácticas de ingeniería de ZIARON Technologies: forma de trabajo,
reglas de desarrollo, flujo de Git, versiones y peer review. **Aplica a todos los productos** y a cualquier persona o
agente (Claude, Codex) que trabaje en ellos. Lo propio de cada producto vive en su repositorio y se suma a esto.

---

## Principios

1. Arquitectura primero.
2. Calidad antes que velocidad.
3. Interfaces para desacoplar.
4. Componentes reutilizables.
5. Código mantenible.
6. Documentar antes de desarrollar.

---

## Documentos

| Documento | Qué define |
|---|---|
| [Reglas generales](development-rules/GENERALES.md) | Lo que todo código cumple: sin *hardcode*, comentarios, nombres, seguridad, pruebas y PR |
| [Reglas .NET](development-rules/DOTNET.md) · [Angular](development-rules/ANGULAR.md) · [SQL](development-rules/SQL.md) | Lo propio de cada tecnología |
| [Peer review](PEER-REVIEW.md) | Cómo se revisa cada PR: solo lo que cambia, resultado por regla y veredicto |
| [Flujo de Git](FLUJO-GIT.md) | Ramas, pull requests, formas de integrar, versiones y roles |
| [Despliegue y operación](../09-devops/DESPLIEGUE-Y-OPERACION.md) | Ambientes, rollback, alertas y emergencias |

---

## Forma de trabajo

1. **Paso a paso.** Primero lo funcional y luego la infraestructura. Se termina un paso, Wilmer lo prueba y solo con
   su confirmación se pasa al siguiente. Decisiones que afecten costo, seguridad o datos se preguntan antes.
2. **Trabajo local.** Se trabaja sobre la copia local de Wilmer (`D:\GIT\ZIARON Technologies\<repo>`), para que vea
   los cambios al instante en el working tree.
3. **Sin commits de los agentes.** Nada de commit, push ni pull request por cuenta propia: los cambios quedan en el
   working tree y se entregan **mensajes de commit sugeridos** por repo; Wilmer revisa cada archivo y hace el commit.
4. **Ramas y versiones** según el [flujo de Git](FLUJO-GIT.md). Una rama nueva sale **desde `develop`** y solo después
   de que Wilmer pruebe e integre la anterior.
5. **Reglas antes de programar.** Personas y agentes leen las reglas de desarrollo (globales y del producto) antes de
   escribir código; todo PR pasa por el [peer review](PEER-REVIEW.md).
6. **Documentar.** Cada repo tiene `README.md` (qué es y cómo levantarlo), `CLAUDE.md` (contexto y convenciones para
   desarrollar), `docs/REGLAS-DESARROLLO.md` (reglas propias del producto) y `docs/PENDIENTES.md` (única lista de
   pendientes y dudas). Las decisiones de empresa van en [decisiones](../12-decisions/README.md).

## Nombres

- **Todo el código en inglés** (decisión 28): clases, métodos, variables, archivos, carpetas, rutas de la API y de
  pantallas, tablas, columnas, claves de configuración y campos JSON; un solo idioma por nombre, sin mezclar
  ([GEN-04](development-rules/GENERALES.md)). Se permiten marcas y siglas (`Azure`, `Sunat`, `Ruc`, `Igv`). Los
  términos del dominio salen del glosario de cada producto.
- **Lo que lee una persona va en su idioma**: los textos de la interfaz, los mensajes y los correos se obtienen por
  clave e idioma ([GEN-10](development-rules/GENERALES.md)), con códigos BCP 47 (`es-PE` por defecto, `es-CL`,
  `en-US`). La documentación, los comentarios y los commits siguen en español.
- Carpetas y repositorios en inglés (`HardwareStoreSystem-API`, `03-products/hardware-store-system`).
- Cada producto tiene un código interno de 3 letras (`isp`, `hss`, `ros`…) para Azure, presupuestos y etiquetas; ver
  [identidad de cada producto](../03-products/README.md#identidad-de-cada-producto).

## Herramientas comunes

- .NET: analizadores de .NET y SonarLint; comandos `dotnet build`, `dotnet test`.
- Angular: ESLint (con reglas de Angular y accesibilidad) y Prettier; comandos sin `npx` (`ng serve`, `ng build`,
  `ng test`, `ng lint`, `npm install`).
- Secretos: user-secrets en la PC y Key Vault en la nube; nunca en el repo, logs, URLs ni localStorage, y nunca se
  piden por chat.

---

## Estado

Reglas globales, peer review y flujo de Git definidos el 29/12/2026 (decisiones 21 a 24). Los controles automáticos y
la revisión con IA se activan en la Fase 6 del [plan de despliegue](../08-infrastructure/PLAN-DESPLIEGUE-AZURE.md).
