# Ingeniería

Esta sección define los principios, estándares y prácticas de ingeniería de ZIARON Technologies, incluyendo calidad de código, convenciones, Git Flow, revisiones, pruebas, documentación y mantenibilidad.

---

## Principios

1. Arquitectura primero.
2. Calidad antes que velocidad.
3. Interfaces para desacoplar.
4. Componentes reutilizables.
5. Código mantenible.
6. Documentar antes de desarrollar.

---

## Forma de trabajo (vigente desde InvoiceSystemPE)

Aplica a todos los productos y a cualquier persona o agente que trabaje en ellos.

1. **Paso a paso.** Primero lo funcional y luego la infraestructura. Se termina un paso, Wilmer lo prueba y solo con
   su confirmación se pasa al siguiente. Decisiones que afecten costo, seguridad o datos se preguntan antes.
2. **Trabajo local.** Se trabaja sobre la copia local de Wilmer (`D:\GIT\ZIARON Technologies\<repo>`), para que vea
   los cambios al instante en el working tree.
3. **Sin commits de los agentes.** Nada de commit, push ni pull request por cuenta propia: los cambios quedan en el
   working tree y se entregan **mensajes de commit sugeridos** por repo; Wilmer revisa cada archivo y hace el commit.
4. **Ramas (Git Flow simplificado).** `main` y `develop` protegidas (solo por PR). Cada etapa o tarea en
   `feature/<nombre>` creada **desde `develop`**, y solo después de que Wilmer pruebe e integre la anterior.
   `develop` → ambiente dev, `main` → test y, con aprobación, producción.
5. **Documentar.** Cada repo tiene `README.md` (qué es y cómo levantarlo), `CLAUDE.md` (reglas para desarrollar) y
   `docs/PENDIENTES.md` (única lista de pendientes y dudas). Las decisiones de empresa van en
   [decisiones](../12-decisions/README.md).

## Estándares de código

**.NET**
- Cero advertencias y cero mensajes del analizador (analizadores de .NET y SonarLint), con `-warnaserror` en el CI.
- La configuración va en cada `.csproj`: **sin** `.editorconfig`, `Directory.Build.props`, `global.json`,
  `dotnet-tools.json` ni `GlobalSuppressions.cs`. Supresiones puntuales con justificación en el código.
- Archivos `.cs` sin línea vacía al final; `using` agrupados (System primero); PascalCase / camelCase.
- Prácticas modernas de C#, explicando la sintaxis nueva. Listas: `[.. consulta]` cuando el tipo de destino es
  conocido y `.ToList()` con `var` (lo pide el analizador, IDE0305).
- Nullable deshabilitado: no usar el operador `!`.
- Nombres **neutrales**, que no amarren a un canal o proveedor (por ejemplo, no `Sms` ni `SegundoFactor`).
- SQL Server: nada de `nvarchar` ni tipos antiguos; tipos modernos. Una migración inicial mientras no haya
  producción.
- Textos y comentarios en español; evitar la palabra "todo" en comentarios (SonarLint la marca como `TODO`).

**Nombres**
- Carpetas y repositorios en inglés (`HardwareStoreSystem-API`, `03-products/hardware-store-system`); contenido,
  documentación y textos de la interfaz en español.
- Cada producto tiene un código interno de 3 letras (`isp`, `hss`, `ros`…) para Azure, presupuestos y etiquetas; ver
  [identidad de cada producto](../03-products/README.md#identidad-de-cada-producto).

**Angular**
- Standalone, `OnPush`, `inject()`, signals; ESLint sin errores; diseño por tokens (sin colores fijos).
- Comandos sin `npx`: `ng serve`, `ng build`, `ng test`, `npm install`.
- Probar en modo claro y oscuro y de 320 px a 4K.

**Seguridad**
- Nunca secretos en el repo, logs, URLs ni localStorage; nunca pedir secretos por chat. Local: user-secrets; nube:
  Key Vault.

---

## Estado

Forma de trabajo y estándares definidos y aplicados en InvoiceSystemPE (detalle por repo en sus `CLAUDE.md`). Los
productos nuevos los adoptan desde el inicio.
