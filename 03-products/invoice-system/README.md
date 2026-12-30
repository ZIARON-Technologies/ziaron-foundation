# Facturación

Esta sección documenta la plataforma de facturación de ZIARON, incluyendo facturación electrónica, planes, suscripciones, pagos, comprobantes, integración tributaria y procesos administrativos relacionados.

---

## Contexto

Billing Platform forma parte del ecosistema de productos (ver [03-products](../README.md)). El dominio de producción previsto es **invoicesystem.ziaron.com**; el esquema completo se encuentra en el [plan de despliegue](../../08-infrastructure/PLAN-DESPLIEGUE-AZURE.md#4-dominios-y-subdominios).

Facturación electrónica también aparece como módulo de administración dentro de Restaurant OS (ver [03-products/restaurant-os](../restaurant-os/README.md)), y es el **primer producto** de ZIARON: Fase 1 del roadmap (ver [05-roadmap](../../05-roadmap/README.md)). Restaurant OS consumirá su API.

## Estado actual

👉 **[ESTADO-INVOICESYSTEM.md](ESTADO-INVOICESYSTEM.md)** — avance, funcionalidades, tecnología, estructura del
backend y del frontend, forma de trabajo, cuentas y servicios, despliegue y lo que sigue (27/12/2026).

## Plan de construcción

👉 **[PLAN-FACTURACION.md](PLAN-FACTURACION.md)** — documento principal del producto:

- Glosario completo (factura, boleta, notas, resumen diario, baja, CDR, SEE/OSE/PSE, IGV, catálogos…).
- Flujo de emisión con SUNAT.
- Modelo **Cuenta → Empresas → Usuarios** (un usuario maneja varias empresas, rol por empresa).
- Propuesta de valor (22 funcionalidades priorizadas MVP / 2027).
- Demo sin registro, prueba gratis y estructura de planes (la API cuesta más).
- Arquitectura y cronograma originales. El stack y avance vigentes se consultan en [estado](ESTADO-INVOICESYSTEM.md), y los ambientes acordados en el plan de despliegue.
- Alcance y cronograma históricos por etapas con checklist; no representan el avance actual.

## Decisiones clave

- Es el **primer producto** de ZIARON (Fase 1). Restaurant OS y futuros productos consumen su API.
- Producto = **panel web multiempresa + API pública** para integradores, sobre el mismo backend.
- Se construye con la documentación oficial de SUNAT (sin curso externo).
- Infraestructura en la nube (Azure), no servidor propio.
- Meta original: MVP en el ambiente beta de SUNAT a fin de 2026 o enero–febrero de 2027; consultar el estado actual para el avance posterior.
- Repos: `InvoiceSystemPE-API` (backend) e `InvoiceSystemPE-UI` (frontend).

## Estado

Etapas 0 a 8 cerradas en código (27/12/2026); ciclo completo aceptado en SUNAT beta (factura, boleta, notas, baja y
resumen). Sigue el despliegue en Azure y los pilotos. Detalle en [ESTADO-INVOICESYSTEM.md](ESTADO-INVOICESYSTEM.md);
pendientes técnicos en `InvoiceSystemPE-API/docs/PENDIENTES.md`.
