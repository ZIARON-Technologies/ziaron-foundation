# Facturación

Esta sección documenta la plataforma de facturación de ZIARON, incluyendo facturación electrónica, planes, suscripciones, pagos, comprobantes, integración tributaria y procesos administrativos relacionados.

---

## Contexto

Billing Platform forma parte del ecosistema de productos (ver [03-products](../03-products/README.md)). Subdominio previsto: **billing.ziaron.com**.

Facturación electrónica también aparece como módulo de administración dentro de Restaurant OS (ver [04-restaurant-os](../04-restaurant-os/README.md)), y es el **primer producto** de ZIARON: Fase 1 del roadmap (ver [09-roadmap](../09-roadmap/README.md)). Restaurant OS consumirá su API.

## Plan de construcción

👉 **[PLAN-FACTURACION.md](PLAN-FACTURACION.md)** — documento principal del producto:

- Glosario completo (factura, boleta, notas, resumen diario, baja, CDR, SEE/OSE/PSE, IGV, catálogos…).
- Flujo de emisión con SUNAT.
- Modelo **Cuenta → Empresas → Usuarios** (un usuario maneja varias empresas, rol por empresa).
- Propuesta de valor (22 funcionalidades priorizadas MVP / 2027).
- Demo sin registro, prueba gratis y estructura de planes (la API cuesta más).
- Arquitectura (.NET 10 + Angular) e infraestructura en **Azure** (local, staging, producción).
- Alcance del MVP y cronograma por etapas con checklist.

## Decisiones clave

- Es el **primer producto** de ZIARON (Fase 1). Restaurant OS y futuros productos consumen su API.
- Producto = **panel web multiempresa + API pública** para integradores, sobre el mismo backend.
- Se construye con la documentación oficial de SUNAT (sin curso externo).
- Infraestructura en la nube (Azure), no servidor propio.
- Meta flexible: MVP en el ambiente beta de SUNAT idealmente a fin de 2026; aceptable enero–febrero 2027.
- Repos: `InvoiceSystemPE-API` (backend) e `InvoiceSystemPE-UI` (frontend).

## Estado

Planificación lista (2026-11-10). **Desarrollo aún no iniciado**: la Etapa 0 (estructura de backend y frontend) arranca cuando se indique.
