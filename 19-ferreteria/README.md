# Sistema para ferreterías

> **Estado: idea inicial (27/12/2026), por planificar.** Este documento recoge lo que Wilmer planteó para que el
> agente que planifique el producto parta del mismo contexto. Nada de esto está diseñado ni decidido en detalle.

---

## Por qué este producto ahora

- La idea original era empezar por el sistema gastronómico (hoy "Restaurant OS", ver
  [04-restaurant-os](../04-restaurant-os/README.md)), pero su alcance (salón, cocina, delivery, multi-rubro) hace que
  tome más tiempo.
- Un **sistema para ferreterías** puede salir antes: la facturación electrónica ya está casi completa
  ([estado de InvoiceSystemPE](../13-billing/ESTADO-INVOICESYSTEM.md)) y el nuevo producto se conecta a su API en vez
  de rehacerla.
- Decisión de Wilmer (27/12/2026): **el sistema para ferreterías va antes que Restaurant OS** (ver
  [18-decisions](../18-decisions/README.md)).

## Para quién

Ferreterías y tiendas que venden materiales y productos de construcción y para el hogar (Perú).

## Ideas iniciales de Wilmer

- **Punto de venta (POS) integrado**: la persona que atiende (el ferretero) atiende a sus clientes desde su pantalla.
- **Cotizaciones** de materiales de construcción para el cliente, hechas desde el mismo punto de venta o módulo.
- **Inventario y kardex**.
- Las tareas del día a día y del mes de una ferretería (por levantar con el agente que planifique).
- **Facturación electrónica** a través de la API de InvoiceSystemPE (boleta, factura, notas, guías de remisión para
  despachos).

## Preguntas abiertas (para la planificación)

- Alcance del MVP: ¿qué módulos son indispensables para que una ferretería lo use desde el primer día?
- ¿La cotización se convierte en venta (y en comprobante) con un clic? ¿Vigencia de precios en la cotización?
- Inventario: unidades y fracciones (metro, kilo, caja, unidad), almacenes o un solo local, stock mínimo, compras a
  proveedores.
- Clientes frecuentes (maestros de obra, constructoras), crédito y cuentas por cobrar.
- Caja: apertura, cierre, medios de pago.
- Despachos a obra con guía de remisión.
- ¿Multiempresa y multisede desde el inicio, como InvoiceSystemPE?
- Nombre comercial (los productos **no** llevan el nombre de la empresa; ZIARON firma como autora) y subdominio
  (`ferreteria.ziaron.com` previsto en el plan de despliegue; código de producto `fer`).

## Lo que se reutiliza de InvoiceSystemPE

- **Forma de trabajo** y estándares: [06-engineering](../06-engineering/README.md).
- **Arquitectura y stack** (.NET + Angular, capas, pruebas, analizadores): [05-architecture](../05-architecture/README.md)
  y la sección 5 del [estado de InvoiceSystemPE](../13-billing/ESTADO-INVOICESYSTEM.md).
- **Infraestructura**: la misma plantilla de Azure del [plan de despliegue](../07-infrastructure/PLAN-DESPLIEGUE-AZURE.md)
  (sección 7, "Agregar un producto nuevo").
- **Facturación**: API pública v1 con API key de la empresa y webhooks (`InvoiceSystemPE-API/docs/publico/v1/`).
- A evaluar: si cuentas, usuarios, permisos y suscripciones se comparten entre productos (una "cuenta ZIARON") o
  cada producto tiene los suyos por ahora.

## Siguiente paso

Que el agente de planificación proponga, con Wilmer: PRD del MVP, módulos y flujos principales, modelo de datos
inicial, integración con la API de facturación y etapas de trabajo (paso a paso, como en InvoiceSystemPE).
