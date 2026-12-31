# Flujo de Git, pull requests y versiones

Aplica a todos los repositorios de ZIARON. Es **GitFlow simplificado**: encaja con los tres ambientes (dev, test y
prod) y deja cada versión identificada.

## Ramas

| Rama | Para qué | Sale de | Se integra en | Título del PR | Versión |
|---|---|---|---|---|---|
| `main` | Lo que está en test y en producción | — | — | — | Cada integración es una versión |
| `develop` | Lo integrado, desplegado en dev | — | — | — | Versión preliminar (`1.5.1-alpha.N`) |
| `feature/<issue>-<descripcion>` | Funcionalidad nueva o mejora | `develop` | `develop` | `feat:` | Sube MINOR (1.4.x → 1.5.0) |
| `fix/<issue>-<descripcion>` | Corrección encontrada en dev o test | `develop` | `develop` | `fix:` o `perf:` | Sube PATCH (1.4.0 → 1.4.1) |
| `hotfix/<issue>-<descripcion>` | Corrección urgente de producción | `main` | `main` y `develop` | `fix:` o `perf:` | Sube PATCH |
| `refactor/<issue>-<descripcion>` | Reordenar código sin cambiar lo que hace | `develop` | `develop` | `refactor:` | Sube PATCH |
| `chore/<issue>-<descripcion>` | Mantenimiento: paquetes, configuración, herramientas de compilación | `develop` | `develop` | `chore:` | Sube PATCH |
| `docs/<issue>-<descripcion>` | Solo documentación (`*.md`) | `develop` | `develop` | `docs:` | No genera versión |

- **Regla de la versión:** todo lo que cambia lo que se despliega (código, configuración, paquetes) genera versión;
  solo `docs:`, `test:` y `ci:` (documentación, pruebas y flujos de GitHub) no la generan, porque no cambian lo que
  corre. Si en una versión hay varios tipos, manda el mayor (un `feat:` y dos `fix:` → MINOR).
- **Cambio que rompe:** `feat!:` o `fix!:` (con `!`) sube MAJOR (1.x → 2.0.0): por ejemplo, cambiar una ruta o la forma
  de una respuesta que ya usan integradores. Solo con aprobación del Release Manager.
- **Hasta salir a producción** los productos están en `0.x`; el lanzamiento es la `1.0.0`.
- `<issue>` es el número del issue de GitHub que pide el cambio (`feature/42-campo-referencia-factura`).

## Pull requests

1. **Una rama por tarea**, corta (días, no semanas), siempre desde la rama indicada y actualizada.
2. **Título con su tipo y que coincida con la rama** (`feature/*` → `feat:`; `fix/*` y `hotfix/*` → `fix:` o `perf:`;
   `refactor/*` → `refactor:`…). Un control automático lo valida: si no coincide, el PR no se puede integrar.
3. **Peer review obligatorio** antes de aprobar: ver [peer review](PEER-REVIEW.md).
4. **Si el peer review o el revisor rechaza**, se corrige **en la misma rama** y se sube al mismo PR (no se crea otro):
   el PR se vuelve a revisar solo.
5. **Formas de integrar:**
   - `feature/*`, `fix/*`, `refactor/*`, `chore/*`, `docs/*` → `develop`: **Squash and merge** (un commit por tarea, con
     el título del PR).
   - `develop` → `main` (PR de versión) y `hotfix/*` → `main`: **Create a merge commit**.
   - Después de cada pase a `main`, `main` se vuelve a integrar en `develop` de forma automática, para que no queden
     diferencias "fantasma" entre ramas.
6. **La rama se usa una sola vez y se borra al integrarse** (GitHub lo hace solo: "Automatically delete head
   branches"). Tras el squash, sus commits originales no están en `develop`: si se volviera a usar, Git mostraría
   como pendientes cambios ya integrados. El PR conserva para siempre sus commits y diferencias, y su botón
   "Restore branch" la recupera si hiciera falta consultarla.
7. **Después de integrar, todo cambio va en una rama nueva:** si el error aparece antes de producción, `fix/*` desde
   `develop`; si ya está en producción, `hotfix/*` desde `main`. Un rollback no necesita la rama: solo devuelve el
   tráfico a la versión anterior, y la corrección sale como versión nueva.

## Migraciones de base de datos

Todo el equipo desarrolla contra la **base de dev compartida** (`InvoiceSystemPE` en `sql-zrn-dev`). Las ramas **sin** migración (la
mayoría) no siguen nada especial. Las ramas **con** migración siguen el **turno de migración**:

| Paso | Qué hace el desarrollador |
|---|---|
| 1. Pide el turno | Avisa en el canal del equipo: "Tomo el turno de migración: agrego la tabla X". **Solo una persona tiene el turno a la vez**; si otra lo tiene, espera. |
| 2. Aplica y prueba | Aplica su migración en la base de dev (`dotnet ef database update`) y prueba. Para corregirla: la revierte (`dotnet ef database update <migración anterior>`), la quita (`dotnet ef migrations remove`), la regenera y la vuelve a aplicar. Si a alguien del equipo le falla algo por su cambio, la revierte de inmediato. |
| 3. Revierte antes del PR | Con la rama lista, **revierte su migración en la base**, que vuelve a quedar igual que `develop`. En la rama deja **una sola migración** con el cambio final, aunque durante el desarrollo haya generado varias. |
| 4. PR e integración | El PR pasa el peer review y, al integrarse, **el despliegue aplica la migración** en dev. Desde ahí es oficial. |
| 5. Libera el turno | Avisa: "Turno libre". |

Reglas de apoyo:

- **Borrar, renombrar o cambiar el tipo** de una columna se hace en dos PR: primero el código deja de usarla y luego
  otra migración la elimina ([SQL-07](development-rules/SQL.md)). Así nunca rompe el código de los demás.
- **Una sola migración por rama** ([SQL-09](development-rules/SQL.md)), validada por el CI.
- **Integración una por una:** la protección de `develop` exige que la rama esté al día antes de integrar. Si otra
  migración entró antes, se trae `develop` y se regenera la migración encima.
- **Nunca se edita una migración ya integrada**: cualquier cambio posterior es una migración nueva en otra rama.
- **Si algo sale mal**, lo revierte quien tiene el turno. Si la base quedó desalineada y no se sabe por qué, se
  reconstruye: base nueva, el despliegue aplica las migraciones de `develop` y se cargan las semillas.

## Protección de ramas en GitHub

Cada repositorio tiene el ruleset **"Proteger ramas principales"** sobre `main` y `develop`. La plantilla está en
`ziaron-infrastructure/github/rulesets/proteger-ramas-principales.json` y se importa en **Settings → Rules → Rulesets
→ New ruleset → Import a ruleset**.

| Regla | Para qué |
|---|---|
| Restrict deletions | Nadie puede borrar las ramas principales |
| Block force pushes | Nadie puede reescribir su historial |
| Require a pull request before merging | Todo cambio entra por PR, integrado con squash o merge commit (sin rebase). Aprobaciones requeridas: **0** mientras haya una sola persona (GitHub no deja aprobar el PR propio); **1** desde que entra el primer colaborador |
| Require status checks to pass | Se agrega en la fase 6: build, pruebas, título del PR y peer review con IA |

**Limitación vigente:** en repositorios privados, GitHub solo **hace cumplir** los rulesets con el plan **GitHub
Team** (el ruleset aparece con un ícono naranja y el aviso "won't be enforced"). Mientras la organización esté en el
plan gratuito, las reglas son un acuerdo: no se sube directo a `main` ni a `develop`. Se pasa a GitHub Team cuando
entre el primer colaborador o se activen los flujos de la fase 6, lo que ocurra primero.

## Versiones

- **La versión no se escribe en ningún archivo** (ni `.csproj`, ni `AssemblyInfo`, ni `package.json` a mano): es una
  **etiqueta de Git** (`v1.5.0`) en el commit de `main`.
- **Cómo se calcula:** cuando `develop` tiene cambios listos, un flujo de GitHub abre el **PR de versión** hacia
  `main` con la versión propuesta (según los tipos de los PR desde la última etiqueta) y la lista de cambios. El
  Release Manager la revisa y puede corregirla. Al aceptarlo se crea la etiqueta y la *Release* de GitHub con sus
  notas, y se despliega a test.
- **Al compilar** (.NET con MinVer; Angular leyendo la etiqueta en el flujo) cada ensamblado, imagen (`isp/api:1.5.0`)
  y pantalla lleva esa versión, y `/api/health` la informa. Desde `develop` y ramas de trabajo sale como preliminar
  (`1.5.1-alpha.0.3`), en la nube y en la PC por igual.
- **Cada repositorio lleva su propia versión** (la API y el frontend cambian a ritmos distintos).
- Entre proyectos de una misma solución no hay paquetes ni versiones que sincronizar (`ProjectReference`). Si algún
  día dos productos comparten una librería, irá en su propio repo y se publicará en GitHub Packages con el mismo
  esquema (preliminar desde `develop`, estable desde `main`).

## Roles

| Rol | Qué hace | Hoy |
|---|---|---|
| Revisor | Revisa el código de cada PR (además del peer review automático) y lo aprueba | Wilmer |
| Release Manager | Aprueba el PR de versión (`develop` → `main`), el pase a producción y los scripts de emergencia | Wilmer |
