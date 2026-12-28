# Plan de construcción — Facturación electrónica ZIARON

> **Antecedente de planificación:** este plan conserva el contexto, glosario, propuestas y checklist de noviembre de 2026. Sus casillas, fechas, stack y propuesta de despliegue pueden estar desfasados. Para el avance y stack vigente consulta [ESTADO-INVOICESYSTEM.md](ESTADO-INVOICESYSTEM.md); para la infraestructura acordada, el [plan de Azure](../../08-infrastructure/PLAN-DESPLIEGUE-AZURE.md). Los pendientes técnicos actuales viven en el repositorio de la API.

> Primer producto de ZIARON Technologies (Billing Platform).
> Repos: `InvoiceSystemPE-API` (backend .NET) e `InvoiceSystemPE-UI` (frontend Angular).
> Creado: 10 de noviembre de 2026 · Actualizado: 13 de noviembre de 2026 (Etapa 2 cerrada; etapas 3–7 reorganizadas según lo ya hecho).
> **Meta flexible:** MVP funcionando en el **ambiente de pruebas (beta) de SUNAT** idealmente a fin de año; si hace falta, enero–febrero de 2027. Sin apuros: primero que quede bien hecho.
>
> Cómo usar este archivo: marcar `[x]` cada tarea terminada y anotar decisiones en la bitácora (sección 12).

---

## Índice

1. [Qué vamos a construir](#1-qué-vamos-a-construir)
2. [Glosario: todo lo que necesitas entender](#2-glosario-todo-lo-que-necesitas-entender)
3. [Cómo funciona el flujo con SUNAT](#3-cómo-funciona-el-flujo-con-sunat)
4. [Modelo del producto: cuentas, empresas y usuarios](#4-modelo-del-producto-cuentas-empresas-y-usuarios)
5. [Lo que hace que el cliente lo quiera](#5-lo-que-hace-que-el-cliente-lo-quiera)
6. [Demo, prueba gratis y planes](#6-demo-prueba-gratis-y-planes)
7. [Arquitectura](#7-arquitectura)
8. [Infraestructura en la nube (Azure) y ambientes](#8-infraestructura-en-la-nube-azure-y-ambientes)
9. [Alcance del MVP y cronograma (checklist)](#9-alcance-del-mvp-y-cronograma-checklist)
10. [Después del MVP (hoja de ruta 2027)](#10-después-del-mvp-hoja-de-ruta-2027)
11. [Riesgos, fuentes oficiales](#11-riesgos-y-fuentes-oficiales)
12. [Bitácora de decisiones](#12-bitácora-de-decisiones)

---

## 1. Qué vamos a construir

Una **plataforma de facturación electrónica multiempresa** con tres formas de uso:

| Canal | Para quién | Qué hace |
|---|---|---|
| **Panel web** (Angular) | Negocios que no tienen sistema propio | Entran a la plataforma y emiten boletas, facturas y notas desde el navegador (PC, tablet o celular) |
| **API pública** (REST) | Empresas o desarrolladores con su propio sistema | Envían sus ventas por API y reciben el comprobante emitido (XML, PDF y la respuesta de SUNAT) |
| **Productos ZIARON** | Restaurant OS y futuros productos | Usan la misma API para facturar cada venta |

**Multiempresa** significa que en una sola plataforma conviven muchos clientes (empresas con su propio RUC). Cada uno tiene sus usuarios, su certificado digital, sus series y sus comprobantes, y **nunca** puede ver los datos de otro.

Opinión: el enfoque es correcto. Panel + API sobre el mismo backend es exactamente cómo funcionan los proveedores serios del mercado, y la API es lo que te diferencia (venderla a desarrolladores e integradores).

---

## 2. Glosario: todo lo que necesitas entender

### 2.1 Los comprobantes

| Término | Código SUNAT | Qué es | Cuándo se usa |
|---|---|---|---|
| **Comprobante de pago** | — | Documento que acredita una venta o la prestación de un servicio. | Siempre que se vende algo. |
| **Factura** | `01` | Comprobante para ventas a **empresas o personas con RUC**. Permite al comprador usar el IGV como **crédito fiscal** (descontarlo de sus impuestos) y sustentar gasto. | Cliente con RUC que la pide. Series empiezan con **F** (ej. `F001-00000123`). |
| **Boleta de venta** | `03` | Comprobante para ventas a **consumidores finales** (personas). No da crédito fiscal. | Público en general. Series empiezan con **B** (ej. `B001-00000456`). Si el monto supera **S/ 700** hay que identificar al comprador (DNI). |
| **Nota de crédito** | `07` | Documento que **reduce o anula** una factura o boleta ya emitida. Siempre referencia al comprobante original. | Anulación, devolución, descuento posterior, corrección de un error, etc. El motivo sale del **catálogo 09** (ej. `01` anulación de la operación, `06` devolución total, `07` devolución por ítem, `04` descuento global). |
| **Nota de débito** | `08` | Documento que **aumenta** el monto de una factura o boleta ya emitida. | Intereses por mora, penalidades, aumento en el valor. Motivo del **catálogo 10**. |
| **Guía de remisión electrónica (GRE)** | `09` (remitente) / `31` (transportista) | Documento que sustenta el **traslado de bienes** (no es una venta). | Cuando se transporta mercadería. Usa un servicio de SUNAT distinto (API REST con token). **Fuera del MVP.** |
| **Serie y correlativo** | — | La serie (4 caracteres, ej. `F001`) identifica el punto de emisión; el correlativo (hasta 8 dígitos) es el número consecutivo. | Cada empresa puede tener varias series (una por local o caja). El correlativo **no se puede saltar ni repetir**. |
| **Representación impresa** | — | El PDF (A4 o ticket) que se entrega al cliente. Lleva un **código QR** y el **código hash** del XML firmado. | El documento legal es el **XML**; el PDF es solo su representación. |

> Las notas usan la serie del comprobante que modifican: nota sobre una factura → serie que empieza con **F**; sobre una boleta → con **B**.

### 2.2 Envíos y respuestas de SUNAT

| Término | Qué es |
|---|---|
| **XML / UBL 2.1** | El comprobante electrónico es un archivo XML con un formato estándar internacional llamado **UBL 2.1** (Universal Business Language), con las reglas que define SUNAT. |
| **Firma digital** | Se firma el XML con el **certificado digital** de la empresa emisora (estándar XMLDSig). Garantiza quién lo emitió y que no fue alterado. |
| **Certificado digital** | Archivo `.pfx`/`.p12` con contraseña, emitido por una entidad acreditada. Cada empresa cliente tiene el suyo. En **beta** se puede probar con un certificado de prueba. |
| **Clave SOL / usuario secundario** | Credenciales de la empresa en SUNAT Operaciones en Línea. Para enviar comprobantes por web service se usa `RUC + usuario + clave` (lo recomendable es un **usuario secundario** creado solo para facturación). |
| **CDR** (Constancia de Recepción) | El XML de respuesta de SUNAT (viene en un ZIP). Dice si el comprobante fue **aceptado**, **aceptado con observaciones** o **rechazado**, con un código y descripción. Hay que guardarlo siempre. |
| **Envío síncrono (`sendBill`)** | Para facturas y sus notas (y boletas individuales): se envía el ZIP y SUNAT responde **en el momento** con el CDR. |
| **Envío asíncrono (`sendSummary` + ticket)** | Para resumen diario y comunicación de baja: SUNAT responde con un **ticket**; luego se consulta con `getStatus(ticket)` hasta obtener el CDR. |
| **Resumen diario** | Archivo que agrupa las **boletas** (y sus notas) de un día para informarlas a SUNAT. También sirve para **anular boletas** (se informan con estado de baja). |
| **Comunicación de baja** | Envío para **anular facturas** (y sus notas) que no fueron entregadas al cliente o tuvieron un error. Tiene **plazo limitado** (hoy 7 días calendario); pasado el plazo, se corrige con una nota de crédito. |
| **Plazos de envío** | SUNAT fija plazos cortos (pocos días) para enviar cada comprobante. Cambian con frecuencia por resolución: **confirmarlos en la normativa vigente** antes de salir a producción. Ojo: la RS 000048-2026 (nota de crédito/débito uno a uno en OSE, plazo de resumen de baja) entra en vigor el **1 de enero de 2027**. |
| **Ambiente beta vs producción** | **Beta** = pruebas: nada tiene valor tributario, se usan credenciales genéricas de prueba. **Producción** = real, con certificado y clave SOL de cada empresa. |

### 2.3 Quién puede emitir y cómo (sistemas de emisión)

| Término | Qué es | Relevancia para ZIARON |
|---|---|---|
| **SEE** (Sistema de Emisión Electrónica) | Los canales que SUNAT permite para emitir. | — |
| **SEE – SOL** | El portal web gratuito de SUNAT. | Es tu "competencia gratis": tu valor está en ser más rápido, cómodo e integrable. |
| **SEE – Facturador SUNAT** | Programa gratuito de escritorio de SUNAT. | Igual que arriba. |
| **SEE – Del Contribuyente** | La empresa emite desde **su propio sistema** y envía directo a SUNAT. | **Así empieza ZIARON**: tu plataforma emite a nombre de cada cliente, con su certificado y su clave SOL. |
| **SEE – OSE** | La empresa envía a un **Operador de Servicios Electrónicos** (OSE), que valida en nombre de SUNAT. | Algunos contribuyentes están obligados a usar OSE. Tu plataforma debería poder enviar a SUNAT **o** a un OSE (mismo formato, distinta URL). |
| **PSE** (Proveedor de Servicios Electrónicos) | Empresa inscrita en SUNAT que emite comprobantes **por encargo** de otros. | **Meta a mediano plazo** para ZIARON (requiere empresa constituida e inscripción). |
| **OSE** | Operador autorizado que valida comprobantes. | Meta a largo plazo (requiere persona jurídica, carta fianza, etc.). |

### 2.4 Datos dentro del comprobante

| Término | Qué es |
|---|---|
| **Catálogos SUNAT** | Listas oficiales de códigos (tipo de documento, motivos de nota, unidades de medida, tipo de afectación del IGV, monedas…). Hay que cargarlos como tablas. |
| **Tipo de documento de identidad** (catálogo 06) | `6` RUC, `1` DNI, `4` carné de extranjería, `7` pasaporte, `0`/`-` sin documento (solo boletas de monto bajo). |
| **IGV** | Impuesto General a las Ventas. Tasa general **18 %** (16 % IGV + 2 % IPM). Hay una **tasa reducida para micro y pequeñas empresas de restaurantes y hoteles** (Ley 31556) — importante para Restaurant OS; confirmar su vigencia. La tasa debe ser **configurable**, no fija en el código. |
| **Tipo de afectación del IGV** (catálogo 07) | Si cada ítem está **gravado** (paga IGV), **exonerado**, **inafecto**, de **exportación** o es una **transferencia gratuita**. Cambia cómo se calculan los totales. |
| **Valor de venta / precio de venta** | Valor = sin IGV; precio = con IGV. El XML lleva ambos por ítem y los totales. |
| **ICBPER** | Impuesto al consumo de bolsas plásticas (monto fijo por bolsa). |
| **ISC** | Impuesto Selectivo al Consumo (licores, combustibles, etc.). Fuera del MVP. |
| **Forma de pago** | **Contado** o **crédito**. Si es crédito, la factura debe indicar las **cuotas** (monto y fecha de cada una). |
| **Detracción** | El comprador deposita un % del pago en una cuenta del Banco de la Nación del vendedor (ciertos servicios y bienes, desde cierto monto). Fuera del MVP. |
| **Retención / percepción** | Regímenes donde un agente designado retiene o cobra un % adicional del IGV. Usan comprobantes propios. Fuera del MVP. |
| **Anticipos** | Pagos adelantados que luego se descuentan en la factura final. Fuera del MVP. |
| **Monto en letras** | El total escrito en palabras ("CIENTO DIECIOCHO CON 00/100 SOLES"). Va en el XML. |
| **Redondeo** | Los cálculos deben cuadrar exactamente con las reglas de SUNAT (decimales, totales). Es una de las causas más comunes de rechazo. |
| **Código hash** | Resumen del XML firmado; se imprime en el PDF junto al QR para validar el comprobante. |

### 2.5 Lo que ofrece el curso (y qué es cada cosa)

| Lo que ofrece | Qué significa | ¿Lo hacemos? |
|---|---|---|
| Factura, boleta, NC, ND | Los 4 comprobantes principales | **Sí, MVP** |
| Resumen diario, baja de documento | Informar/anular boletas y anular facturas | **Sí, MVP** |
| Guía de remisión | Traslado de bienes | Después del MVP (2027) |
| Construcción y firma del XML, integración con SUNAT | El motor | **Sí, MVP (núcleo)** |
| API para conectar con cualquier lenguaje | Tu API pública REST | **Sí, MVP** |
| Impresión A4 y ticket, logo de la empresa | Representación impresa | **Sí, MVP** |
| Consulta RUC/DNI | Autocompletar datos del cliente | **Sí, MVP** (con un proveedor externo) |
| Catálogo de productos, clientes | Datos maestros | **Sí, MVP (básico)** |
| Reportes de ventas | Listados y totales | **Sí, MVP (básico)** |
| Ventas, almacén, kardex, compras, cuentas por cobrar/pagar, cotizaciones | Eso es un **ERP/sistema de ventas** | **No.** No es el producto; algunas cosas viven en Restaurant OS. |

---

## 3. Cómo funciona el flujo con SUNAT

```
 Cliente (panel web o su sistema vía API)
        │ 1. Datos de la venta (JSON)
        ▼
 API ZIARON ── 2. Valida datos y calcula totales/IGV
        │      3. Asigna serie y correlativo (sin saltos)
        │      4. Genera XML UBL 2.1
        │      5. Firma con el certificado de la empresa
        │      6. Comprime en ZIP  (RUC-TIPO-SERIE-NUMERO.zip)
        ▼
 SUNAT (o OSE) ── 7. Valida y responde
        │            • Factura / notas → CDR inmediato (sendBill)
        │            • Resumen diario / baja → ticket → consultar estado (getStatus)
        ▼
 API ZIARON ── 8. Lee el CDR: aceptado / con observaciones / rechazado
        │      9. Guarda XML firmado + CDR + genera PDF (QR + hash)
        │     10. Notifica (respuesta de la API, webhook, correo al cliente)
        ▼
 Si SUNAT no responde → cola de reintentos (el comprobante queda "pendiente", nunca se pierde)
```

---

## 4. Modelo del producto: cuentas, empresas y usuarios

Tres conceptos separados (deben existir en la base de datos **desde el primer día**):

| Concepto | Qué es | Ejemplo |
|---|---|---|
| **Cuenta** (cliente de ZIARON) | Quien se registra, se suscribe y paga. Tiene un plan y un estado de suscripción. | "Estudio Contable Pérez" |
| **Empresa** (RUC emisor) | Cada negocio que factura: datos del RUC, logo, certificado digital, usuario SOL, series, configuración del PDF. | "Pollería El Sabor SAC", "Ferretería Lima EIRL" |
| **Usuario** | Una persona que entra al panel. Puede tener acceso a **varias empresas**, con un **rol distinto en cada una**. | Juan (contador): administrador en 20 empresas. María (cajera): solo emite en 1 empresa. |

- Una cuenta tiene **muchas empresas**; un usuario puede trabajar en **varias empresas** a la vez.
- En el panel: **selector de empresa** arriba + **vista centralizada** con el resumen de todas.
- Roles por empresa: **Administrador** (configura todo), **Emisor** (emite y consulta), **Solo lectura** (contador externo, auditor).
- La suscripción, los límites (comprobantes/mes, número de empresas) y el acceso a la API se controlan **a nivel de cuenta**.

Cliente estratégico: **contadores y estudios contables** (un contador maneja decenas de empresas y puede traer a todos sus clientes).

---

## 5. Lo que hace que el cliente lo quiera

| # | Funcionalidad | Por qué engancha | ¿Cuándo? |
|---|---|---|---|
| 1 | **Demo sin registrarse** ("Probar ahora" en la landing → panel con empresa ficticia) | Ve el producto funcionando antes de dar su correo | MVP |
| 2 | **Configuración guiada** paso a paso: RUC (autocompleta datos), logo, certificado, usuario SOL, series, con barra de avance y ayudas | Configurar la facturación electrónica asusta; hacerlo fácil es el mejor argumento | MVP |
| 3 | **Emitir una boleta en < 30 segundos**, también desde el celular; productos y clientes frecuentes guardados | Es lo que usa todos los días | MVP |
| 4 | **Compartir por WhatsApp o correo** con un botón | En Perú todo pasa por WhatsApp | MVP (link de WhatsApp + correo) |
| 5 | **Semáforo de estado** por comprobante + **error de SUNAT explicado en español simple** y qué hacer | El mayor miedo es un rechazo sin entender por qué | MVP |
| 6 | **Validación antes de enviar** (DNI en boletas > S/ 700, RUC válido, totales) | Previene rechazos | MVP |
| 7 | **Alertas**: rechazados, pendientes, resumen diario sin enviar, **certificado por vencer** | Evita multas y sustos | MVP (básicas) |
| 8 | **Reenvío automático** si SUNAT no responde | El cliente no hace nada | MVP |
| 9 | **Vista central multiempresa** (totales del mes, alertas por empresa) | Clave para contadores | MVP (básica) |
| 10 | **Exportar ventas a Excel** por empresa y periodo | Ahorra horas al contador | MVP |
| 11 | **Sandbox de API gratis** (API key de prueba al registrarse) | El desarrollador prueba sin pagar | MVP |
| 12 | **Documentación de API** clara + colección de **Postman** + errores en español | Decide si eligen tu API | MVP |
| 13 | Video de 60 segundos "de cero a primera boleta" | Vende más que el texto | Al lanzar |
| 14 | Webhooks (avisar al sistema del cliente cuando SUNAT responde) | Integración profesional | 2027 |
| 15 | Descarga masiva mensual (ZIP con XML, PDF y CDR) | Auditorías | 2027 |
| 16 | Exportación en formato **SIRE** (registro de ventas electrónico de SUNAT) | Contadores | 2027 |
| 17 | **Facturas recurrentes** (alquileres, mensualidades) | Fideliza | 2027 |
| 18 | **Control de facturas a crédito**: cuotas por vencer y recordatorio de cobro | Valor extra | 2027 |
| 19 | **Portal público**: el cliente final escanea el QR y descarga su comprobante | Profesionalismo | 2027 |
| 20 | **Asistente con IA**: "factura a Ferretería Lima por 10 bolsas de cemento a 32 soles" → borrador listo para revisar | Diferencial fuerte para la publicidad | 2027 |
| 21 | Página de estado del servicio (`status.ziaron.com`) | Confianza | 2027 |
| 22 | Programa de referidos / plan para contadores | Crecimiento sin publicidad | 2027 |

---

## 6. Demo, prueba gratis y planes

**Demo (sandbox):** sin registro ni credenciales. Empresa ficticia, emite contra el ambiente beta de SUNAT (sin valor legal). Se reinicia periódicamente.

**Prueba gratis:** al registrarse, la cuenta queda en estado **prueba** por unos días o hasta un número de comprobantes (a definir). Puede configurar su empresa real y emitir comprobantes válidos. Al terminar, elige un plan; si no, la cuenta queda en **solo lectura** (puede ver y descargar lo emitido, no emitir).

> Importante: en el ambiente beta de SUNAT los comprobantes **no tienen valor legal**. Por eso la demo usa beta y la prueba gratis usa producción con las credenciales del cliente.

**Planes (estructura; precios a definir después de investigar a la competencia y hablar con clientes):**

| Plan | Para quién | Incluye |
|---|---|---|
| **Emprendedor** | Un negocio pequeño | Panel web, 1 empresa, límite mensual de comprobantes |
| **Negocio** | Negocio con más volumen | Panel web, más comprobantes, más usuarios |
| **API** | Empresas con sistema propio, integradores | Todo lo anterior + **acceso a la API** + más volumen (cuesta más) |
| **Contador** | Estudios contables | Muchas empresas por cuenta, vista central, exportaciones |

Lo que cambia entre planes: **comprobantes al mes**, **número de empresas**, **usuarios** y **acceso a la API**.

Estados de la suscripción: `prueba` → `activa` → `vencida` (solo lectura) → `cancelada`.

El **cobro automático** de la suscripción (pasarela de pago) queda para 2027; en el MVP, el estado del plan se activa manualmente.

---

## 7. Arquitectura

**Backend — `InvoiceSystemPE-API`** (.NET 10, misma arquitectura que LiquidacionPeajesNewBackend):

| Capa / proyecto | Responsabilidad |
|---|---|
| `Domain` | Entidades (Cuenta, Plan, Suscripción, Empresa, Usuario, Rol, Serie, Cliente, Producto, Comprobante, Ítem, Nota, Resumen, Baja), reglas y cálculo de totales/IGV. Sin dependencias externas. |
| `Application` | Casos de uso: registrar cuenta, configurar empresa, emitir, emitir nota, enviar resumen, anular, consultar, exportar. Validaciones. |
| `Infrastructure` | EF Core + Azure SQL, generador de XML UBL, firma XMLDSig, cliente SOAP de SUNAT/OSE, lectura de CDR, PDF, Blob Storage, Key Vault, correo. |
| `Api` | Endpoints REST, autenticación (JWT y API keys), límites por plan, documentación OpenAPI. |
| `Worker` | Segundo plano: cola de envíos, reintentos, consulta de tickets, resumen diario automático, alertas, reinicio de la demo. |
| `Tests` | Unitarias (cálculo, XML), integración contra beta, aislamiento entre empresas. |

**Frontend — `InvoiceSystemPE-UI`** (Angular + Tailwind, identidad visual de ZIARON): panel multiempresa, configuración guiada, emisión rápida (responsive para celular), vista central, demo.

**Seguridad y acceso:**
- Panel: login con **JWT** + roles por empresa.
- API pública: **API keys** por cuenta (sandbox y producción), límites de uso según plan.
- **Idempotencia** (`Idempotency-Key`): un reintento no emite dos veces el mismo comprobante.
- Certificados `.pfx` y claves SOL en **Azure Key Vault** (nunca en texto plano ni en logs).
- **Auditoría**: quién emitió, anuló o cambió qué y cuándo.

---

## 8. Infraestructura en la nube (Azure) y ambientes

**Recomendación: empezar en la nube, no con servidor propio.** Sin comprar equipos, se paga por uso, incluye copias de seguridad y alta disponibilidad, y escala cuando haya clientes. **Azure** es la opción natural por tu experiencia en Microsoft/.NET (AWS o Google Cloud también sirven, pero no aportan nada extra para este stack). Un servidor propio solo tendría sentido con mucho volumen.

**Servicios de Azure:**

| Servicio | Para qué |
|---|---|
| **Azure App Service** | Alojar la API y el Worker (.NET). |
| **Azure SQL Database** | Base de datos (empezar en un tier económico y subir según uso). |
| **Azure Blob Storage** | XML firmados, CDR, PDF y logos. Con reglas de ciclo de vida (archivar lo antiguo a menor costo) y protección contra borrado. Conservar **al menos 5 años** (confirmar el plazo exacto con un contador). |
| **Azure Key Vault** | Certificados digitales, claves SOL y secretos de la aplicación. |
| **Application Insights** | Logs, errores y métricas (saber al instante si algo falla). |
| **Correo** (Azure Communication Services o un proveedor como SendGrid/Resend) | Enviar comprobantes y alertas. |
| **Frontend** | Azure Static Web Apps o Vercel. |
| **GitHub Actions** | Compilar, probar y desplegar automáticamente en cada ambiente. |

**Ambientes:**

| Ambiente | Para qué | SUNAT |
|---|---|---|
| **Local** | Desarrollo en tu PC (SQL Server local o contenedor) | Beta |
| **Staging / pruebas** | Probar en la nube antes de publicar; también aloja la **demo** | Beta |
| **Producción** | Clientes reales | Producción (con las credenciales de cada cliente) |

Cada ambiente con su propia base de datos, almacenamiento y Key Vault. **Nunca** mezclar datos de pruebas con datos reales.

**Costos:** empezar con los tiers más económicos y usar los créditos gratuitos de Azure (cuenta nueva / programas para startups como Microsoft for Startups, a evaluar). Configurar **alertas de presupuesto** en Azure desde el primer día.

---

## 9. Alcance del MVP y cronograma (checklist)

**Ritmo:** tan rápido como se pueda, sin apuros. Meta ideal fin de año; si no alcanza, enero–febrero. Las fechas son **referenciales**; lo importante es el orden.

**Entra en el MVP:**
- Cuenta → empresas → usuarios con rol por empresa; vista central; selector de empresa.
- Factura, boleta, nota de crédito, nota de débito; PEN y USD; contado y crédito con cuotas; ítems gravados, exonerados e inafectos.
- Resumen diario y comunicación de baja.
- Firma, envío a SUNAT (beta y producción configurables), CDR, estados, reintentos, alertas básicas.
- PDF A4 y ticket con QR y logo; compartir por WhatsApp y correo.
- Panel web con configuración guiada, emisión rápida, listado, descargas, anulación, exportación a Excel.
- API pública documentada, API keys de sandbox y producción, Postman.
- Demo sin registro y estados de suscripción (prueba/activa/vencida) con activación manual.
- Azure: staging y producción.

> **Actualización 27/12/2026:** las etapas 0 a 8 están cerradas en código (las 3 a 7 se integraron a `develop` por
> PR; la 8 está en `feature/etapa-8`). Los checklists de abajo conservan el plan original como referencia histórica;
> el estado vigente y lo que sigue están en [ESTADO-INVOICESYSTEM.md](ESTADO-INVOICESYSTEM.md), y lo pendiente en
> `InvoiceSystemPE-API/docs/PENDIENTES.md`.

**Avance real (13 nov 2026):** se adelantó buena parte de las etapas 4 y 5 (usuarios, empresas, permisos, clientes y
el panel de emisión). Las etapas siguientes se reescribieron para **no repetir** lo hecho. El detalle técnico de cada
etapa está en `InvoiceSystemPE-API/docs/ETAPA-N-CONTEXTO.md`; los pendientes y dudas, en `docs/PENDIENTES.md`.

### Etapa 0 — Fundamentos y preparación ✅ (cerrada el 11 nov)
- [x] Glosario y documentación oficial de SUNAT (Excel de reglas de validación del 26.08.2026, XSD, catálogos).
- [x] Repos `InvoiceSystemPE-API` e `InvoiceSystemPE-UI`; solución .NET 10 (Clean Architecture) y proyecto Angular.
- [x] Modelo de datos completo (hoy 28 tablas) y catálogos SUNAT en tablas maestras, probados en SQL Server.
- [x] `CLAUDE.md` en ambos repos.
- [ ] Credenciales del ambiente beta: no hacen falta (beta usa `MODDATOS` y un certificado autofirmado).
- [ ] Suscripción de Azure con alertas de presupuesto → pasa a la Etapa 6.

### Etapa 1 — Dominio y XML de factura/boleta ✅ (cerrada, en `develop`)
- [x] Cálculo de totales (gravado, exonerado, inafecto, ICBPER, redondeos, monto en letras, PEN/USD) con pruebas.
- [x] XML UBL 2.1 de factura y boleta validado contra los XSD; validador previo al envío.
- [x] Forma de pago contado / crédito con cuotas.

### Etapa 2 — Firma, envío a SUNAT y CDR ✅ (cerrada el 13 nov, PR a `develop`)
- [x] Series y correlativo sin saltos ni duplicados (transacción con bloqueo).
- [x] Firma XMLDSig, ZIP, cliente SOAP (`sendBill`; `sendSummary` y `getStatus` escritos para la Etapa 3).
- [x] Lectura del CDR y traducción de los 2077 códigos de SUNAT a mensajes claros.
- [x] Estados, almacenamiento de XML/CDR, reintentos con espera creciente en el Worker, idempotencia.
- [x] Fecha de emisión hasta 3 días atrás; factura al crédito con cuotas; consulta de RUC/DNI al emitir.
- [x] Panel: emitir (rápido y con teclado), lista con semáforo, detalle, reenviar, descargas, series.
- [ ] 🎯 Primera factura y boleta **aceptadas en beta**: prueba en la PC de Wilmer (no bloquea la Etapa 3).

### Etapa 3 — Notas, baja, resumen diario y PDF (siguiente, rama `feature/etapa-3`)
Detalle: `InvoiceSystemPE-API/docs/ETAPA-3-CONTEXTO.md`.
- [ ] Nota de crédito (catálogo 09) y nota de débito (catálogo 10), con las reglas que entran en 2027.
- [ ] Comunicación de baja (facturas) y resumen diario (anulación de boletas), con tickets.
- [ ] Worker: consulta de tickets; `getStatusCdr` para el código 1033.
- [ ] PDF **A4 y ticket 80 mm** con QR, hash y logo.
- [ ] Panel: emitir nota y anular desde el detalle, listas de notas, "Resúmenes y bajas", descargar e imprimir PDF.
- **Entregable:** ciclo completo en beta: emitir, corregir, anular y entregar el PDF.

### Etapa 4 — Cuentas, credenciales de producción, productos y API pública (implementada en `feature/etapa-4`; validación integral diferida)
Ya hecho (adelantado): registro e inicio de sesión (JWT + cookie de refresco, sesión única), empresas, perfiles con
permisos, usuarios por empresa (contraseña temporal), clientes y consulta de RUC/DNI, OpenAPI/Swagger.
- [x] Suscripciones (prueba / activa / vencida) y límites por plan (empresas, usuarios, comprobantes).
- [x] Credenciales de producción: pantalla "Certificado digital" (subir `.pfx` y usuario SOL), guardado en Key Vault.
- [x] Productos: mantenimiento y elegirlos al emitir.
- [x] **API keys** de sandbox y producción; límites de uso; los mismos endpoints de emisión con API key.
- [x] Ejemplos en OpenAPI y **colección de Postman**.
- **Entregable:** implementado en código; falta prueba funcional integral con Key Vault y SUNAT beta, diferida por Wilmer.

### Etapa 5 — Panel completo
Ya hecho (adelantado): login, registro, elegir empresa, emisión rápida, listado con semáforo, usuarios, perfiles,
clientes, series, Mi perfil, selector de fechas y mensajes.
- [ ] Panel principal con datos reales (hoy, datos de ejemplo) y vista central multiempresa.
- [ ] **Configuración guiada** de la empresa (logo, certificado, usuario SOL, series) con barra de avance.
- [ ] Compartir por WhatsApp y correo; alertas en el panel; exportar a Excel; reportes de ventas.
- [ ] Gestión de API keys.
- **Entregable:** un usuario sin conocimientos técnicos configura su empresa y emite una boleta.

### Etapa 6 — Azure, correo, demo, calidad y seguridad
- [ ] Suscripción de Azure con alertas; **staging** y **producción** (App Service, Azure SQL, Blob, Key Vault,
  Application Insights); despliegue con GitHub Actions.
- [ ] Servicio de correo: verificación de la cuenta, recuperar contraseña, envío del comprobante, alertas.
- [ ] **Demo sin registro** en staging (empresa ficticia, reinicio periódico).
- [ ] Revisión de seguridad (aislamiento entre empresas, secretos, entradas), copias de seguridad, IP real tras el proxy.
- [ ] Pruebas de integración contra beta para todos los tipos de comprobante.
- **Entregable:** plataforma en internet (staging) con demo pública emitiendo en beta.

### Etapa 7 — Cierre del MVP (enero)
- [ ] Corrección de errores; guía rápida del panel y guía de integración de la API.
- [ ] Landing (`/productos/facturacion`): botón "Probar demo", planes, video de 60 s.
- [ ] Checklist de paso a producción (sección 10) y 2–3 clientes piloto (idealmente un contador).
- **Entregable:** 🎯 **MVP completo**, listo para pilotos.

---

## 10. Después del MVP (hoja de ruta 2027)

- [ ] Paso a producción con pilotos: certificado digital real de cada empresa, usuario secundario SOL, plazos de envío vigentes confirmados.
- [ ] Revisar normas que entran en vigor el **1 de enero de 2027** (RS 000048-2026).
- [ ] Definir precios (competencia + entrevistas) y **cobro automático** de suscripciones.
- [ ] Guía de remisión electrónica (servicio REST de SUNAT con token).
- [ ] Detracciones, retenciones, percepciones, anticipos, exportación.
- [ ] Carga masiva de comprobantes desde Excel o desde una foto.
- [ ] Funcionalidades 14–22 de la sección 5 (webhooks, descarga masiva, SIRE, recurrentes, cobranza, portal público, asistente IA, status page, referidos).
- [ ] Integración con Restaurant OS.
- [ ] Evaluar inscripción como **PSE** (con la empresa ya constituida).

---

## 11. Riesgos y fuentes oficiales

| Riesgo | Cómo evitarlo |
|---|---|
| Rechazos por cálculos o redondeos | Pruebas unitarias del cálculo desde la Etapa 1. |
| Correlativos duplicados o saltados | Asignación en transacción con bloqueo por serie. |
| SUNAT caído o lento | Cola de reintentos: nada se pierde. |
| Filtrar datos entre empresas | Filtro global por empresa + pruebas de aislamiento. |
| Robo de certificados o claves SOL | Key Vault; nunca en logs ni texto plano. |
| Cambios normativos | Revisar resoluciones de SUNAT cada mes; tasas y plazos configurables. |
| Costos de nube que crecen sin control | Tiers económicos + alertas de presupuesto. |
| Querer hacer todo a la vez | Respetar el alcance del MVP; lo demás a la sección 10. |

**Fuentes oficiales:**
- Portal de comprobantes electrónicos de SUNAT: https://cpe.sunat.gob.pe
- SEE – Del Contribuyente: https://cpe.sunat.gob.pe/sistema_emision/see_contribuyente
- PSE: https://cpe.sunat.gob.pe/aliados/pse · OSE: https://cpe.sunat.gob.pe/aliados/ose
- Manual de servicios de la Guía de Remisión Electrónica: https://cpe.sunat.gob.pe/sites/default/files/inline-files/Manual_Servicios_GRE%20(1).pdf
- Resumen de la RS 000048-2026/SUNAT y su postergación al 1/1/2027: https://sovos.com/es/cambios-regulatorios/iva/peru-boleta-venta-electronica-rs-000048-2026-sunat/
- Legislación de SUNAT: https://www.sunat.gob.pe/legislacion/superin/

> Los plazos de envío y algunas reglas cambian por resolución. Antes de producción, confirmar lo vigente con SUNAT o un contador.

---

## 12. Bitácora de decisiones

| Fecha | Decisión |
|---|---|
| 2026-11-03 | La facturación electrónica es el **primer producto** de ZIARON; Restaurant OS consumirá su API. |
| 2026-11-10 | No llevar el curso externo; construir con la documentación oficial. Producto = **panel web multiempresa + API pública** sobre el mismo backend. |
| 2026-11-10 | Modelo **Cuenta → Empresas → Usuarios** (un usuario maneja varias empresas, rol por empresa); contadores como cliente estratégico. |
| 2026-11-10 | Demo sin registro (beta) + prueba gratis + planes; la API cuesta más. Precios y cobro automático en 2027. |
| 2026-11-10 | Infraestructura en **Azure** (no servidor propio): ambientes local, staging y producción. |
| 2026-11-10 | Meta **flexible**: ideal fin de año, aceptable enero–febrero 2027. |
| 2026-11-10 | **Nombres**: los productos NO llevan el nombre de la empresa (puede cambiar si no se registra/constituye como ZIARON). Repos `InvoiceSystemPE-API` / `InvoiceSystemPE-UI` (PE = Perú, la facturación SUNAT es solo para Perú); namespaces `InvoiceSystemPE.*`. La autoría de la empresa va como "firma" (metadatos del ensamblado, pie del panel, documentación), no en el nombre. Nombre comercial: a definir más adelante. |
| 2026-11-12 | Boletas enviadas **una por una con `sendBill`**; el resumen diario se usa para anularlas. |
| 2026-11-13 | **Sesión única** por usuario y una empresa por sesión (todas las pestañas); la API rechaza una llamada hecha con otra empresa (409). |
| 2026-11-13 | En pantalla todo es electrónico: "Factura electrónica", "Boleta electrónica", "Nota de crédito electrónica". |
| 2026-11-13 | Fecha de emisión hasta **3 días atrás** (R. S. 000003-2023/SUNAT); factura al contado o al crédito con cuotas. |
| 2026-11-13 | Todo proceso se **confirma** antes de hacerse; mensajes con SweetAlert2 y fechas con flatpickr (traídos de Peajes, con el estilo de la app). |
| 2026-11-13 | **Etapa 2 cerrada**; etapas 3–7 reorganizadas según lo ya hecho. |
