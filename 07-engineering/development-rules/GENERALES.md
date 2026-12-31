# Reglas generales

Aplican a todo archivo de código de cualquier producto, además de las de su tecnología. Cómo se revisan y cómo se
marca cada resultado: [peer review](../PEER-REVIEW.md).

**Verificación:** *Auto* = compilador, analizador, lint, prueba o control del flujo (sin interpretación); *IA* =
revisión automática con IA; *Persona* = el revisor del PR.

## Código

| Código | Regla | Nivel | Verificación |
|---|---|---|---|
| GEN-01 | Compila sin errores y sin advertencias; las pruebas pasan. | Obligatoria | Auto |
| GEN-02 | **Sin valores escritos a mano** (*hardcode*): textos para el usuario, URLs, rutas, plazos, límites, códigos de negocio y claves van en configuración o en una **constante con nombre**, nunca sueltos en la lógica ni en una variable común. Se permiten valores obvios (`0`, `1`, `""`). | Obligatoria | Auto + IA |
| GEN-03 | **Comentarios:** cada método o función, y cada tipo público, tiene un comentario que dice para qué sirve; los bloques no evidentes, un comentario breve de **por qué**. No se comenta cada línea ni se repite el nombre del método. | Obligatoria | Auto + IA |
| GEN-04 | **Código en inglés, un solo idioma por nombre:** clases, interfaces, métodos, propiedades, variables, parámetros, archivos, carpetas, rutas de la API y de pantallas, tablas, columnas, claves de configuración y campos JSON van en inglés (`InvoiceService`, `/api/auth/sign-in`). Se permiten marcas y siglas (`Azure`, `Sunat`, `Ruc`, `Igv`, `Cdr`, `Jwt`, `Pdf`) y los sufijos del framework. Los términos del dominio salen del **glosario** del producto, para traducirse siempre igual. | Obligatoria | Auto + IA |
| GEN-05 | Sin código muerto: ni variables o funciones sin uso, ni código comentado. | Obligatoria | Auto |
| GEN-06 | Sin llamadas lentas (base de datos, red, archivos) dentro de ciclos ni en la condición de un `if`: el resultado se obtiene antes, en una variable con nombre. Métodos en memoria (`Any`, `Count`, `Contains`, `includes`, `isEmpty`, `TryParse`…) sí se permiten. | Obligatoria | IA |
| GEN-07 | Validaciones primero y luego el caso normal; condiciones simples y legibles. | Recomendada | IA |
| GEN-08 | Funciones cortas y con pocos parámetros (hasta 7; si son un mismo concepto, agruparlos en un tipo con significado). | Recomendada | Auto + IA |
| GEN-09 | Nombres claros y **neutrales** (no atados a un canal, proveedor o caso: `IMessageSender`, no `ISmsSender`). | Obligatoria | IA |
| GEN-10 | **Textos para personas fuera del código:** etiquetas, títulos, mensajes y correos se obtienen por **clave** e **idioma** (i18n) desde la **base de datos** (se cambian sin desplegar), nunca escritos en la lógica ni en las plantillas. Claves legibles por pantalla (`sales.issue.title`); idiomas con código estándar BCP 47 (`es-PE` por defecto y `en-US` desde el inicio; otros, como `es-CL`, con su idioma de respaldo). El usuario elige el idioma en su perfil. Los comentarios, la documentación y los commits siguen en español. | Obligatoria | Auto + IA |
| GEN-11 | **Sin hallazgos del analizador de Sonar** (SonarQube for IDE / SonarAnalyzer) ni del lint, en .NET y en Angular: el código se escribe desde el inicio con sus buenas prácticas, no se corrige después. | Obligatoria | Auto |

## Seguridad

| Código | Regla | Nivel | Verificación |
|---|---|---|---|
| SEG-01 | Ningún secreto en el código, en la configuración del repo ni en el historial (contraseñas, claves, tokens, certificados). | Obligatoria | Auto (escaneo de secretos) |
| SEG-02 | En logs, trazas, auditoría, URLs y almacenamiento del navegador nunca van tokens, contraseñas, códigos de verificación, datos de tarjeta ni cuerpos de peticiones. | Obligatoria | IA |
| SEG-03 | Toda entrada del usuario se valida en el servidor; el frontend solo ayuda. | Obligatoria | IA |
| SEG-04 | Operaciones con dinero o con entes externos (emitir, anular, pagar) son **idempotentes** y resisten el doble clic y la concurrencia. | Obligatoria | IA + Persona |

## Pruebas

| Código | Regla | Nivel | Verificación |
|---|---|---|---|
| PRU-01 | Lo nuevo o corregido tiene su prueba: una regla de negocio o un error corregido se cubre con una prueba que fallaría sin el cambio. | Obligatoria | IA + Persona |
| PRU-02 | Las pruebas no dependen de servicios externos reales ni del orden de ejecución. | Obligatoria | IA |

## Pull request

| Código | Regla | Nivel | Verificación |
|---|---|---|---|
| PR-01 | Título con su tipo y que coincida con la rama ([flujo de Git](../FLUJO-GIT.md)); `!` si rompe un contrato. | Obligatoria | Auto + IA |
| PR-02 | La rama cumple su propósito. Un `fix/*` o `hotfix/*` **puede** mover código, optimizar o reestructurar lo necesario para resolver el error (por ejemplo, juntar consultas de un ciclo en una sola), pero **no agrega funcionalidad nueva** visible para el usuario o para la API (pantallas, campos, endpoints). | Obligatoria | IA + Persona |
| PR-03 | **No rompe un contrato** existente (rutas, campos, tipos, códigos de respuesta) sin `!` en el título y aprobación del Release Manager. Agregar algo opcional sí se permite. | Obligatoria | IA |
| PR-04 | Resuelve lo que pide su issue y no mezcla cambios ajenos; los cambios visuales llevan capturas. | Obligatoria | Persona |

## Ejemplos

Cada ejemplo muestra lo que **no** cumple (❌) y lo que sí (✅). Los de cada tecnología están en su archivo.

**GEN-02 · Sin valores escritos a mano**
```csharp
// ❌
if (intentos > 5) { ... }
await http.GetAsync("https://api.decolecta.com/v1/sunat/ruc");
// ✅
private const int MaxLoginAttempts = 5;
if (attempts > MaxLoginAttempts) { ... }
await http.GetAsync(options.RucPath);   // dirección en la configuración
```

**GEN-03 · Comentarios: para qué sirve y por qué, no qué hace cada línea**
```csharp
// ❌
/// <summary>Obtiene el total.</summary>      ← repite el nombre
total = total + line.Amount;                   // suma el importe ← repite el código
// ✅
/// <summary>Total del comprobante con IGV, redondeado a 2 decimales como exige SUNAT.</summary>
// SUNAT valida el total contra la suma de líneas ya redondeadas, no contra el total sin redondear.
```

**GEN-04 · Código en inglés, un idioma por nombre**
```text
❌ ComprobantesService · ObtenerInvoice() · /api/auth/iniciar-sesion · AppDbContextDiseno
✅ DocumentService     · GetInvoice()     · /api/auth/sign-in        · AppDbContextDesignTimeFactory
✅ Siglas y marcas permitidas: SunatSubmission, IgvAffectation, CulqiClient, AzureEmailSender
```

**GEN-05 · Sin código muerto**
```csharp
// ❌
var unused = 0;
// var old = CalculateOld(); ← código comentado
// ✅ se borra: Git guarda el historial.
```

**GEN-06 · Sin llamadas lentas dentro de ciclos ni en la condición de un `if`**
```csharp
// ❌
foreach (var line in lines) { var product = await products.GetAsync(line.ProductId); }
if (await repository.ExistsAsync(ruc)) { ... }
// ✅
var productsById = await products.GetByIdsAsync(lines.Select(l => l.ProductId).ToList());
var exists = await repository.ExistsAsync(ruc);
if (exists) { ... }
```

**GEN-07 · Validaciones primero**
```csharp
// ❌
if (customer != null) { if (customer.IsActive) { /* caso normal anidado */ } }
// ✅
if (customer is null) { return ApiResponse<X>.NotFound(...); }
if (!customer.IsActive) { return ApiResponse<X>.Conflict(...); }
// caso normal
```

**GEN-08 · Pocos parámetros**
```csharp
// ❌
Task IssueAsync(string ruc, string series, int number, DateTime date, string currency, decimal total, string customer, string email);
// ✅
Task IssueAsync(IssueDocumentRequest request);
```

**GEN-09 · Nombres neutrales**
```text
❌ ISmsSender, SendWhatsappCode(), AzureOnlyStorage
✅ IMessageSender, SendVerificationCode(), IFileStorage (con AzureBlobFileStorage como implementación)
```

**GEN-10 · Textos para personas fuera del código**
```csharp
// ❌
return ApiResponse<X>.Invalid("ruc", "El RUC debe tener 11 dígitos.");
// ✅ el mensaje sale de la base de textos por su clave e idioma
return ApiResponse<X>.Invalid("ruc", texts.Get("validation.ruc.length"), MessageCodes.RucLength);
```
```html
<!-- ❌ --> <h1>Emitir comprobante</h1>
<!-- ✅ --> <h1>{{ 'sales.issue.title' | t }}</h1>
```

**GEN-11 · Sin hallazgos de Sonar ni del lint**: el código se escribe con las reglas desde el inicio; una supresión es
puntual y explica por qué.
```csharp
#pragma warning disable S2139 // Se registra y se relanza a propósito: el middleware arma la respuesta.
```

**SEG-01 · Sin secretos en el repo**
```json
// ❌ appsettings.json
"Pagos": { "Culqi": { "ClavePrivada": "sk_live_..." } }
// ✅ en user-secrets (local) o Key Vault (Azure); en el repo, vacío
"Payments": { "Culqi": { "SecretKey": "" } }
```

**SEG-02 · Nada sensible en logs ni URLs**
```csharp
// ❌
logger.LogInformation("Login de {Email} con clave {Password}", email, password);
navigate($"/reset?token={token}");               // en la URL queda en el historial
// ✅
logger.LogInformation(TechnicalLogs.LoginFailed, userId);
```

**SEG-04 · Operaciones idempotentes**
```text
❌ POST /api/documents dos veces por doble clic → dos facturas.
✅ El cliente envía Idempotency-Key; la segunda petición con la misma clave devuelve la primera respuesta.
```

**PRU-01 · Lo corregido tiene su prueba**
```csharp
[Test]
public void Credit_note_cannot_exceed_the_balance_of_the_original_document() { ... }  // falla sin la corrección
```
