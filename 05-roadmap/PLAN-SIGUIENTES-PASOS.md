# Plan de siguientes pasos — ZIARON Technologies

> Creado el 2026-10-31. Documento vivo: marcar `[x]` lo avanzado y anotar
> decisiones. Orden sugerido de arriba hacia abajo; los bloques A y B pueden
> avanzar en paralelo.

> **Actualización de prioridades:** el orden acordado es InvoiceSystemPE → Hardware Store System → Restaurant OS.
> InvoiceSystemPE se prepara para despliegue y pilotos, mientras la planificación de ferreterías avanza en paralelo.
> Las secciones históricas de abajo conservan ideas y tareas para consulta; sus fechas, orden, servicios, versiones y
> casillas no deben interpretarse automáticamente como el estado actual. Ver el [roadmap vigente](README.md), el
> [estado de InvoiceSystemPE](../03-products/invoice-system/ESTADO-INVOICESYSTEM.md) y el
> [plan de ferreterías](../03-products/hardware-store-system/README.md).

## Prioridades y landing

1. **InvoiceSystemPE:** continuar preparación para Azure, validación y pilotos según su estado documentado.
2. **Hardware Store System:** levantar procesos reales de ferreterías, definir visión, módulos, flujos y etapas; la integración de facturación se apoya en InvoiceSystemPE. Su nombre comercial definitivo está por confirmar.
3. **Restaurant OS:** conservar la investigación y planificación gastronómica para una etapa posterior a ferreterías.
4. **Landing:** alinear portafolio, roadmap y textos con ese orden. Presentar facturación como producto en desarrollo y preparación para pilotos; ferreterías como planificación; Restaurant OS como futuro. Revisar también descripciones SEO, página de facturación y FAQ gastronómica. No prometer fechas ni funciones no validadas.

La web debe revisarse en su propio repositorio antes de decidir cómo presentar ferreterías y si requiere una página específica.

---

## Decisión pendiente: nombre comercial de "Restaurant OS"

El producto no es solo para restaurantes: apunta a pollerías, pizzerías,
chifas, cafeterías, juguerías, dark kitchens y todo negocio gastronómico.
"Restaurant OS" funciona como nombre interno, pero como marca comercial
deja fuera a parte del público y está en inglés.

Criterios: que cubra toda la gastronomía, se pronuncie fácil en Perú, se
pueda registrar en INDECOPI, tenga dominio/redes disponibles y conviva con
la marca ZIARON ("<Nombre> by ZIARON").

| Opción | Idea | A favor | En contra |
|---|---|---|---|
| **ZIARON Gastro** | Producto con apellido de la marca madre | Claro, abarca toda la gastronomía, refuerza ZIARON, fácil de registrar junto a la marca | Menos "cálido" |
| **Sazón** | El toque de cada cocina peruana | Muy peruano, memorable, emocional | Nombre común: verificar marca y dominio |
| **Comanda** | El pedido que va a cocina | Lo entiende cualquier dueño de restaurante | Ya existen sistemas con ese nombre |
| **Fogón** | El corazón de la cocina | Cálido, corto, distintivo | Menos obvio para cafeterías/juguerías |
| **Mesa** | Del salón a la mesa | Simple, internacional | Muy genérico, difícil de registrar |

> **Criterio (2026-11-10):** los productos NO llevan el nombre de la
> empresa (podría cambiar si no se registra como ZIARON). Por eso las
> opciones con "ZIARON" quedan descartadas; la empresa firma como autora
> ("by …"), no en el nombre.

~~Recomendación: **ZIARON Gastro** como nombre comercial~~ (descartada por el criterio anterior). Recomendación anterior: **ZIARON Gastro** como nombre comercial (o "Sazón by ZIARON"
si se busca más calidez), y `gastro` como nombre técnico de repos/subdominios
(`gastro.ziaron.com`, repo `ziaron-gastro`). Antes de decidir: buscar en
INDECOPI (marcas, clase 9 y 42), dominio `.com`/`.pe` y redes.

- [ ] Elegir nombre y verificar INDECOPI, dominio y redes.
- [ ] Renombrar en `ziaron-foundation` (03-products y restaurant-os) y en
      `ziaron-website` (`FEATURED_PRODUCTS`, `PRODUCTS`, ruta
      `/productos/restaurant-os` → nueva ruta con redirección, textos, SEO).

---

## A. Landing (ziaron-website) — lanzamiento

Rama `feature/landing-v2` con fases 0–6 hechas (ver
`ziaron-website/docs/PLAN-LANDING-V2.md`).

### A1. Correos con la marca (EmailJS)
Formspree solo personaliza plantillas en el plan Business (~US$ 60–90/mes).
- [ ] Crear cuenta en EmailJS (plan gratis ~200 envíos/mes, 2 plantillas) y
      conectar Gmail como servicio.
- [ ] Diseñar 2 plantillas HTML con el estilo ZIARON:
  - Notificación interna (datos ordenados + etiqueta de origen).
  - Respuesta automática al cliente ("recibimos tu solicitud…").
- [ ] Publicar el logo como PNG en `ziaron.com/brand/email/` (los correos no
      muestran SVG).
- [ ] Cambiar `LeadFormComponent` de Formspree a `@emailjs/browser`
      (Service ID, Public Key, Template IDs en `site.config.ts`).
- [ ] Restringir EmailJS al dominio `ziaron.com`.

### A2. Publicación
- [ ] Push de `feature/landing-v2` y merge a `develop` → `master`.
- [ ] Proyecto en Vercel (Angular, output `dist/ziaron-website/browser`),
      dominio `ziaron.com` + `www`, activar Web Analytics.
- [ ] Verificar: rutas prerenderizadas, 404, formularios en producción,
      vista previa al compartir por WhatsApp/LinkedIn.
- [ ] Google Search Console: verificar dominio y enviar `sitemap.xml`.
- [ ] Lighthouse sobre el sitio publicado (meta 90+ en todo).

### A3. Canales y legal
- [ ] Correo con dominio `contacto@ziaron.com` (Zoho Mail gratis o Google
      Workspace) → `SITE.email`.
- [ ] Número de WhatsApp Business → `SITE.whatsapp`.
- [ ] Reservar redes sociales (Instagram, Facebook, LinkedIn, TikTok) y
      agregarlas al footer.
- [ ] Revisión de Privacidad y Términos con un abogado.
- [ ] Libro de reclamaciones virtual cuando haya venta.

### A4. Mejoras posteriores
- [ ] Decidir contraste de `--text-dim` (accesibilidad AA en labels pequeños).
- [ ] Capturas reales del producto cuando exista el MVP (reemplazar la
      "vista conceptual").
- [ ] Página de precios cuando se definan los planes.
- [ ] Blog / casos de éxito (SEO) cuando haya pilotos.

---

## B. Validación de mercado (lo más importante antes de programar de más)

- [ ] Guion de entrevista (15–20 min) para dueños de negocios gastronómicos.
- [ ] Entrevistar 10–15 negocios de la zona (pollerías, pizzerías, chifas,
      cafeterías): cómo toman pedidos, cómo cuadran caja, qué sistema usan,
      cuánto pagan, qué les duele más.
- [ ] Difundir la landing (WhatsApp, Facebook de negocios locales) y medir
      registros en la lista de espera. Meta inicial: 20 registros.
- [ ] Elegir 3–5 negocios piloto (gratis o con descuento a cambio de
      feedback y testimonio).
- [ ] Con los resultados, priorizar el alcance del MVP (sección C).

---

## C. Producto gastronómico (hoy "Restaurant OS")

### C1. Definición
- [ ] PRD del MVP: problema, usuarios (dueño, cajero, mozo, cocina,
      repartidor), alcance, métricas de éxito.
- [ ] Casos de uso y flujos principales (pedido en salón, QR, delivery, cierre de caja).
- [ ] Wireframes de las pantallas clave.
- [ ] Modelo de datos multi-tenant (empresa → sedes → usuarios/roles → carta → pedidos → caja).

### C2. Arquitectura (stack del usuario)
- [ ] API en .NET 10 (misma arquitectura que LiquidacionPeajesNewBackend).
- [ ] Panel y POS en Angular; POS como PWA con modo offline y sincronización.
- [ ] Azure SQL multi-tenant (aislamiento por `TenantId` + filtros globales).
- [ ] Agente local de impresión: Worker Service .NET + SignalR → ESC/POS en
      impresora térmica, con cola local si se cae internet.
- [ ] Autenticación y roles (base de la futura Identity Platform).
- [ ] Repos: `ziaron-gastro-api`, `ziaron-gastro-web` (o el nombre elegido),
      `shared-dotnet`, `shared-angular`.

### C3. MVP (orden sugerido)
1. [ ] Core: empresas, sedes, usuarios, roles, turnos.
2. [ ] Carta: categorías, productos, combos, precios.
3. [ ] Pedidos de salón (mesas) + comanda a cocina (pantalla KDS) + impresión.
4. [ ] Caja: apertura, cobro, medios de pago, cierre y reporte del día.
5. [ ] Menú QR con pedido desde la mesa.
6. [ ] Diferenciador: pantallas TV con carta, combos y promociones.
7. [ ] Delivery propio + seguimiento de repartidores (después del piloto).
8. [ ] Facturación electrónica integrada (cuando exista la sección D).

### C4. Pilotos
- [ ] Instalar en 3–5 negocios, medir uso real, iterar cada semana.
- [ ] Definir planes y precios con datos de los pilotos.

---

## D. Facturación electrónica (Billing Platform / InvoiceSystemPE)

Producto separado, reutilizable por el producto gastronómico y por cualquier
negocio. **Plan detallado y cronograma:**
[Plan de facturación](../03-products/invoice-system/PLAN-FACTURACION.md) — el
checklist de ese documento reemplaza al de esta sección.
- [ ] Conectar repos `InvoiceSystemPE-API` e `InvoiceSystemPE-UI` (hoy no
      visibles para Claude en GitHub: revisar permisos de la app).
- [ ] Motor: generación de XML UBL 2.1, firma digital, envío a SUNAT/OSE,
      lectura del CDR, reintentos y almacenamiento de XML/CDR/PDF.
- [ ] Multi-empresa: RUC y certificado digital por cliente.
- [ ] Comprobantes: boleta, factura, nota de crédito, nota de débito,
      resumen diario, comunicación de baja.
- [ ] API pública + panel web; integración con el producto gastronómico.
- [ ] A futuro: inscripción como PSE; OSE solo con empresa constituida,
      capital y volumen (persona jurídica + carta fianza).

---

## E. Empresa

- [ ] Constituir ZIARON Technologies S.A.C. (luego: RUC en el footer del sitio
      y en las páginas legales).
- [ ] Registrar la marca ZIARON (y la del producto) en INDECOPI.
- [ ] Crear la organización de GitHub y mover los repos.
- [ ] Mantener el ingreso actual mientras el producto valida: meta para dar
      el salto = ingresos del producto que cubran gastos básicos 3–6 meses seguidos.

---

## Orden sugerido original (histórico, reemplazado)

| Cuándo | Foco |
|---|---|
| Próxima sesión | A1 (EmailJS) + A2 (publicar landing) + decidir nombre del producto |
| Semanas 1–3 | B (validación: negocios que facturan + restaurantes) + A3 (correo, WhatsApp, redes) + D (PRD y modelo de datos de facturación) |
| Semanas 4–10 | **D: MVP de facturación electrónica (primer producto)** + C1 (PRD de Restaurant OS) |
| Semanas 10–14 | Pilotos de facturación + C2–C3 (MVP de Restaurant OS sobre la API de facturación) |

> Este calendario es histórico y ya no representa el orden vigente: ferreterías se prioriza antes de Restaurant OS.
> La decisión de que la facturación electrónica sea el primer producto se mantiene.
