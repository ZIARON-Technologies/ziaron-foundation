# Plan de despliegue en Azure: ambientes, dominios y pase a producción

> Estado: **decisiones de la Fase 0 tomadas** (27/12/2026; ver abajo y [decisiones](../12-decisions/README.md)).
> Aún no se creó ningún recurso de la aplicación. Donde este documento diga otra cosa, mandan las decisiones.

## Decisiones tomadas (27/12/2026)

| Tema | Decisión | Por qué |
|---|---|---|
| Frontend de la aplicación | **Azure Container Apps**, junto a la API (imagen nginx). Vercel solo para la landing | Mismo dominio que la API (la sesión usa cookie host-only), un solo proveedor y rollback por revisiones |
| Ambientes en la nube | **dev, test y prod** | `develop` → dev (automático), `main` → test (automático), test → prod (con aprobación) |
| Región | **East US 2** | Todos los servicios, precio más bajo; ~100 ms desde Lima es suficiente para la facturación |
| Suscripciones | **Una sola por ahora** (`ziaron`), con grupos de recursos por ambiente y un presupuesto con alertas para cada grupo | Más simple de administrar mientras ZIARON es una persona; se separa `prod` en su propia suscripción cuando haya equipo o clientes que lo justifiquen |
| DNS | Se queda en **Vercel** (opción A de la sección 4) | Cero riesgo para la landing y el correo; Azure solo pide registros CNAME/TXT |
| Docker en la PC | **No** se usa `docker compose` local: el desarrollo sigue con Visual Studio (API y Worker) y `ng serve` | Los Dockerfiles solo los usa GitHub Actions para construir las imágenes de la nube |

**Uso del ambiente dev:** recibe automáticamente lo que entra a `develop`. La base de dev **no se edita a mano**:
toda modificación de tablas entra por una migración de EF Core en un pull request, y el despliegue la aplica. Cada
desarrollador trabaja con su propia base local; dev sirve para probar juntos lo integrado, no para experimentar.

**Rollback:** cada despliegue crea una *revisión* nueva de Container Apps. El tráfico pasa a ella solo si responde
sana (`/api/health` y la página de inicio); si falla, el tráfico sigue en la revisión anterior y el flujo de GitHub
queda en rojo. Volver a una versión anterior en producción es mover el tráfico a la revisión previa (un clic o un
flujo manual), sin recompilar. Las migraciones se escriben compatibles hacia atrás (agregar antes de quitar) para
que la versión anterior siga funcionando con la base nueva.

Este plan sirve para **toda ZIARON**, no solo para la facturación electrónica. El primer producto en desplegarse es
InvoiceSystemPE (API + Worker + frontend); el segundo producto previsto es el sistema para ferreterías y después vendrán
más. Por eso todo se organiza en dos capas:

- **Plataforma ZIARON (compartida):** cuenta de Azure, suscripciones, dominio, DNS, correo de los sistemas, registro de
  imágenes, monitoreo y los entornos donde corren los contenedores.
- **Productos:** cada uno con sus propios recursos por ambiente (base de datos, secretos, archivos, apps), creados con
  la misma plantilla. Agregar un producto nuevo es repetir la plantilla, no inventar otra vez la infraestructura.

---

## 1. Principios (para no sufrir más adelante)

1. **Todo como código (Bicep).** Ningún recurso se crea "a mano" en el portal salvo la cuenta, las suscripciones y el
   primer acceso. Si mañana hay que mover algo de región, de suscripción o de proveedor, se vuelve a desplegar el código.
2. **Contenedores.** API, Worker y frontend se empaquetan como imágenes Docker: corren igual en tu PC, en Azure o en
   otro proveedor. Esto también evita depender de que el servicio de Azure ya soporte la versión de .NET que usamos
   (hoy .NET 11): la versión va dentro de la imagen.
3. **Una imagen, tres ambientes.** Se compila una sola vez; la misma imagen pasa de desarrollo a pruebas y a producción.
   Lo único que cambia entre ambientes es la configuración (variables de entorno y Key Vault).
4. **Cero secretos en el código ni en GitHub.** Las apps usan *identidades administradas* para entrar a SQL, Key Vault y
   Storage (sin contraseñas). GitHub despliega con OIDC (identidad federada), sin claves guardadas.
5. **Nombres neutrales y con convención.** Los recursos no llevan el nombre comercial del producto (puede cambiar),
   sino un código corto. Ver la sección 5.
6. **Costos visibles desde el día uno.** Presupuestos con alertas por suscripción y etiquetas en cada recurso.
7. **Portabilidad.** Nada de URLs fijas en el código; el frontend y la API se hablan por la misma URL relativa
   (`/api/`); el DNS apunta con CNAME, así que cambiar el destino es cambiar un registro.

---

## 2. Los tres ambientes

| | **Desarrollo (dev)** | **Pruebas / certificación (test)** | **Producción (prod)** |
|---|---|---|---|
| Para qué | Integrar lo que se termina en `develop` y probar contra servicios reales de prueba | Validar una versión candidata antes de salir: lo que pasa aquí es lo que sale | Clientes reales |
| Quién lo usa | Tú (y futuros desarrolladores) | Tú, testers, clientes piloto | Clientes |
| Se despliega | Solo, al hacer merge a `develop` | Solo, al hacer merge a `main` (versión candidata) | **Con tu aprobación** en GitHub, la misma imagen que pasó por pruebas |
| SUNAT | Beta | Beta | Producción |
| Pagos (Izipay) | Sandbox | Sandbox | Producción (cuando se valide) |
| Correo | Dominio de prueba de Azure (`…azurecomm.net`) | Dominio de prueba de Azure | `notificaciones.ziaron.com` |
| Base de datos | Azure SQL serverless (oferta gratuita) | Azure SQL serverless (oferta gratuita) | Azure SQL serverless sin pausa automática |
| Contenedores | Escalan a cero cuando no se usan | Escalan a cero | Mínimo 1 réplica (sin "arranque en frío") |
| Datos | Falsos | Falsos o anonimizados, nunca copiados de producción | Reales |

Además, **tu PC sigue siendo el "ambiente local"**: `dotnet run`, `ng serve`, correo en carpeta local y tu SQL Server.
El ambiente dev de Azure no lo reemplaza; sirve para probar lo que ya está integrado en `develop`.

### Ramas y flujo de despliegue

Se mantiene tu flujo actual (ramas protegidas, todo entra por pull request):

```
feature/*  ──PR──▶  develop  ──(auto)──▶  dev
                       │
                       └──PR──▶  main  ──(auto)──▶  test  ──(tu aprobación)──▶  prod
```

- Cada merge a `main` genera una versión (etiqueta `vX.Y.Z`) y la imagen correspondiente.
- Producción nunca recompila: promueve la imagen exacta que pasó por pruebas.
- Una corrección urgente (`hotfix/*`) sale de `main`, pasa por test y vuelve a `develop`.

---

## 3. Arquitectura propuesta para InvoiceSystemPE

```mermaid
flowchart LR
  U[Usuario] -->|https://invoicesystem.ziaron.com| W
  subgraph CAE[Container Apps Environment - un ambiente]
    W[ui: nginx con el Angular compilado] -->|/api/* red interna| A[api: ASP.NET Core]
    K[worker: emisión, reintentos, correos]
    J[migraciones: Container Apps Job]
  end
  A --> SQL[(Azure SQL)]
  K --> SQL
  J --> SQL
  A --> ST[(Blob Storage: XML, CDR, PDF, constancias, llaves Data Protection)]
  K --> ST
  A --> KV[Key Vault: JWT, certificados PFX, clave SOL, claves de pago]
  K --> KV
  A --> ACS[Azure Communication Services: correo]
  K --> ACS
  K --> SUNAT[SUNAT beta / producción]
  A --> AI[Application Insights]
  K --> AI
```

**Por qué así:**

- **Azure Container Apps (plan de consumo)** para `ui`, `api` y `worker`. Cobra por segundo de uso y puede escalar a
  cero en dev y test. Los primeros 180,000 vCPU-segundos, 360,000 GiB-segundos y 2 millones de solicitudes por
  suscripción al mes son gratis (verificado en la documentación de precios, diciembre 2026).
- **Frontend y API en el mismo dominio.** Ya es una regla del proyecto (la cookie de sesión). El contenedor `ui`
  (nginx) entrega el Angular y reenvía `/api/` a la API por la red interna; la API no queda expuesta a internet por
  separado.
  - Se descartó Azure Static Web Apps con "backend enlazado": también da el mismo dominio, pero
    la duración máxima de cada solicitud a la API es de 45 segundos, poco para emisiones lentas de SUNAT o
    la carga de constancias.
- **Worker** como app aparte con 1 réplica fija (necesita estar siempre activo para la cola de emisión y los correos).
  En dev y test puede apagarse fuera de horario.
- **Migraciones** como *Container Apps Job*: se ejecuta antes de cada despliegue, con identidad administrada, dentro de
  la red de Azure (no hay que abrir el firewall de SQL a GitHub).
- **Azure SQL serverless.** Cada suscripción puede tener hasta 10 bases con la oferta gratuita: 100,000
  vCore-segundos de cómputo, 32 GB de datos y 32 GB de backup al mes por base, sin vencimiento. Alcanza para dev
  y test de varios productos. En producción se pasa a serverless pagado (o a un elastic pool cuando haya varios
  productos).
- **Blob Storage** reemplaza la carpeta local de archivos (`Almacenamiento:RutaLocal`) y guarda las llaves de Data
  Protection compartidas entre API y Worker (la API ya soporta `ProteccionDatos:UrlBlobLlaves` y `UrlLlaveKeyVault`).
- **Key Vault** para todo secreto (la API ya tiene `AlmacenSecretosKeyVault` para los certificados y la clave SOL).
- **Application Insights + Log Analytics** (la API ya emite OpenTelemetry).

### Cambios que necesita el código antes de desplegar

| Cambio | Repo | Notas |
|---|---|---|
| Dockerfile de `api` y de `worker` | API | Multi-etapa, imagen *chiseled*/no-root, usuario sin privilegios |
| Dockerfile de `ui` (nginx) con proxy de `/api/` y la CSP | UI | La CSP ya está en `index.html`; revisar cabeceras en nginx |
| Transporte de correo **Azure Communication Services** | API | Junto a `CarpetaLocal`; nombre neutral (p. ej. `TransporteCorreo.Azure`) |
| Almacenamiento en **Blob** (`IAlmacenamientoArchivos`) | API | Hoy solo existe `AlmacenamientoLocal` |
| Conexión a SQL con identidad administrada | API | `Authentication=Active Directory Default` en la cadena; sin usuario/contraseña |
| Configuración por variables de entorno | API/UI | `appsettings.Staging.json` / `Production.json` sin secretos; el resto en Key Vault |
| Bundle de migraciones EF Core | API | `dotnet ef migrations bundle` → imagen del Job |
| `ProxyInverso` con la red de Container Apps | API | Para la IP real del cliente y los límites de peticiones |
| Health checks separados | API | Ya existe `/api/health` (la aplicación responde); agregar `/api/health/ready` (llega a SQL, Key Vault y Storage) |
| Límite de peticiones distribuido | API | Solo si producción usa más de 1 réplica de la API |

Ninguno de estos cambios conecta servicios reales por sí solo: se prueban en local y en dev.

---

## 4. Dominios y subdominios

El dominio `ziaron.com` está registrado en **Vercel**, donde vive la landing. Propuesta:

| Nombre | Apunta a | Para qué |
|---|---|---|
| `ziaron.com`, `www.ziaron.com` | Vercel | Landing (sin cambios) |
| `invoicesystem.ziaron.com` | Container Apps (prod) | InvoiceSystemPE producción |
| `invoicesystem.test.ziaron.com` | Container Apps (test) | Pruebas / certificación |
| `invoicesystem.dev.ziaron.com` | Container Apps (dev) | Desarrollo |
| `hardwarestore.ziaron.com` (+ `.test` y `.dev`) | Container Apps | Segundo producto (cuando exista) |
| `notificaciones.ziaron.com` | Azure Communication Services | Remitente de los correos de los sistemas (`no-responder@notificaciones.ziaron.com`) |
| `status.ziaron.com` | (futuro) | Página de estado |
| `docs.ziaron.com` | (futuro) | Documentación pública / API |
| `api.ziaron.com` | (futuro) | API pública para integradores, cuando se ofrezca |

Criterios:

- **Patrón `<producto>.<ambiente>.ziaron.com`**, con producción sin ambiente. Cada ambiente es un host distinto, así
  que las cookies no se mezclan (la cookie de sesión debe seguir siendo *host-only*, sin atributo `Domain`).
- **El subdominio es el nombre del producto** (`invoicesystem`, `hardwarestore`), en minúsculas y sin guiones, para
  que se lea como un producto que se vende y no como un sistema interno (decisión del 30/12/2026, reemplaza
  `facturacion`/`ferreteria`). Si el nombre comercial cambia o el producto paga su **dominio propio**
  (`invoicesystem.pe`, por ejemplo), se agrega como dominio adicional sin romper el anterior.
- **Crecimiento:** cada producto usa 3 registros DNS (uno por ambiente). No tienen costo y se declaran como código al
  crear el producto, así que 50 o 100 productos no se administran a mano.
- **Correo en un subdominio propio** (`notificaciones.`): protege la reputación de `ziaron.com` y no choca con el
  correo de personas (Microsoft 365, `contacto@ziaron.com`) cuando se contrate.
- La lista "Subdominios previstos" de [08-infrastructure](README.md) (`app.`, `billing.`, `auth.`…) queda reemplazada
  por esta. `app.ziaron.com` y `auth.ziaron.com` se reservan para un futuro portal y una cuenta ZIARON única entre
  productos (no se necesitan ahora).

**Dónde vive el DNS (decidido el 27/12/2026: opción A):**

- **Opción A (recomendada para empezar):** se queda en Vercel. Solo se agregan registros CNAME/TXT para Azure. Cero
  riesgo para la landing.
- **Opción B (más adelante):** delegar el DNS a una zona de **Azure DNS** (los registros también quedan como código en
  Bicep). El dominio sigue registrado en Vercel; se cambian los *nameservers* y se recrea el registro de la landing. Hacerlo
  en un momento tranquilo y con todos los registros copiados antes.

---

## Bases de datos y acceso

Decidido el 30/12/2026.

**Un servidor de Azure SQL por ambiente**, con las bases de todos los productos de ese ambiente:

| Servidor | Bases | Quién cambia el esquema |
|---|---|---|
| `sql-zrn-dev` | `InvoiceSystemPE` (y la de cada producto futuro) | El despliegue, más la migración de quien tiene el [turno](../07-engineering/FLUJO-GIT.md#migraciones-de-base-de-datos) |
| `sql-zrn-test` | `InvoiceSystemPE` | Solo el despliegue |
| `sql-zrn-prod` | `InvoiceSystemPE` | Solo el despliegue, con aprobación |

- El servidor es un contenedor lógico y **no se cobra**; se cobra cada base. Separar los ambientes no cuesta más y
  cada uno tiene sus propios permisos, firewall y administradores.
- Azure exige que la base esté en el mismo grupo de recursos que su servidor, así que servidor y bases van en
  `rg-zrn-plataforma-<amb>`; el costo por producto se sigue con la etiqueta `producto`.
- **Las aplicaciones** (API, Worker, job de migraciones) se conectan con **identidad administrada**, sin usuario ni
  contraseña en la configuración.
- **Las personas** se conectan con su **cuenta de ZIARON** (Microsoft Entra, con MFA) desde SSMS, Visual Studio o
  Azure Data Studio. Sin usuarios SQL con contraseña. El firewall de `sql-zrn-dev` permite la IP de cada colaborador
  (paso del alta; se actualiza si su IP cambia). Al irse un colaborador, se desactiva su cuenta y pierde el acceso.
- **Desarrollo:** todo el equipo trabaja contra la base de dev compartida; no hay bases personales ni por rama. Los
  cambios de esquema siguen el protocolo de [turno de migración](../07-engineering/FLUJO-GIT.md#migraciones-de-base-de-datos).
- **Si la base de dev queda desalineada** y no se sabe por qué, se reconstruye: base nueva, el despliegue aplica las
  migraciones de `develop` y se cargan las semillas. En dev todo sale del código, no hacen falta backups.
- **Costo:** la oferta gratuita da unos 100 000 segundos de vCore al mes (unas 55 horas a la capacidad mínima). Con
  varias personas conectadas todo el día se agota antes de fin de mes: hay que elegir entre pausar la base hasta el
  mes siguiente o pagar el excedente (del orden de US$40–50 al mes con un equipo a jornada completa; confirmar con la
  calculadora de Azure en la fase 5). Revisar el presupuesto cuando entren colaboradores.
- **[Decidir]** Datos de prueba compartidos en dev: cuentas y empresas por colaborador, una cuenta común con varias
  empresas e historial, o ambas.

---

## 5. Organización en Azure y convención de nombres

### Cuenta, tenant y suscripciones

| Elemento | Propuesta |
|---|---|
| Tenant (Microsoft Entra ID) | Uno solo para ZIARON, con `ziaron.com` como dominio verificado (usuarios `nombre@ziaron.com`) |
| Administración | Tu usuario administrador con MFA obligatorio + una **cuenta de emergencia** (*break-glass*) guardada fuera de línea. No usar cuentas personales |
| Suscripción | **Una sola por ahora** (decisión del 27/12/2026): dev, test y prod de todos los productos, separados por grupos de recursos. Cuando haya equipo o clientes que lo justifiquen, producción pasa a su propia suscripción (`ziaron-prod`) moviendo sus grupos de recursos |
| Presupuestos | Uno general de la suscripción (`presupuesto-zrn-general`) y uno por producto (`presupuesto-zrn-<código>`, por ejemplo `presupuesto-zrn-isp`), con alertas al 50 %, 80 % y 100 % |
| Grupos de administración | No hacen falta todavía |

### Grupos de recursos

```
ziaron (una suscripción)
├── rg-zrn-compartido         (Container Registry y lo que usan todos los ambientes)
├── rg-zrn-correo             (Azure Communication Services: notificaciones.ziaron.com)
├── rg-zrn-plataforma-dev     (Container Apps environment y Log Analytics de dev)
├── rg-zrn-plataforma-test
├── rg-zrn-plataforma-prod
├── rg-zrn-isp-dev            (InvoiceSystemPE: SQL, Key Vault, Storage, apps)
├── rg-zrn-isp-test
├── rg-zrn-isp-prod
└── rg-zrn-hss-…              (Hardware Store System, cuando exista)
```

### Convención de nombres

`<tipo>-zrn-<producto>-<ambiente>` (abreviaturas de Microsoft Cloud Adoption Framework). Algunos servicios no aceptan
guiones o tienen límite de longitud, por eso el código de empresa (`zrn`) y de producto son cortos.

| Recurso | Ejemplo (facturación, prod) |
|---|---|
| Grupo de recursos | `rg-zrn-isp-prod` |
| Container Apps environment | `cae-zrn-prod` (compartido por los productos del ambiente) |
| Container App | `ca-zrn-isp-api-prod`, `ca-zrn-isp-worker-prod`, `ca-zrn-isp-ui-prod` |
| Job de migraciones | `caj-zrn-isp-migrar-prod` |
| SQL server / base | `sql-zrn-prod` / `InvoiceSystemPE`: la base se llama igual en todos los ambientes (ver [bases de datos](#bases-de-datos-y-acceso)) |
| Key Vault (máx. 24) | `kv-zrn-isp-prod` |
| Storage (sin guiones, máx. 24) | `stzrnispprod` |
| Application Insights | `appi-zrn-isp-prod` |
| Log Analytics | `log-zrn-prod` |
| Container Registry (sin guiones) | `crzrn` |
| Identidad administrada | `id-zrn-isp-prod` |

**Códigos de producto** (decisión del 27/12/2026): las **iniciales en inglés del nombre del producto**, 3 letras en
minúsculas; únicos y permanentes aunque cambie el nombre comercial. Lista completa en
[03-products](../03-products/README.md#identidad-de-cada-producto): `isp` (InvoiceSystemPE), `hss` (Hardware Store
System), `ros` (Restaurant OS), `idp` (Identity Platform) y `aip` (AI Platform). Lo compartido por toda la empresa
usa solo `zrn`.

**Etiquetas obligatorias** en todo recurso: `empresa=ziaron`, `producto=isp`, `ambiente=prod`,
`responsable=<tu correo>`, `costo=<producto>`. Con ellas se ve cuánto cuesta cada producto.

**[Decidir] Región.** Lo más cercano a Lima es **Chile Central** (Santiago), disponible de forma general desde
junio de 2025. Antes de elegirla, comprobar en "Productos disponibles por región" que estén Container Apps,
Azure SQL serverless (con la oferta gratuita), Key Vault y Container Registry. Si falta alguno, usar **East US 2**
(todos los servicios y precios más bajos) o Brazil South. Todos los recursos de un ambiente van en la misma región. Azure
Communication Services elige una *ubicación de datos* (geografía), no una región.

---

## 6. Paso a paso

Cada fase termina con algo verificable. El orden importa: no se despliega un producto sin la plataforma, ni se pasa a
producción sin pruebas.

### Fase 0 — Decisiones (1 sesión)

- [ ] Confirmar región, códigos de producto, subdominios y si el DNS se queda en Vercel.
- [ ] Registrar las decisiones en `12-decisions`.

### Fase 1 — Cuenta y gobierno (completada el 29/12/2026)

1. [x] Cuenta de Azure con el correo de ZIARON (`wgomezpr@ziaron.com`), en el tenant de `ziaron.com`.
2. [x] Microsoft Entra ID: dominio `ziaron.com` verificado, MFA para administradores (*Security defaults*) y cuenta de
       emergencia (`emergencia@ziaron.onmicrosoft.com`).
3. [x] Una sola suscripción, renombrada a **ziaron subscription** (decisión del 27/12/2026; `prod` se separa cuando
       haya equipo o clientes que lo justifiquen).
4. [x] Presupuesto **`presupuesto-zrn-general`**: US$30 al mes, alertas de costo real al 50 %, 80 % y 100 % y de costo
       previsto al 100 %, a `wgomezpr@ziaron.com` y un correo de respaldo, en español. Quedó en el ámbito de la cuenta
       de facturación (el portal no ofreció la suscripción): cubre todo lo que se cobre en Azure. Los presupuestos por
       producto (`presupuesto-zrn-<código>`) irán sobre sus grupos de recursos.
5. [x] Proveedores de recursos registrados: `Microsoft.App`, `Microsoft.Sql`, `Microsoft.KeyVault`, `Microsoft.Storage`,
       `Microsoft.OperationalInsights`, `Microsoft.Insights`, `Microsoft.ContainerRegistry`,
       `Microsoft.ManagedIdentity` y `Microsoft.Communication`.
6. [x] Microsoft Defender for Cloud en su nivel gratuito (viene activo).
7. [x] Recursos existentes revisados: solo `rg-zrn-correo` (Email Communication Service `ecs-zrn` con el dominio
       `notificaciones.ziaron.com` y Communication Services `acs-zrn`), ya con la convención de nombres y etiquetado
       (`empresa`, `producto=zrn`, `ambiente=compartido`, `responsable`, `costo`).

### Fase 2 — Repositorio de infraestructura

1. [x] Crear el repo `ziaron-infrastructure` en la organización de GitHub (lleva el nombre de la empresa porque es de
       la empresa, igual que `ziaron-foundation`).
2. [x] Estructura:
   ```
   bicep/
     platform/        (por ambiente: Log Analytics, entorno de Container Apps; registro de imágenes compartido)
     product/         (plantilla de cada producto: SQL db, Key Vault, Storage, identidad, apps, job)
     modules/         (piezas reutilizables)
     parameters/      (platform.dev.bicepparam, isp.dev.bicepparam, isp.test.bicepparam, …)
   .github/workflows/  (flujos reutilizables de despliegue para cualquier producto)
   docs/               (runbooks: restaurar backup, rotar secretos, revertir versión)
   ```
   Estado (30/12/2026): repositorio creado; plataforma de dev escrita (`bicep/platform`, `bicep/modules`) y desplegada.
   `product/`, `.github/workflows/` y `docs/` se crean en las fases 5 y 6.
3. [ ] Ramas `main` y `develop` protegidas con el ruleset de `github/rulesets` (hecho el 30/12/2026; GitHub lo hace
       cumplir al pasar a GitHub Team). Pendiente para la fase 6: `what-if` automático en cada PR.

### Fase 3 — Plataforma compartida

1. [x] Container Registry `crzrn` (plan Basic, sin usuario administrador) en `rg-zrn-compartido`. Creado el 30/12/2026.
2. [ ] Log Analytics por ambiente con **límite diario de ingesta** en dev y test (los logs son la sorpresa de costo más
       común). Dev: `log-zrn-dev` (30 días, 0.5 GB diarios), creado el 30/12/2026.
3. [ ] Container Apps environment por ambiente (`cae-zrn-dev`, `-test`, `-prod`), con perfil de consumo. Dev:
       `cae-zrn-dev` creado el 30/12/2026 (dominio por defecto `agreeableplant-3f19c6fb.eastus2.azurecontainerapps.io`).
4. [ ] Correo:
   - [ ] Email Communication Service + Communication Services en `noprod` con el **dominio administrado por Azure**
         (para dev y test, sin tocar el DNS).
   - [ ] En `prod`: dominio personalizado `notificaciones.ziaron.com`; copiar al DNS los registros de verificación,
         SPF y DKIM (2 registros); agregar **DMARC** (empezar con `p=none` y un correo de reportes, endurecer luego).
   - [ ] Remitente `no-responder@notificaciones.ziaron.com`, nombre visible "InvoiceSystem".
   - Estado (30/12/2026): `ecs-zrn` y `acs-zrn` ya existen en `rg-zrn-correo` (West US 2) con el dominio
     `notificaciones.ziaron.com` enlazado y verificado (dominio, SPF, DKIM y DKIM2). Falta el registro DMARC.
5. [ ] Identidades de despliegue para GitHub (una por ambiente) con credenciales federadas (OIDC), cada una solo con
       permisos sobre los grupos de recursos de su ambiente.

**Listo cuando:** los tres entornos existen y un correo de prueba sale desde el dominio de Azure.

### Fase 4 — Preparar el código de InvoiceSystemPE

Los cambios de la tabla de la sección 3, en una rama `feature/*` desde `develop` (como siempre), con pruebas:

1. [ ] Dockerfiles (`api`, `worker`, `ui`); sin `docker compose` local (decisión del 27/12/2026: la PC sigue con
       Visual Studio y `ng serve`).
2. [ ] Transporte de correo Azure y almacenamiento Blob.
3. [ ] Conexión a SQL por identidad administrada; configuración por variables de entorno.
4. [ ] Bundle de migraciones.
5. [ ] El CI actual sigue validando build y pruebas en cada PR; se agrega la construcción de imágenes.

**Listo cuando:** las tres imágenes se construyen en GitHub Actions y arrancan en dev.

### Fase 5 — Infraestructura del producto (dev → test → prod)

Con el módulo `bicep/producto` y los parámetros de cada ambiente:

1. [ ] Base `InvoiceSystemPE` en el servidor `sql-zrn-<amb>` (oferta gratuita en dev/test; ver
       [bases de datos](#bases-de-datos-y-acceso)). Administrador de SQL = grupo de Entra ID; sin usuarios
       con contraseña. Las identidades de `api`, `worker` y del job obtienen solo los permisos que usan.
2. [ ] Key Vault con RBAC, *soft delete* y **protección contra purga** (en prod). Secretos: `Jwt:Clave`, claves de
       pago, token de consulta RUC/DNI, cadena de conexión de ACS (o, mejor, identidad administrada también para ACS).
3. [ ] Storage con contenedores `documentos`, `constancias`, `llaves-proteccion`; versionado y *soft delete* activos;
       acceso público deshabilitado.
4. [ ] Container Apps `ui` (ingreso externo), `api` (ingreso interno), `worker` (sin ingreso) y el job de migraciones.
5. [ ] Dominio personalizado y certificado administrado (gratuito) en `ui`: `invoicesystem.dev.ziaron.com`, etc.
       Requiere un CNAME y un TXT de verificación en el DNS.
6. [ ] Application Insights conectado a los tres contenedores.

**Listo cuando:** `https://invoicesystem.dev.ziaron.com` carga, se crea una cuenta, llega el código por correo y se emite
una boleta a SUNAT beta.

### Fase 6 — CI/CD con GitHub Actions

1. [ ] **GitHub Environments** `dev`, `test`, `prod` en los repos de API y UI. `prod` con *required reviewers* (tú) y
       solo desde `main`.
2. [ ] Flujo de cada repo:
   - PR → compilar y probar (lo que ya existe).
   - Merge a `develop` → construir imagen `:<sha>`, subir a `crzrn`, ejecutar el job de migraciones en dev, desplegar
     en dev, *smoke test* (`/api/health` y la página de inicio).
   - Merge a `main` → etiqueta de versión, mismo proceso en test.
   - Aprobación → en prod: **punto de restauración** de la base (anotar la hora para PITR), migraciones, nueva
     *revisión* de Container Apps con el 100 % del tráfico solo si responde sana; si falla, el tráfico sigue en la
     revisión anterior.
3. [ ] Orden en cada despliegue: migraciones → `api` y `worker` → `ui`. Las migraciones deben ser **compatibles hacia
       atrás** (agregar antes de quitar), para que la versión anterior siga funcionando si hay que revertir.
4. [ ] Dependabot y escaneo de imágenes (las vulnerabilidades bloquean el despliegue a prod).

**Listo cuando:** un cambio pequeño viaja solo de `develop` a dev, de `main` a test y, con tu clic, a prod.

### Fase 7 — Pruebas / certificación

- [ ] Recorrido completo en test: crear cuenta, confirmar correo, asistente de inicio, emitir factura, boleta, notas y
      guía; anular; descargar PDF/XML/CDR; pagos en sandbox; MFA con autenticadores reales.
- [ ] Capturas en claro, oscuro y de 320 px a 4K (pendiente ya registrado del frontend).
- [ ] Prueba de carga básica (p. ej. emisión concurrente) y medición de tiempos.
- [ ] **Simulacro de restauración:** restaurar la base de test a un punto anterior y una versión anterior de la app.
- [ ] Revisión de seguridad: cabeceras y CSP en nginx, que la API no sea accesible directamente desde internet, que los
      secretos no aparezcan en logs.

### Fase 8 — Pase a producción

Checklist (todo debe estar en "sí" antes de abrir a clientes):

- [ ] Infraestructura de prod creada desde Bicep, sin cambios manuales pendientes.
- [ ] SUNAT producción: URL de producción, certificado digital real del cliente y clave SOL en Key Vault; probado con
      el primer cliente piloto en un horario acordado.
- [ ] Correo con dominio propio verificado (SPF, DKIM, DMARC) y `Correo:RequiereConfirmacion` activo.
- [ ] Copias: retención PITR de la base ampliada (p. ej. 14–35 días) y retención de largo plazo (semanal/mensual);
      versionado de Blob; plazo legal de conservación de comprobantes confirmado con un contador. **[Decidir]**
- [ ] Alertas: errores 5xx, latencia, Worker detenido, cola de emisión atascada, rechazos de SUNAT, certificados por
      vencer, presupuesto.
- [ ] Estado de los servicios externos (SUNAT beta y producción, Izipay, Culqi, correo de Azure, consulta RUC/DNI):
      endpoint propio solo para administradores de la plataforma, con comprobaciones livianas (sin emitir ni cobrar)
      y resultado en caché, más su alerta. **No** va en `/api/health/ready`: ese endpoint es público y Azure lo
      consulta cada pocos segundos para decidir el tráfico; solo comprueba lo propio (base, almacenamiento, secretos).
- [ ] Prueba de disponibilidad (*availability test*) sobre `invoicesystem.ziaron.com`.
- [ ] Documentos públicos: términos, privacidad (Ley 29733 de datos personales), condiciones de pago.
- [ ] Runbooks escritos: revertir versión, restaurar base, rotar un secreto, qué hacer si SUNAT no responde.
- [ ] Contacto de soporte publicado.

### Fase 9 — Operación

- Revisión mensual de costos por etiqueta y de las recomendaciones de Defender/Advisor.
- Simulacro de restauración cada trimestre.
- Rotación de secretos (JWT, claves de pago) según calendario.
- Actualizar imágenes base (.NET, nginx) al menos una vez al mes.

---

## 7. Agregar un producto nuevo (ej. ferretería)

1. Código (`hss`, ya asignado) y subdominio (`hardwarestore`).
2. Crear `hss.dev/test/prod.bicepparam` y desplegar el módulo `producto` (usa los mismos Container Apps environments,
   registro, correo y monitoreo).
3. En los repos del producto: Dockerfiles y el flujo reutilizable de `ziaron-infrastructure`.
4. Registros DNS del subdominio nuevo.

No hay que tocar la plataforma ni los otros productos.

**[Decidir] más adelante:** si los productos compartirán una **cuenta ZIARON** (un solo inicio de sesión para
facturación, ferretería, etc.). Si se decide, se crea un servicio de identidad común en `auth.ziaron.com`; mientras
tanto, cada producto mantiene su propio inicio de sesión, que es lo que existe hoy.

---

## 8. Riesgos y cómo se cubren

| Riesgo | Mitigación |
|---|---|
| Costos que se disparan | Presupuestos con alertas, límite de ingesta de logs, escalar a cero en dev/test, etiquetas por producto |
| Cambiar de región, suscripción o proveedor | Todo en Bicep e imágenes Docker; DNS por CNAME; datos exportables (backup `.bacpac`, Blob con AzCopy) |
| Perder acceso a la cuenta | MFA + cuenta de emergencia guardada fuera de línea + más de un propietario cuando haya socio |
| Fuga de secretos | Key Vault + identidades administradas + OIDC; nada en el repo ni en GitHub Secrets salvo IDs públicos |
| Correo en "no deseado" | Subdominio propio con SPF, DKIM y DMARC; solo correos transaccionales |
| Migración que rompe producción | Migraciones compatibles hacia atrás, punto de restauración antes de migrar, revisión anterior lista para volver |
| SUNAT caído | La cola del Worker reintenta; alerta si la cola crece; el cliente ve el estado "pendiente de envío" |

---

## 9. Pendientes que este plan no resuelve

- Contratar Microsoft 365 para los correos de personas (`contacto@`, `soporte@`): independiente del correo de los
  sistemas.
- Página de estado (`status.ziaron.com`) y documentación pública (`docs.ziaron.com`).
- WAF/Azure Front Door: cuando el tráfico o el riesgo lo justifiquen (tiene costo fijo mensual).
- Red privada (private endpoints para SQL, Key Vault y Storage): recomendable en producción cuando el presupuesto lo
  permita.
- Estimación de costos con la calculadora de precios de Azure una vez fijada la región.

## Referencias

- Precios de Azure Container Apps: https://azure.microsoft.com/pricing/details/container-apps/
- Oferta gratuita de Azure SQL Database: https://learn.microsoft.com/azure/azure-sql/database/free-offer
- Límites de las API en Static Web Apps: https://learn.microsoft.com/azure/static-web-apps/apis-overview
- Región Chile Central: https://www.azurespeed.com/Information/AzureRegions/ChileCentral
- Pendientes de infraestructura de InvoiceSystemPE: `InvoiceSystemPE-API/docs/PENDIENTES.md`, sección 4.
