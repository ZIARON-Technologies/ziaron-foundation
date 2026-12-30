# Hardware Store System

Nombre de trabajo acordado para el sistema de ferreterías; repositorios previstos `HardwareStoreSystem-API` y `HardwareStoreSystem-UI`. El nombre comercial definitivo queda por confirmar.

> **Estado: idea inicial (27/12/2026), por planificar.** Este documento recoge lo que Wilmer planteó para que el
> agente que planifique el producto parta del mismo contexto. Nada de esto está diseñado ni decidido en detalle.

---

## Por qué este producto ahora

- La idea original era empezar por el sistema gastronómico (hoy "Restaurant OS", ver
  [03-products/restaurant-os](../restaurant-os/README.md)), pero su alcance (salón, cocina, delivery, multi-rubro) hace que
  tome más tiempo.
- Un **sistema para ferreterías** puede salir antes: la facturación electrónica ya está casi completa
  ([estado de InvoiceSystemPE](../invoice-system/ESTADO-INVOICESYSTEM.md)) y el nuevo producto se conecta a su API en vez
  de rehacerla.
- Decisión de Wilmer (27/12/2026): **el sistema para ferreterías va antes que Restaurant OS** (ver
  [decisiones](../../12-decisions/README.md)).

## Para quién

Ferreterías y tiendas que venden materiales y productos de construcción y para el hogar (Perú).

## Visión y flujos en exploración

Un sistema web adaptable a computadora, tablet y teléfono que ayude a ferreterías peruanas a atender con rapidez y controlar su operación, desde negocios pequeños hasta aquellos con más almacenes o sucursales. Las siguientes capacidades forman la visión conversada; su prioridad, alcance y viabilidad se definirán con usuarios reales.

- **Punto de venta (POS) integrado**: la persona que atiende (el ferretero) atiende a sus clientes desde su pantalla.
- **Cotizaciones** de materiales de construcción para el cliente, hechas desde el mismo punto de venta o módulo.
- **Inventario y kardex**.
- Las tareas del día a día y del mes de una ferretería (por levantar con el agente que planifique).
- **Facturación electrónica** a través de la API de InvoiceSystemPE (boleta, factura, notas, guías de remisión para
  despachos).
- Catálogo con categorías, marcas, medidas y presentaciones; búsqueda manual o por código, lector de barras, imágenes, importación desde Excel y precios por público, mayorista o contratista.
- Cotizaciones con materiales y cantidades elegidos por el ferretero, vigencia y conversión a venta. Una eventual ayuda de cálculo requiere investigación y revisión profesional; no sustituye estudios, planos ni diseño de obra.
- Compras y proveedores: pedidos y recepción de mercadería conectados con inventario; kardex, valorización, stock mínimo, almacenes y traslados con recepción confirmada.
- Caja por turno, pagos en efectivo, tarjeta y billeteras, crédito o fiado con abonos, cuentas por cobrar y pagar, reportes, clientes y seguimiento comercial.
- Exploración futura: alquiler de equipos, transporte y retiro de desmonte, tienda web, marketplace, contabilidad, tesorería, planilla, libro de reclamaciones y roles con auditoría.
- POS, lector e impresora de tickets; distinguir el registro manual de Yape o Plin de una integración con confirmación automática. La compatibilidad y condiciones de Culqi, Izipay u otros proveedores están pendientes de evaluación.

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
  (`hardwarestore.ziaron.com` previsto en el plan de despliegue; código de producto `hss`).

## Lo que se reutiliza de InvoiceSystemPE

- **Forma de trabajo** y estándares: [07-engineering](../../07-engineering/README.md).
- **Arquitectura y stack** (.NET + Angular, capas, pruebas, analizadores): [06-architecture](../../06-architecture/README.md)
  y la sección 5 del [estado de InvoiceSystemPE](../invoice-system/ESTADO-INVOICESYSTEM.md).
- **Infraestructura**: la misma plantilla de Azure del [plan de despliegue](../../08-infrastructure/PLAN-DESPLIEGUE-AZURE.md)
  (sección 7, "Agregar un producto nuevo").
- **Facturación**: API pública v1 con API key de la empresa y webhooks (`InvoiceSystemPE-API/docs/publico/v1/`).
- A evaluar: si cuentas, usuarios, permisos y suscripciones se comparten entre productos (una "cuenta ZIARON") o
  cada producto tiene los suyos por ahora.

## Siguiente paso

Revisar con Wilmer el [plan preliminar de construcción](PLAN-CONSTRUCCION.md): estructura propuesta, módulos, etapas, integración y despliegue. Después se definirá el PRD del MVP y se dividirá cada etapa en pasos verificables; aún no se ha iniciado la implementación.
