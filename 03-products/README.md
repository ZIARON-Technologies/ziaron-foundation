# Productos de ZIARON

El portafolio reúne productos para clientes e iniciativas propias de uso interno. Cada carpeta contiene su contexto y planificación; los repositorios de código mantienen la documentación técnica detallada.

| Producto | Propósito y estado |
|---|---|
| [InvoiceSystemPE](invoice-system/README.md) | Facturación electrónica para Perú. Primer producto; funcionalidad avanzada y despliegue en preparación. |
| [Hardware Store System](hardware-store-system/README.md) | Gestión de ferreterías. Segundo producto; visión inicial y planificación pendientes. |
| [Restaurant OS](restaurant-os/README.md) | Gestión de negocios gastronómicos. Planificado después de ferreterías. |
| [Identity Platform](identity-platform/README.md) | Iniciativa propia para identidad y acceso internos; alcance pendiente. |
| [AI Platform](ai-platform/README.md) | Iniciativa propia de inteligencia artificial para ZIARON; alcance pendiente. |

## Identidad de cada producto

Única referencia para nombrar un producto fuera de su texto comercial. El **código** son las iniciales en inglés del
nombre del producto (3 letras, minúsculas), es interno (recursos de Azure, presupuestos, etiquetas, archivos de
parámetros) y no cambia aunque cambie el nombre comercial. El **subdominio** es público y usa el nombre del producto en
minúsculas, porque lo ven los clientes (decisión 25).

| Producto | Código | Repositorios | Subdominio (prod) | Nombre comercial |
|---|---|---|---|---|
| InvoiceSystemPE | `isp` | `InvoiceSystemPE-API`, `InvoiceSystemPE-UI` | `invoicesystem.ziaron.com` | InvoiceSystem (puede cambiar) |
| Hardware Store System | `hss` | `HardwareStoreSystem-API`, `HardwareStoreSystem-UI` (previstos) | `hardwarestore.ziaron.com` | Por definir |
| Restaurant OS | `ros` | Por definir | Por definir | Por definir |
| Identity Platform (interno) | `idp` | Por definir | — | — |
| AI Platform (interno) | `aip` | Por definir | — | — |

Lo compartido por toda la empresa usa el código `zrn` sin producto (por ejemplo, `crzrn`, `cae-zrn-prod`).
Ambientes no productivos: `<subdominio>.dev.ziaron.com` y `<subdominio>.test.ziaron.com`.

Cloud Platform y Developer Platform son ideas del ecosistema aún sin alcance individual definido. El posible software interno de asistencia, planilla y recursos humanos también está pendiente de definición; no se ha decidido su nombre ni si será uno o varios productos.

Los productos deben acompañar el crecimiento de sus usuarios, con una primera versión proporcionada a las necesidades reales. Consulta la [hoja de ruta](../05-roadmap/README.md) para el orden general.
