# Decisiones

Esta sección contiene el registro de decisiones importantes de ZIARON Technologies, incluyendo decisiones técnicas, estratégicas, arquitectónicas, comerciales y de producto, junto con su contexto y justificación.

---

## Registro de decisiones (extraídas de ZIARON Foundation v0.3)

Las entradas 1–9 conservan el contexto fundacional histórico. En particular, la prioridad de Restaurant OS y la versión .NET allí mencionadas fueron reemplazadas: InvoiceSystemPE es el primer producto y el stack vigente se describe en [arquitectura](../06-architecture/README.md).

| # | Decisión | Contexto |
|---|---|---|
| 1 | Nombre comercial: ZIARON | Razón social propuesta: ZIARON Technologies S.A.C. |
| 2 | Dominio principal ziaron.com registrado en Vercel | Se administra solo como registrador/DNS |
| 3 | ZIARON no es consultora tradicional ni fábrica de software | Enfoque en productos propios |
| 4 | ~~Primer producto: Restaurant OS~~ **Reemplazada:** el primer producto es InvoiceSystemPE (2026-11-03) y el segundo Hardware Store System (#16) | Histórica |
| 5 | Frontend: Angular + PWA + Design System | Ver [06-architecture](../06-architecture/README.md) |
| 6 | Backend: .NET (hoy **.NET 11**, actualizada), ASP.NET Core, arquitectura en capas, Monolito Modular | Ver [06-architecture](../06-architecture/README.md) |
| 7 | Persistencia: SQL Server + EF Core + Blob Storage; Redis **previsto**, aún sin uso | Ver [06-architecture](../06-architecture/README.md) |
| 8 | Realtime: SignalR (**previsto**, aún sin uso) | Ver [06-architecture](../06-architecture/README.md) |
| 9 | Infraestructura base: Docker, GitHub, GitHub Actions. **Actualizada por #10 y #11:** Microsoft 365 y Azure ya están en uso | Ver [08-infrastructure](../08-infrastructure/README.md) |
| 10 | Microsoft 365 Empresa Básico con Teams para el correo y la colaboración de ZIARON (`@ziaron.com`), con MFA, cuenta de emergencia y SPF/DKIM/DMARC | 27/12/2026 |
| 11 | La aplicación de facturación (API, Worker y frontend) se publica en Azure Container Apps; Vercel queda solo para la landing | 27/12/2026. Ver [plan de despliegue](../08-infrastructure/PLAN-DESPLIEGUE-AZURE.md) |
| 12 | Tres ambientes en la nube: dev (desde `develop`), test (desde `main`) y prod (con aprobación) | 27/12/2026 |
| 13 | Región de Azure: East US 2 | 27/12/2026 |
| 14 | Una sola suscripción de Azure por ahora, con grupos de recursos y presupuestos por ambiente | 27/12/2026 |
| 15 | El DNS de `ziaron.com` se queda en Vercel | 27/12/2026 |
| 16 | El **sistema para ferreterías** es el segundo producto, antes que Restaurant OS (sale más rápido apoyándose en la facturación ya construida) | 27/12/2026. Ver [03-products/hardware-store-system](../03-products/hardware-store-system/README.md) |
| 17 | Los productos facturan a través de la API pública de InvoiceSystemPE, no con su propia implementación | 27/12/2026 |
| 18 | Código interno de cada producto: iniciales en inglés de su nombre, 3 letras en minúsculas, únicos y permanentes (`isp`, `hss`, `ros`, `idp`, `aip`; lo compartido usa `zrn`). ~~Los subdominios públicos van en español~~ **Actualizada por #25** | 27/12/2026. Ver [identidad de cada producto](../03-products/README.md#identidad-de-cada-producto) |
| 19 | Carpetas y repositorios con nombre en inglés; contenido, documentación y textos de la interfaz en español. **Actualizada por #28 y #29:** el código pasa a inglés y los textos de la interfaz se traducen por idioma | 27/12/2026 |
| 20 | Retención de registros: eventos técnicos 90 días en la base y luego se borran; seguridad (inicios de sesión, MFA, contraseñas, permisos) y negocio (emisiones, anulaciones, notas, cambios de empresa) 12 meses en la base y luego archivo inmutable en Blob hasta 5 años; comprobantes (XML, CDR, PDF) nunca antes de 5 años. Purga mensual del Worker a las 3 a. m. (hora de Perú), por lotes, solo después de archivar; plazos configurables | 29/12/2026. Referencias: PCI DSS 10.5.1 (12 meses, 3 a mano) y Código Tributario art. 87 num. 7 (5 años o la prescripción, el mayor). Confirmar con contador antes de producción |
| 21 | Reglas de desarrollo **globales** en `07-engineering` (generales, .NET, Angular y SQL), que leen personas y agentes antes de programar; cada producto suma las suyas en `docs/REGLAS-DESARROLLO.md` de su repositorio | 29/12/2026. Ver [ingeniería](../07-engineering/README.md) |
| 22 | **Peer review obligatorio** en todo PR: solo lo que cambia; controles automáticos, revisión con IA (API de Anthropic) y una persona; resultado por regla Cumple / No cumple / No aplica; una obligatoria en No cumple impide integrar | 29/12/2026. Ver [peer review](../07-engineering/PEER-REVIEW.md) |
| 23 | **GitFlow simplificado y versionado semántico:** tipo por rama y título de PR validado; squash a `develop`, merge commit a `main` y regreso automático; versión calculada, revisada en un PR de versión y marcada con etiqueta en `main` (MinVer); todo lo que se despliega genera versión salvo `docs`, `test` y `ci`. la rama se borra al integrarse y lo posterior va en una rama nueva | 29/12/2026. Ver [flujo de Git](../07-engineering/FLUJO-GIT.md) |
| 24 | **Despliegue y operación:** la misma imagen pasa de dev a test y a prod; revisiones con prueba de humo (`/api/health`, `/api/health/ready`) antes de dar tráfico; rollback con un clic; alertas por correo; emergencias por `hotfix/*` y scripts con peer review y aprobación | 29/12/2026. Ver [despliegue y operación](../09-devops/DESPLIEGUE-Y-OPERACION.md) |
| 25 | **Subdominios con el nombre del producto** en minúsculas: `invoicesystem.ziaron.com`, `invoicesystem.test.ziaron.com` e `invoicesystem.dev.ziaron.com`; el segundo producto, `hardwarestore`. Cuando un producto lo justifique, suma su dominio propio sin quitar el subdominio | 30/12/2026. Ver [dominios](../08-infrastructure/PLAN-DESPLIEGUE-AZURE.md#4-dominios-y-subdominios) |
| 26 | **Un servidor de Azure SQL por ambiente** (`sql-zrn-dev`, `sql-zrn-test`, `sql-zrn-prod`) con las bases de cada producto, que se llaman igual en todos los ambientes (`InvoiceSystemPE`; actualizado el 31/12/2026, antes `sqldb-zrn-isp-<amb>`); las aplicaciones entran con identidad administrada y las personas con su cuenta de ZIARON, sin usuarios SQL con contraseña | 30/12/2026. Ver [bases de datos](../08-infrastructure/PLAN-DESPLIEGUE-AZURE.md#bases-de-datos-y-acceso) |
| 27 | **Base de dev compartida** por todo el equipo, sin bases personales ni por rama. Los cambios de esquema siguen el **turno de migración** (una persona a la vez, avisa, revierte antes del PR y el despliegue la aplica al integrar); **una sola migración por rama**; si la base queda desalineada se reconstruye desde `develop` y las semillas | 30/12/2026. Ver [migraciones](../07-engineering/FLUJO-GIT.md#migraciones-de-base-de-datos). Datos de prueba compartidos: por decidir |
| 28 | **Todo el código en inglés**, un solo idioma por nombre: tipos, métodos, variables, archivos, carpetas, rutas de la API y de pantallas, tablas, columnas, claves de configuración y campos JSON. Marcas y siglas permitidas; términos del dominio según el glosario de cada producto (para facturación, los del estándar UBL: `Invoice`, `CreditNote`, `DespatchAdvice`…). Se aplica antes del primer despliegue a la nube, cuando renombrar la base no cuesta migrar datos | 31/12/2026. Ver [nombres](../07-engineering/README.md#nombres) |
| 29 | **Interfaz en varios idiomas** (i18n): textos por clave e idioma, idiomas con código BCP 47 (`es-PE` por defecto, `es-CL`, `en-US`) y preferencia guardada en el perfil del usuario. Los textos viven en la **base de datos** (se cambian sin desplegar), con `es-PE` y `en-US` desde el inicio; los archivos del repo solo hacen la carga inicial de un ambiente nuevo. Los comprobantes (XML y PDF) siguen en español | 31/12/2026 |
| 30 | **Nomenclatura de base de datos**: base `InvoiceSystemPE` (sin ambiente), esquemas por módulo en PascalCase (`Billing`, `Catalog`, `Security`, `Platform`, `Integration`, `Localization`, `Audit`), tablas en singular y sin palabras reservadas, columnas en PascalCase con sufijos de significado y objetos con sigla `SIGLA_Nombre` (`PK_`, `FK_`, `IX_`, `UX_`, `CK_`, `DF_`, `USP_`, `VW_`, `FN_`, `TVF_`, `TR_`, `SEQ_`); intercalación UTF-8 | 31/12/2026. Ver [SQL](../07-engineering/development-rules/SQL.md#nomenclatura) |
| 31 | **Datos de referencia en tablas**: catálogos SUNAT, ubigeos, códigos de respuesta de SUNAT y textos de la interfaz viven en la base y se actualizan con scripts, sin desplegar; en el código solo quedan las constantes de las que depende la lógica | 31/12/2026 |

---

## Estado

Registro inicial basado en las decisiones ya tomadas en el documento fundacional. Formato ADR (Architecture Decision Record) más detallado pendiente de adoptar para futuras decisiones.
