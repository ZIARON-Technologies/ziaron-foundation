# Plan preliminar de construcción — Hardware Store System

> **Estado: propuesta para conversar con Wilmer.** No autoriza iniciar desarrollo ni fija fechas, alcance final o arquitectura definitiva. Los checklists son propuestas; cada etapa se desglosará en pasos pequeños y se validará con el usuario antes de avanzar. Primero funcionalidad local; Azure y publicación en las etapas finales.

## 1. Objetivo y criterios

Crear un sistema web para ferreterías peruanas que facilite una atención rápida y el control de la operación, adaptable a computadoras, tablets y celulares. Empezar con un flujo útil para un negocio real y evolucionar sin obligarlo a usar módulos innecesarios. La visión completa y las ideas pendientes están en el [README del producto](README.md).

**Orden del ecosistema:** InvoiceSystemPE es el primer producto; este es el segundo, y Restaurant OS viene después. La planificación puede avanzar mientras se despliega InvoiceSystemPE. No se prometen fechas ni funcionalidades hasta validar el alcance.

## 2. Referencia técnica y propuesta

Se revisaron localmente la solución y documentación de `InvoiceSystemPE-API`, el proyecto `InvoiceSystemPE-UI`, sus reglas de trabajo, proyectos .NET y dependencias Angular. El backend usa .NET 11, capas con dependencias verificadas, SQL Server/EF Core, WebAPI y Worker; el frontend usa Angular 22, standalone, signals, OnPush, Tailwind 4, y carpetas `core`, `features`, `layout` y `shared`. Se reutilizan los **criterios y experiencia**, evaluando cada componente para el nuevo dominio; no se presupone copiar tablas, lógica tributaria ni compartir datos de clientes.

**Propuesta:** monolito modular en capas con .NET 11/ASP.NET Core y SQL Server/EF Core; Angular 22 y Tailwind con interfaz responsive. Backend `HardwareStoreSystem-API` y frontend `HardwareStoreSystem-UI`; código `hss`. Usar la versión compatible con las herramientas disponibles al iniciar. La arquitectura es una propuesta: cada adaptación se confirma antes de implementarla.

Backend propuesto, siguiendo la organización de InvoiceSystemPE:

| Proyecto | Función |
|---|---|
| `HardwareStoreSystem.Common` | Tipos y constantes comunes que realmente se necesiten. |
| `HardwareStoreSystem.Domain` | Entidades, reglas y contratos del negocio ferretero. |
| `HardwareStoreSystem.Application` | Casos de uso y validaciones por módulo. |
| `HardwareStoreSystem.Infrastructure` | EF Core, persistencia, adaptadores de servicios externos y archivos. |
| `HardwareStoreSystem.WebAPI` | Endpoints, autenticación, autorización y composición. |
| `HardwareStoreSystem.Worker` | Procesos en segundo plano, solo cuando el primer flujo lo necesite. |
| `HardwareStoreSystem.UnitTests` y `IntegrationTests` | Reglas, arquitectura, persistencia y flujos entre componentes. |

`Domain` no conoce infraestructura; `Application` depende del dominio y contratos, no de proveedores; API y Worker componen los servicios. Separar proyectos adicionales para documentos o integraciones solo si existe una necesidad real. En UI: `core` (servicios, modelos, guardas), `features` (módulos), `layout` y `shared`; contratos API coordinados entre ambos agentes. Catálogo, inventario, compras, ventas, caja e integración de facturación son límites iniciales sujetos a validación.

Se aplican las [reglas de ingeniería](../../07-engineering/README.md): trabajo local, español en documentación e interfaz, nombres técnicos en inglés, calidad y pruebas, sin secretos en código ni mensajes, y sin commits, push ni PR por agentes. Crear `README.md`, `CLAUDE.md` y `docs/PENDIENTES.md` por repo cuando se creen los proyectos. No compartir identidad entre productos hasta decidirlo; multiempresa, multisede y permisos requieren diseño y pruebas de aislamiento desde su introducción.

## 3. Trabajo conjunto y validación

- Este agente se ocupa principalmente del backend; el otro agente, principalmente del frontend. Cualquiera puede hacer un ajuste puntual en el otro cuando sea necesario, comunicando archivos y consecuencias.
- Antes de un flujo acordar contrato, estados, errores y criterios de aceptación. Evitar editar simultáneamente el mismo archivo; comunicar cambios y revisar el trabajo local antes de modificarlo.
- Cada paso deja backend y UI coordinados, pruebas relevantes y documentación. Wilmer revisa y prueba; solo con su confirmación se pasa al siguiente paso. No se crean ramas ni repositorios durante esta planificación.
- Crear primero un recorrido mínimo vertical y ampliarlo por módulos. Las etapas son una secuencia orientativa, no una obligación de construir todos los módulos antes de verificar con usuarios.

## 4. Etapas propuestas

### Etapa 0 — Fundamentos y estructura

- [ ] Validar el primer cliente, alcance mínimo, flujos y criterios de aceptación. Acordar si multiempresa y multisede son necesarios desde la primera entrega; no inventar el modelo de identidad compartida.
- [ ] Crear los repositorios previstos y solución .NET con capas, referencias y pruebas de arquitectura; crear Angular con estructura base, navegación y tokens. Configurar compilación, analizadores y pruebas; documentar cómo ejecutar ambos localmente.
- [ ] Conectar UI y API mediante un endpoint de salud y configuración local; preparar SQL Server y migraciones según el modelo aprobado, sin alterar bases existentes sin autorización.
- **Validación:** ambos proyectos compilan, pasan pruebas iniciales y se comunican en local. Wilmer revisa la estructura.

### Etapa 1 — Acceso y organización del negocio

- [ ] Definir y construir el mínimo de empresa, usuarios, permisos y sesión necesarios para el primer flujo; modelar sucursales/almacenes si se confirma su inclusión.
- [ ] Probar acceso autorizado, aislamiento entre empresas y acciones denegadas. Preparar datos de demostración sin información real.
- **Validación:** usuario autorizado ingresa y solo ve los datos que le corresponden.

### Etapa 2 — Catálogo y precios

- [ ] Categorías, marcas, productos, códigos, medidas y presentaciones; unidades y equivalencias explícitas, cantidades decimales donde apliquen.
- [ ] Búsqueda rápida por código, nombre, marca y medida; precios y reglas de descuentos acordadas. Evaluar carga desde Excel, imágenes y etiquetas por prioridad.
- **Validación:** registrar y encontrar artículos similares —por ejemplo fierro de 3/8 y 5/8— y venderlos en sus presentaciones correctas.

### Etapa 3 — Inventario, compras y proveedores

- [ ] Stock inicial, proveedores, compras/pedidos y recepción parcial o completa; registrar entradas, salidas, ajustes y kardex por producto y almacén según el alcance aprobado.
- [ ] Definir reglas de equivalencias, concurrencia, costos, valorización, mermas y stock negativo antes de implementarlas. Traslados y stock mínimo según prioridad validada.
- [ ] Mostrar avisos configurables de stock bajo y productos por reponer; evaluar sugerencias basadas en rotación y plazos de proveedores. El usuario confirma cualquier compra.
- **Validación:** lo pedido no aumenta el stock hasta registrar lo recibido; movimientos y saldo cuadran en pruebas con un ejemplo real.

### Etapa 4 — Cotizaciones

- [ ] Preparar, guardar, consultar y compartir cotizaciones con vigencia y precios; el ferretero decide materiales y cantidades. Acordar qué ocurre con precios y stock al convertirla en venta.
- [ ] Permitir convertir una cotización aceptada en venta cuando estén disponibles las reglas de la siguiente etapa; evitar duplicar registros al reintentar.
- **Validación:** crear una cotización de obra, recuperarla, revisarla y continuar a venta sin volver a digitar sus ítems.

### Etapa 5 — Ventas, caja y punto de venta

- [ ] Venta de mostrador con buscador y lectura de códigos, cantidades/presentaciones, precios y permisos; apertura y cierre de caja por turno, medios de pago y registro de venta.
- [ ] Acordar momento de descuento de stock, devoluciones, anulaciones y pagos parciales; controlar concurrencia y evitar ventas duplicadas. El comprobante y la venta tienen estados separados.
- [ ] Diseñar apertura, movimientos, arqueo y cierre por caja y turno, incluyendo turnos que cruzan medianoche y revisión de una sesión anterior abierta. Consultar el diseño preliminar de caja más abajo.
- [ ] Validar lector compatible en el equipo real y salida de ticket mediante una estrategia de impresión comprobada; no asumir compatibilidad universal del navegador ni del dispositivo.
- **Validación:** recorrido completo de una venta y cierre de caja con stock y movimientos consistentes.

### Etapa 6 — Facturación electrónica

- [ ] Integrar la API pública v1 de InvoiceSystemPE por empresa, conforme al contrato vigente; mapear datos, credenciales, estados y errores sin replicar el motor SUNAT.
- [ ] Definir y probar idempotencia, reintentos, conciliación y webhooks verificando su autenticidad según el contrato. Reflejar pendientes, aceptación o rechazo sin repetir ventas o comprobantes.
- [ ] Validar en sandbox y, cuando corresponda, guías y documentos según el alcance real disponible en InvoiceSystemPE.
- **Validación:** una venta de prueba llega a su comprobante y su estado, incluso ante respuestas tardías o reintentos.

### Etapa 7 — Crédito, operación y reportes

- [ ] Priorizar con el cliente fiado y abonos, cuentas por cobrar/pagar, despacho, precios por cliente, reportes y panel; decidir alcance de cada flujo.
- [ ] Diseñar un panel según rol con ventas y caja, comprobantes pendientes o rechazados, stock bajo, productos más y menos vendidos y saldos por cobrar. Incorporar filtros, fechas, exportación y acciones hacia el detalle según la prioridad acordada; indicar cuándo los datos están pendientes de sincronización.
- [ ] Ayuda contextual: guía inicial, explicaciones breves, búsquedas tolerantes a términos habituales y plantillas de cotización creadas por el ferretero. Proponer productos frecuentes o equivalencias solo con reglas verificables y confirmación del usuario.
- [ ] Evaluar alquiler de equipos, transporte y retiro de desmonte como módulos posteriores o incrementos independientes; no se incluyen automáticamente en el primer MVP.
- **Validación:** el dueño puede consultar ventas, saldos, caja e inventario sin depender de registros paralelos para los flujos incluidos.

### Etapa transversal — Continuidad, alertas y trabajo en segundo plano

Esta capacidad debe diseñarse desde las primeras etapas, aunque se implemente por incrementos y se priorice con el cliente. Una app web responsive o instalable **no** funciona sin conexión por sí sola.

| Situación | Propuesta de comportamiento | Responsable y límites |
|---|---|---|
| SUNAT no responde, pero HSS e InvoiceSystemPE están disponibles | Continuar atendiendo y registrar cada venta en la base de HSS. Solicitar su comprobante a InvoiceSystemPE y, si este lo registra como pendiente, mostrar ese estado. Cuando SUNAT vuelva, el envío debe reintentarse automáticamente sin intervención del ferretero. | El Worker de InvoiceSystemPE gestiona sus envíos y reintentos a SUNAT; HSS consulta el estado y recibe webhooks según contrato. Probar que el servicio acepte y procese cada caso antes de comprometer el comportamiento. |
| InvoiceSystemPE no responde, pero HSS sigue disponible | Conservar la solicitud de comprobante y su clave de idempotencia en una cola durable de HSS; reintentar con control y consultar/conciliar el resultado si este es incierto. | Worker de HSS; una venta no se convierte automáticamente en comprobante válido. Evitar solicitudes duplicadas y mostrar lo pendiente. |
| La tienda pierde internet o no alcanza HSS | Evaluar una función offline específica: catálogo y precios disponibles localmente, registro local de operaciones habilitadas y sincronización posterior. Mostrar conexión, pendientes, errores y última sincronización. | Un Worker en Azure no puede acceder a lo que aún está solo en la tienda. Se necesita almacenamiento y proceso de sincronización en el dispositivo o una solución local, con limitaciones acordadas. |
| Se pierde la electricidad o el dispositivo | Prever un procedimiento manual y posterior registro o conciliación. | No se garantiza acceso al sistema ni recuperación de datos locales no respaldados. |

- [ ] Definir el alcance offline con un piloto: tiempo sin conexión, dispositivos, autenticación y permisos, catálogo disponible, vencimiento de datos, límites de almacenamiento, respaldo, pérdida del dispositivo y privacidad; proteger datos locales sin asumir seguridad absoluta del navegador.
- [ ] Diseñar identificadores únicos y operaciones idempotentes; cola persistente, reintentos con espera, detección de duplicados y estados visibles. La sincronización debe sobrevivir recargas; no depender exclusivamente de una pestaña abierta ni suponer ejecución automática en todos los navegadores. Probar interrupciones durante la sincronización.
- [ ] Definir conflictos entre dispositivos/sucursales para precios, inventario y caja; advertir que el stock offline puede estar desactualizado. Evitar sobreventa automática y permitir revisión o resolución por una persona según reglas acordadas.
- [ ] Worker de HSS: evaluar colas de integración, conciliación, alertas de stock y vencimientos y tareas programadas, con límites de reintento, monitoreo y trazabilidad. No necesita consultar constantemente: evaluar eventos para cambios de stock y tareas periódicas para revisiones.
- [ ] Investigar con SUNAT y asesoría contable el procedimiento de contingencia vigente y su aplicabilidad antes de ofrecer emisión offline. Una venta guardada localmente, un ticket interno y un comprobante electrónico son cosas distintas; no atribuir validez tributaria ni generar numeración o envío posterior sin reglas aprobadas. SUNAT describe supuestos de contingencia y requisitos para comprobantes preimpresos en su [procedimiento oficial](https://cpe.sunat.gob.pe/informacion_general/procedimiento_contingencia).
- **Validación:** simular caída de SUNAT, indisponibilidad de InvoiceSystemPE, pérdida de red y reconexión; comprobar estados reales, persistencia, no duplicación, conflictos y recuperación, con dispositivos y condiciones del piloto. El comportamiento tributario se valida por separado antes de producción.

#### Alternativas de contingencia en la tienda

La selección se conversará con el ferretero según la frecuencia y duración de las caídas y el número de cajas. Se pueden combinar:

1. **Lista local de respaldo:** exportar periódicamente productos, códigos, presentaciones y precios a Excel o CSV, con fecha de generación y aviso de que los datos pueden estar desactualizados. Si la aplicación deja de funcionar, consultar el archivo y registrar ventas manualmente; después ingresar y conciliar ventas, pagos e inventario de forma controlada. Un archivo de catálogo no es una copia completa de seguridad ni registra automáticamente las ventas. La descarga automática en carpeta específica depende del navegador, permisos y de que el equipo esté disponible: no se da por garantizada.
2. **Punto de venta offline:** la aplicación conserva localmente el catálogo necesario y registra las operaciones permitidas en una cola durable; al volver la conexión, sincroniza con control de duplicados y conflictos. Requiere desarrollar y probar almacenamiento, actualización, recuperación y resolución de discrepancias; una instalación web por sí sola no garantiza funcionamiento offline.
3. **Servicio local en tienda:** un componente instalado en la ferretería mantiene la operación de las cajas durante una caída de internet o de la nube y sincroniza al recuperarse. Puede atender escenarios de varias cajas, pero necesita equipo local, instalación, mantenimiento, respaldos y una estrategia frente a cortes eléctricos.

**Recomendación preliminar:** considerar la lista local y un procedimiento manual como respaldo inicial, y evaluar un POS offline como evolución si el piloto demuestra que lo necesita; el servicio local se analiza si la operación de varias cajas lo justifica. Ninguna opción se considera decidida ni sustituye la validación tributaria de contingencia.

### Etapa 8 — Dispositivos y pagos integrados

- [ ] Registrar efectivo, transferencias, Yape/Plin y tarjeta manualmente con verificación del comercio, si se prioriza. No marcar como confirmado un pago solo por mostrar un QR o por el retorno del navegador.
- [ ] Investigar Culqi, Izipay y otras opciones para QR y terminal físico: disponibilidad para cada comercio, destino y plazo de abono, comisiones, sandbox, compatibilidad y acuerdos. Probar cada integración elegida y sus notificaciones verificadas; contemplar pagos pendientes, duplicados y conciliación.
- [ ] Probar lector, ticketera y terminal POS con modelos y entornos reales. **Terminal de cobro**, **pantalla de venta** y **ticketera** son componentes distintos; no se presupone una API de terminal ni depósito directo automático.
- **Validación:** un pago se registra como confirmado solo tras evidencia verificable del proveedor o confirmación manual identificada; manejo claro de fallos y reintentos.

### Diseño preliminar — Caja, turnos y cierres

Propuesta sujeta a entrevistas con el ferretero y revisión contable. La caja física, el turno del cajero y el período de reportes son conceptos distintos; su relación exacta debe acordarse con el negocio.

1. **Apertura:** seleccionar sucursal y caja, identificar al responsable y registrar fondo inicial en efectivo, fecha y hora. Definir si un usuario puede operar varias cajas y si se permite una sesión abierta por caja.
2. **Operación:** asociar pagos, cobros de deudas, ingresos, retiros, gastos y devoluciones a la sesión, con motivo y responsable. Separar efectivo de tarjeta, Yape, Plin, transferencias y crédito; una venta al crédito no es efectivo recibido.
3. **Arqueo:** calcular el efectivo esperado como fondo inicial más entradas menos salidas y devoluciones en efectivo registradas; el cajero cuenta el efectivo real. Mostrar la diferencia y pedir observación y, si se acuerda, autorización. Los pagos digitales se verifican por separado contra el proveedor o banco.
4. **Cierre:** mostrar resumen por medio de pago, operaciones y diferencias; registrar quién cerró y cuándo. Un turno puede empezar un día y terminar al siguiente; conservar fecha y hora reales y definir la fecha comercial para reportes. No cerrar automáticamente a medianoche.
5. **Nueva apertura:** si existe una sesión abierta, avisar y permitir revisarla y cerrarla según permisos. Para un cierre olvidado, definir un procedimiento tardío supervisado y auditado, sin inventar ventas ni modificar horas. La regla para abrir otra caja o turno queda por decidir.
6. **Revisión diaria y mensual:** consolidar cierres, ventas, cobros, diferencias y movimientos por período y sucursal; permitir exportación y conciliación. Un resumen mensual operativo no es automáticamente un libro contable ni una obligación universal de cerrar la caja físicamente cada mes.

Las ventas y el estado del comprobante son independientes: una respuesta pendiente de SUNAT debe mostrarse en el resumen, pero por sí sola no determina una diferencia de efectivo ni debe bloquear el cierre sin una regla acordada. Considerar ventas registradas offline que aún no se sincronizan antes de cerrar o consolidar; el comportamiento exacto queda pendiente de diseño.

Consultar con el contador qué libros y obligaciones corresponden al régimen de cada negocio y si se requiere integración o exportación contable. SUNAT describe el registro mensual de movimientos en el [Libro Caja y Bancos](https://emprender.sunat.gob.pe/comprobantes-libros/registros-libros-electronicos/otros-libros), con condiciones y excepciones; eso es distinto del cierre operativo por turno.

**Pruebas propuestas:** apertura con fondo, venta en efectivo y Yape, cobro de deuda, retiro y devolución; arqueo con sobrante o faltante; turno que cruza medianoche; cierre tardío, permisos, pagos pendientes y operaciones offline sin sincronizar. Verificar que los reportes diarios y mensuales no dupliquen ni omitan movimientos.

### Etapa 9 — Calidad y preparación para Azure

- [ ] Probar recorridos completos, permisos y aislamiento, cálculos, integraciones, dispositivos y responsive en claro/oscuro. Revisar riesgos, copias, restauración y observabilidad.
- [ ] Preparar imágenes de API/UI y Worker si existe, configuración por ambiente, almacenamiento, secretos, health checks y migraciones compatibles con rollback; apoyarse en el [plan Azure compartido](../../08-infrastructure/PLAN-DESPLIEGUE-AZURE.md).
- [ ] Definir costos, proveedores, dominio y acceso antes de crear recursos. Desarrollo local sin obligar a instalar Docker; imágenes construidas en CI según el plan vigente.
- **Validación:** artefactos y configuración listos para desplegar, con pruebas y documentación de operación.

### Etapa 10 — Dev, certificación y producción

- [ ] Crear recursos e implementar CI/CD para `hss` en dev, test y prod según decisiones aprobadas y presupuesto; probar integración con InvoiceSystemPE en ambientes adecuados.
- [ ] Desplegar en dev, validar; promover una versión candidata identificable a test, ejecutar pruebas completas y obtener aprobación de Wilmer para producción.
- [ ] Publicar con control de versión, backups y monitoreo; ensayar recuperación y rollback de aplicación **y compatibilidad de datos**. Acordar piloto, soporte y seguimiento.
- **Validación:** un piloto autorizado completa los flujos aprobados en producción; incidentes y pendientes se registran.

## 5. Flujo de ramas y despliegue

`feature/*` nace de `develop`; cada cambio pequeño se revisa, prueba y propone mediante PR a `develop`. La integración despliega a **dev** cuando exista CI/CD. Una versión candidata pasa por PR a `main` y se despliega a **test/certificación**, semejante a producción pero con datos y credenciales propios. Tras las pruebas y la aprobación de Wilmer se promueve a **prod**. El modelo no garantiza que un despliegue contenga un solo feature: si varios se integraron, la versión candidata los incluye; coordinar integración y alcance de cada versión.

Construir una imagen identificada por versión o digest y promover la misma imagen validada de test a prod, con configuración y secretos propios de cada ambiente. Si un despliegue falla, volver a la revisión anterior cuando sea compatible con el esquema de datos; migraciones deben planificarse compatibles hacia atrás y la restauración de datos requiere un procedimiento y autorización explícita. No prometer rollback instantáneo de datos, pagos o comprobantes ya emitidos.

## 6. Decisiones pendientes antes de implementar

- Seleccionar el primer negocio piloto y validar tareas, tiempos de atención, alcance del MVP y orden de módulos.
- Decidir empresa/sucursal/almacén, permisos e identidad entre productos; unidades y equivalencias, reserva y descuento de stock, manejo de crédito, costos y valorización.
- Acordar cajas simultáneas, responsables, turnos, fondo inicial, cierres tardíos, diferencias, fecha comercial y conciliación de pagos digitales y operaciones offline con el ferretero y su contador.
- Confirmar contrato de InvoiceSystemPE y disponibilidad de sandbox, guías y webhooks; gestión de API keys por empresa.
- Definir qué operaciones podrán hacerse offline, cuándo se habilitarán y cómo se resuelven sincronización, pérdida de datos y contingencia tributaria.
- Elegir equipos, proveedores de pago y modalidad de conciliación solo tras validar sus condiciones y pruebas reales.
- Definir tiempos y métricas con observación del negocio; nombres comerciales, precios y modelos de contratación están por decidir.

Las funciones ampliadas —tienda online, marketplace, planillas, contabilidad avanzada o cálculos constructivos— quedan como oportunidades, sin compromiso de entrega ni fecha hasta validar su necesidad y alcance.
