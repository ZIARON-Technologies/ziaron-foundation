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
