# Estado del proyecto InvoiceSystemPE (facturación electrónica)

> Foto del proyecto al **27 de diciembre de 2026**, pensada para que cualquier persona o agente que se sume entienda
> qué existe, cómo está construido, cómo se trabaja y qué sigue. Se actualiza al cerrar cada paso importante.
> El plan original y el glosario SUNAT están en [PLAN-FACTURACION.md](PLAN-FACTURACION.md); el despliegue, en
> [PLAN-DESPLIEGUE-AZURE.md](../../08-infrastructure/PLAN-DESPLIEGUE-AZURE.md).

---

## 1. Resumen en una línea

Plataforma **multiempresa** de facturación electrónica SUNAT (Perú) con **panel web** y **API pública**: las
funcionalidades del MVP están **completas en código y probadas en local contra SUNAT beta**; falta publicarla en
Azure, validar proveedores externos y pasar a producción con clientes piloto.

## 2. Avance

| Bloque | Avance | Comentario |
|---|---|---|
| Funcionalidad del MVP (backend + frontend) | **~95 %** | Etapas 0 a 8 cerradas en código; quedan ajustes que salgan de las pruebas |
| Validación con SUNAT beta (en la PC de Wilmer) | **~80 %** | Factura, boleta, notas de crédito y débito, comunicación de baja y resumen diario **aceptados**. Falta GRE (sin beta remota) y operaciones especiales (detracción, percepción, retención, anticipos, exportación) |
| Infraestructura y despliegue (Azure) | **~15 %** | Cuenta de Azure creada, correo de los sistemas funcionando con Azure Communication Services, decisiones de la Fase 0 tomadas. Falta preparar el código para la nube, crear ambientes y CI/CD |
| Proveedores externos | **~30 %** | Correo listo (Azure). Pagos (Culqi/Izipay), SMS (Twilio, diferido) y consulta RUC/DNI de producción pendientes |
| Paso a producción con pilotos | **0 %** | Después del despliegue |
| **Total hacia un MVP en producción** | **~70 %** | Lo que falta es sobre todo infraestructura, validación externa y pilotos, no funcionalidad |

> Los porcentajes son una estimación de trabajo restante, no una medición exacta.

## 3. Qué hace hoy (funcionalidades)

**Comprobantes SUNAT**
- Factura (01), boleta (03), nota de crédito (07) y nota de débito (08); PEN y USD; contado y crédito con cuotas.
- Ítems gravados, exonerados, inafectos, exportación y gratuitos; ICBPER; **descuento por ítem** (porcentaje o
  monto con IGV) y descuento global.
- Operaciones de la factura: detracción, percepción, retención del IGV, anticipos y exportación.
- Firma XMLDSig, ZIP, envío SOAP (`sendBill`, `sendSummary`, `getStatus`), lectura del CDR, estados y reintentos
  automáticos en el Worker; los 2077 códigos de SUNAT traducidos a mensajes claros.
- **Comunicación de baja** (facturas y sus notas) y **resumen diario** (boletas): XML validado contra el XSD.
- Reglas de anulación: baja solo dentro de los 7 días, sin notas vigentes y sin nota de crédito total; las notas de
  crédito no superan el saldo del comprobante; sin solicitudes duplicadas.
- **Guía de remisión electrónica** remitente (09) y transportista (31), API REST de SUNAT.
- PDF **A4** y **ticket de 80 mm** (compacto, estilo supermercado) con QR, hash y logo de la empresa que se adapta a
  su forma (horizontal encima de los datos, cuadrado o vertical al costado).
- SIRE (registro de ventas), descarga masiva, enlaces compartibles y envío del comprobante por correo.

**Producto y operación**
- Cuenta → empresas → usuarios con perfiles y permisos por empresa; sesión única, MFA con app de autenticación
  (TOTP) y códigos de recuperación, reautenticación para acciones sensibles.
- Configuración guiada de la empresa (datos, logo, certificado `.pfx` y usuario SOL, series).
- Clientes y productos (se crean solos al emitir), consulta RUC/DNI.
- Panel con ventas netas (las notas de crédito restan), reportes con filtros y exportación CSV.
- Auditoría completa de acciones del negocio y pantalla de Actividad.
- Suscripciones y planes (prueba, activa, vencida, planes a medida, cupones), cobros con Culqi/Izipay y
  transferencias con voucher (**pasarelas apagadas** hasta validarlas en sandbox), panel de plataforma.
- API pública v1 con API keys (sandbox y producción), webhooks y colección de Postman.
- Correo transaccional con Azure Communication Services desde `notificaciones.ziaron.com` (confirmación de cuenta
  por código, recuperación de contraseña, avisos), plantillas en modo claro y oscuro.
- PWA instalable.

**Diferido a propósito** (se agrega cuando un cliente lo pida): celular y correo de recuperación alternos (proveedor
SMS Twilio), carga masiva desde Excel u OCR, comprobantes recurrentes.

## 4. Tecnología

| Capa | Tecnología |
|---|---|
| Backend | **.NET 11** (ASP.NET Core Web API + Worker Service), EF Core 11 con **SQL Server**, una sola migración `ModeloInicial` (40 tablas) |
| Documentos | QuestPDF (PDF), QRCoder, `System.Security.Cryptography.Xml` (firma) |
| Seguridad | JWT + cookie de refresco host-only, Data Protection (secretos cifrados en la tabla `Secreto`), Key Vault opcional |
| Correo | Azure Communication Services Email |
| Observabilidad | OpenTelemetry (apagado por defecto; destino previsto Application Insights) |
| Frontend | **Angular 22** (standalone, signals, OnPush), **Tailwind CSS 4** con tokens propios, TypeScript 6, PWA |
| Pruebas | NUnit 5 (backend: ~374 unitarias + ~359 de integración), Vitest (frontend: ~130) |
| Calidad | Analizadores de .NET y SonarLint sin advertencias ni mensajes; ESLint con reglas de Angular y accesibilidad |
| Repos | GitHub, organización `ZIARON-Technologies`: `InvoiceSystemPE-API` e `InvoiceSystemPE-UI` |
| Nube (en preparación) | Azure Container Apps, Azure SQL, Blob Storage, Key Vault, Application Insights; región East US 2 |

## 5. Cómo está estructurado

### Backend (`InvoiceSystemPE-API`)

Arquitectura en capas (Clean Architecture) con carpetas de solución numeradas; las reglas de dependencia las
verifican pruebas automáticas (`UnitTests/Architecture`).

| Carpeta de solución | Proyecto | Responsabilidad |
|---|---|---|
| 1. Domain Layer | `Common` | Catálogos SUNAT, enums, mensajes y códigos de respuesta (`AppResponseMessages` / `AppResponseCodes`). No depende de nada |
| | `Domain` | Entidades, interfaces de repositorios y servicios, cálculo de importes (`Calculo/`), reglas de validación |
| 2. Infrastructure Layer | `Infrastructure` | EF Core (contexto, configuraciones, migración, repositorios), correo, almacenamiento, secretos, pagos |
| | `Sunat` | XML UBL 2.1, firma, ZIP, clientes SOAP y REST (GRE), lectura del CDR |
| | `Documents` | PDF A4 y ticket |
| 3. Application Layer | `Application` | Casos de uso por módulo (Comprobantes, Lotes, Empresas, Suscripciones, Panel, Seguridad…). Solo conoce Domain y Common |
| 4. Presentation Layer | `WebAPI` | Controladores (41), middleware, seguridad, API pública v1, comandos de soporte |
| | `Worker` | Trabajos en segundo plano: envío a SUNAT y tickets, GRE, webhooks, alertas por correo, renovaciones |
| 5. Tests | `UnitTests`, `IntegrationTests` | Pruebas; las de SQL Server real (`*SqlTests`) corren solo en la PC de Wilmer |

Documentación técnica en `InvoiceSystemPE-API/docs/` (índice en `docs/README.md`); **lo pendiente y lo dudoso, solo
en `docs/PENDIENTES.md`**; reglas para desarrollar en `CLAUDE.md`.

### Frontend (`InvoiceSystemPE-UI`)

| Carpeta | Contenido |
|---|---|
| `core/` | `config` (menú, rutas de la API), `guards`, `interceptors`, `models`, `services` (un servicio de API por entidad), `utils` |
| `features/` | Pantallas por módulo: `auth`, `dashboard`, `ventas` (emitir, comprobantes, detalle, lotes, guías), `catalogos`, `empresas`, `series`, `reportes`, `seguridad`, `perfil`, `integraciones`, `suscripciones`, `plataforma`, `publico`, `errores` |
| `layout/` | Cabecera, menú lateral, barra inferior móvil |
| `shared/` | Componentes reutilizables (`app-icon`, modal, etc.) |

La API se consume en el **mismo origen** (`/api/`; en desarrollo, `proxy.conf.json`). Diseño en
`InvoiceSystemPE-UI/docs/DISENO.md`; reglas en `CLAUDE.md`.

## 6. Forma de trabajo

- **Paso a paso:** primero lo funcional y luego la infraestructura. Se termina un paso, Wilmer lo prueba y solo con
  su confirmación se pasa al siguiente.
- **Ramas:** `feature/*` sale siempre de `develop` y vuelve por pull request; `main` y `develop` protegidas. Una rama
  nueva se crea solo después de que Wilmer pruebe e integre la anterior. Hoy se trabaja en `feature/etapa-8`.
- **Commits:** los agentes **no** hacen commit, push ni PR. Dejan los cambios en el working tree y entregan los
  mensajes de commit sugeridos (backend y frontend); Wilmer revisa cada archivo y hace el commit.
- Se trabaja sobre la copia local de Wilmer (`D:\GIT\ZIARON Technologies`) para que vea los cambios al instante.
- **Calidad:** cero advertencias y cero mensajes del analizador (incluido SonarLint). Configuración en cada `.csproj`,
  sin `.editorconfig`, `Directory.Build.props`, `global.json` ni `GlobalSuppressions.cs`. Archivos `.cs` sin línea
  vacía al final. Nada de `nvarchar` ni tipos antiguos en SQL Server. Nombres neutrales (que no amarren a un canal
  o proveedor). Comentarios y textos en español (evitar la palabra "todo" en comentarios: SonarLint la toma como
  `TODO`).
- **Base de datos:** una sola migración `ModeloInicial`; no se borra ni se cambia la base de Wilmer sin permiso.
- **Seguridad:** nunca secretos en el código, logs, URLs ni localStorage; nunca pedir secretos por chat.
- Comandos de Angular sin `npx` (`ng serve`, `ng build`, `ng test`).
- SUNAT beta solo se puede probar desde la PC de Wilmer (la nube no llega a SUNAT); el Worker debe reiniciarse para
  tomar cambios de código.

## 7. Cuentas y servicios de ZIARON

| Servicio | Estado |
|---|---|
| **Microsoft 365 Empresa Básico con Teams** | Cuenta corporativa activa en prueba hasta el 25/01/2027 (luego 1 licencia, compromiso anual). Correo `@ziaron.com`, buzones compartidos `contacto@` y `soporte@`, MFA obligatorio, cuenta de emergencia, SPF + DKIM + DMARC (`p=none`, endurecer a `quarantine` en unas semanas). Los colaboradores futuros entran con su usuario `@ziaron.com` y licencia propia, **sin** rol de administrador |
| **Azure** | Cuenta con la identidad de ZIARON (crédito de prueba). Hoy solo tiene el correo de los sistemas (ACS, `notificaciones.ziaron.com`). Siguiente: presupuesto con alertas, proveedores de recursos, luego los ambientes |
| **Vercel** | Registrador y **DNS** de `ziaron.com` (se queda ahí) y hosting de la landing `ziaron-website`. La aplicación de facturación **no** va en Vercel |
| **GitHub** | Organización `ZIARON-Technologies`, CI que compila y prueba cada PR |

## 8. Despliegue (decidido el 27/12/2026)

- Frontend, API y Worker en **Azure Container Apps** (imágenes Docker construidas por GitHub Actions; no se usa
  Docker en la PC).
- Ambientes **dev** (desde `develop`, automático), **test** (desde `main`, automático) y **prod** (con aprobación de
  Wilmer). Base de dev compartida: los cambios de esquema siguen el turno de migración.
- **Rollback** por revisiones de Container Apps: el tráfico pasa a la versión nueva solo si responde sana.
- Región **East US 2**, una sola suscripción con grupos de recursos y presupuesto por ambiente, DNS en Vercel.
- Subdominios: `invoicesystem.ziaron.com`, `invoicesystem.test.ziaron.com`, `invoicesystem.dev.ziaron.com`.
- Un servidor SQL por ambiente; base de dev compartida con turno de migración (decisiones 26 y 27).

## 9. Lo que sigue (orden acordado)

1. ✅ Pasos funcionales recientes: celular de respaldo oculto sin proveedor, descuento por ítem y ticket compacto.
2. ✅ Paso 3: decisiones de despliegue registradas.
3. **Paso 4 (en curso):** preparar la cuenta de Azure (presupuesto y alertas, proveedores de recursos, revisar la
   prueba gratuita).
4. **Paso 5:** código para la nube en una rama nueva desde `develop` (tras integrar `feature/etapa-8`): archivos en
   Blob, llaves de Data Protection compartidas, SQL con identidad administrada, health check "listo", bundle de
   migraciones y Dockerfiles.
5. **Paso 6:** repo `ziaron-infrastructure` con Bicep y creación de dev, test y prod.
6. **Paso 7:** GitHub Actions con despliegue automático y rollback.
7. **Paso 8:** pruebas en test, sandbox de pagos y paso a producción con 2–3 pilotos.

Lo pendiente con detalle y las dudas normativas: `InvoiceSystemPE-API/docs/PENDIENTES.md`.

## 10. Cómo lo aprovechan los demás productos

Los productos de ZIARON (primero el **sistema para ferreterías**, después el gastronómico) **no** implementan su
propia facturación: emiten sus comprobantes llamando a la **API pública v1** de InvoiceSystemPE con una API key de la
empresa (contrato en `InvoiceSystemPE-API/docs/publico/v1/`), y pueden recibir el resultado por webhooks. Así
heredan SUNAT, PDF, anulaciones y reportes sin repetir trabajo.
