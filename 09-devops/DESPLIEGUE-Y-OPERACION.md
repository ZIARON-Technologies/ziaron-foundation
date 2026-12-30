# Despliegue y operación

Cómo viaja un cambio hasta producción, cómo se revierte y cómo nos enteramos de un problema. Aplica a todos los
productos. La infraestructura que lo soporta está en el [plan de despliegue en Azure](../08-infrastructure/PLAN-DESPLIEGUE-AZURE.md).

## Recorrido de un cambio

```
feature/* ──PR + peer review──▶ develop ──(automático)──▶ dev
                                   │
                                   └──PR de versión──▶ main ──(automático)──▶ test ──(aprobación)──▶ prod
```

En cada ambiente, el flujo de GitHub hace, en orden:

1. Compila y prueba (lo mismo que el peer review).
2. Construye la imagen con su versión (`isp/api:1.5.0`) y la publica en el registro (solo una vez: test y prod usan
   **la misma imagen** que se probó).
3. Aplica las migraciones de la base del ambiente (en prod, antes anota el momento exacto para poder restaurar).
4. Despliega una **revisión nueva** de Container Apps **sin tráfico**.
5. **Prueba de humo:** `/api/health` (la aplicación responde), `/api/health/ready` (llega a la base, a Key Vault y al
   almacenamiento) y la página de inicio.
6. Solo si todo responde bien, el tráfico pasa a la revisión nueva; si no, sigue en la anterior y el flujo queda en
   rojo con aviso por correo.

Orden entre componentes: migraciones → API y Worker → frontend.

## Rollback

- **Durante el despliegue:** automático (paso 6): los clientes nunca llegan a la versión que falló.
- **Después del despliegue** (minutos o días): con la alerta se revisa la causa. Si fue la versión, se vuelve a la
  revisión anterior con un clic o con el flujo "Volver a la versión anterior", sin recompilar. Si fue la
  infraestructura (base, red, servicio de Azure, SUNAT), se corrige eso sin tocar la versión. Si fue un error de
  código, además se corrige en una rama `hotfix/*` (con su peer review) y sale como versión nueva.
- **La base no se revierte sola:** por eso las migraciones son compatibles hacia atrás (regla SQL-07) y, ante un daño
  de datos, se restaura a un punto en el tiempo con los backups automáticos.

## Alertas (por correo)

| Qué se vigila | Cómo | Qué dice el correo |
|---|---|---|
| Frontend caído | Prueba de disponibilidad cada 5 minutos desde varias regiones | La aplicación no responde, desde cuándo |
| API, base de datos, Key Vault o almacenamiento | `/api/health/ready` | Qué componente falló ("No se puede conectar a la base de datos") |
| Errores en endpoints | Aumento de respuestas 5xx o de excepciones | Endpoint, mensaje y código de seguimiento |
| Worker detenido o cola atascada | El Worker informa que sigue vivo; tamaño de la cola de envíos | "El Worker no responde" o "Hay N comprobantes sin enviar" |
| Certificados por vencer | Fecha de vencimiento de los certificados de los clientes | Qué empresa y cuándo vence |
| Costos | Presupuestos con alertas al 50 %, 80 % y 100 % | Ya activo (`presupuesto-zrn-general`) |

Con el código de seguimiento del correo, en Application Insights se ve toda la historia de esa petición.

## Emergencias

- **Corrección urgente:** rama `hotfix/*` desde `main`, PR con peer review (se puede priorizar, no saltar),
  aprobación del Release Manager y pase a test y prod. Luego vuelve a `develop`.
- **Script urgente de datos** (regularizar, destrabar registros): también va en una rama `hotfix/*` y en un PR con
  peer review: el script se revisa con las [reglas SQL](../07-engineering/development-rules/SQL.md) (transacción,
  `ROLLBACK` si falla o si las filas no son las esperadas, idempotente). Una vez integrado, el flujo "Ejecutar script
  en <ambiente>" lo corre con su identidad y la aprobación del Release Manager, y deja registro de quién lo pidió,
  quién lo aprobó y el resultado. Si el arreglo debe quedar para siempre, se convierte en migración.
- **Nadie cambia datos de producción conectado a mano.** El acceso directo a la base de prod existe solo para un
  grupo de administradores con MFA y auditoría de SQL activa, para consultar.
