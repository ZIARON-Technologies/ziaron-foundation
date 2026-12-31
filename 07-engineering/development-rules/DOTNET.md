# Reglas para .NET (C#)

Además de las [generales](GENERALES.md). Cada producto suma las suyas en su repositorio (`docs/REGLAS-DESARROLLO.md`).

| Código | Regla | Nivel | Verificación |
|---|---|---|---|
| NET-01 | **0 advertencias y 0 mensajes** de los analizadores (.NET y Sonar), con `-warnaserror` en el CI. La configuración va en cada `.csproj` (sin `.editorconfig`, `Directory.Build.props`, `global.json`, `dotnet-tools.json` ni `GlobalSuppressions.cs`); una supresión es puntual y con justificación. | Obligatoria | Auto |
| NET-02 | `/// <summary>` en todo tipo, método y propiedad pública, **en el propio archivo**: la clase lleva su texto aunque implemente una interfaz (no `inheritdoc`). En contratos públicos, `<param>` y `<returns>` cuando aportan. | Obligatoria | Auto (CS1591) + IA |
| NET-03 | PascalCase en tipos, métodos, propiedades, constantes y campos `static readonly`; camelCase en variables locales y parámetros; `_camelCase` en campos privados; interfaces con `I`. | Obligatoria | Auto (IDE1006) |
| NET-04 | Un tipo por archivo, con su nombre; `namespace X;` de archivo; `sealed` si no se hereda; `record` para datos de entrada y salida; constructor primario cuando la clase solo guarda dependencias. | Obligatoria | Auto + IA |
| NET-05 | Todo servicio se registra y se recibe por su **interfaz** (`AddScoped<IXxx, Xxx>()`), en su propio archivo. Sin interfaz propia solo: opciones, `BackgroundService`, middleware e interceptores de EF Core. | Obligatoria | IA |
| NET-06 | Respeta las capas de la arquitectura (Application no depende de Infrastructure ni de la presentación). | Obligatoria | Auto (pruebas de arquitectura) |
| NET-07 | Asincronía de punta a punta: `async`/`await` con `CancellationToken`; nunca `.Result`, `.Wait()` ni `async void`. | Obligatoria | Auto + IA |
| NET-08 | Recursos con `using` (`Stream`, respuestas HTTP, transacciones); `IHttpClientFactory`, nunca `new HttpClient()`. | Obligatoria | Auto + IA |
| NET-09 | Nullable deshabilitado: sin operador `!`; sin conversiones (*casting*) innecesarias. | Obligatoria | Auto (S8970) |
| NET-10 | Guard clauses con llaves (`if (...) { return ...; }`); ternario solo para elecciones simples de una línea, nunca encadenado ni con `throw`; más de dos `if` sobre el mismo valor → `switch`. | Recomendada | IA |
| NET-11 | Listas: `[.. consulta]` cuando el destino tiene tipo declarado y `.ToList()` con `var` (IDE0305). | Recomendada | Auto |
| NET-12 | Logs con valores calculados dentro de `if (logger.IsEnabled(...))`; objetos costosos reutilizables (`JsonSerializerOptions`) en campos `static readonly`. | Recomendada | Auto + IA |
| NET-13 | Fechas de texto con `TryParseExact` y cultura invariable; lo técnico en UTC. | Obligatoria | IA |
| NET-14 | Pruebas con NUnit: varios `Assert` seguidos dentro de `Assert.EnterMultipleScope()`; datos esperados en campos `static readonly`. | Obligatoria | Auto (NUnit2045) |
| NET-15 | Archivo `.cs` sin línea vacía al final; `using` agrupados (System primero). | Recomendada | IA |

## Ejemplos

**NET-01 · Supresión puntual y justificada**
```xml
<!-- ❌ en el .csproj, para todo el proyecto -->
<NoWarn>$(NoWarn);S1135;CA1062</NoWarn>
```
```csharp
// ✅ en la línea, con el motivo
#pragma warning disable CA1031 // El job registra cualquier error y sigue con el siguiente lote.
```

**NET-02 · `/// <summary>` en el propio archivo**
```csharp
// ❌
/// <inheritdoc />
public Task<Document> GetAsync(Guid publicId, CancellationToken cancellationToken) { ... }
// ✅
/// <summary>Obtiene el comprobante por su identificador público, solo si es de la empresa activa.</summary>
/// <param name="publicId">Identificador público del comprobante.</param>
/// <param name="cancellationToken">Token para cancelar la operación asíncrona.</param>
/// <returns>El comprobante, o <c>null</c> si no existe.</returns>
public Task<Document> GetAsync(Guid publicId, CancellationToken cancellationToken) { ... }
```

**NET-03 · Mayúsculas y minúsculas**
```csharp
public sealed class DocumentService(IDocumentRepository documents)   // tipo: PascalCase; parámetro: camelCase
{
    private const int MaxLines = 1000;                                 // constante: PascalCase
    private static readonly JsonSerializerOptions JsonOptions = new(); // static readonly: PascalCase
    private readonly SemaphoreSlim _lock = new(1, 1);                  // campo privado: _camelCase

    public async Task<decimal> GetTotalAsync(Guid publicId)            // método: PascalCase
    {
        var document = await documents.GetAsync(publicId);            // variable: camelCase
        ...
    }
}
```

**NET-04 · Un tipo por archivo, `sealed`, `record`, constructor primario**
```csharp
// ❌ dos clases en DocumentService.cs, namespace con llaves, campos copiados del constructor
namespace Billing { public class DocumentService { private readonly IDocumentRepository _repo; public DocumentService(IDocumentRepository repo) { _repo = repo; } } public class Helper { } }
// ✅ DocumentService.cs
namespace InvoiceSystemPE.Application.Billing;

public sealed class DocumentService(IDocumentRepository documents) : IDocumentService { ... }

// ✅ IssueDocumentRequest.cs: datos de entrada y salida como record
public sealed record IssueDocumentRequest(string SeriesCode, string CustomerRuc, IReadOnlyList<DocumentLineRequest> Lines);
```

**NET-05 · Registro por interfaz**
```csharp
// ❌
services.AddScoped<DocumentService>();
public DocumentsController(DocumentService service)
// ✅
services.AddScoped<IDocumentService, DocumentService>();
public DocumentsController(IDocumentService service)
```

**NET-06 · Capas**
```csharp
// ❌ en Application
using InvoiceSystemPE.Infrastructure.DataAccess;   // Application no conoce Infrastructure
// ✅ Application usa el contrato del dominio; Infrastructure lo implementa
public sealed class DocumentService(IDocumentRepository documents) : IDocumentService
```

**NET-07 · Asincronía de punta a punta**
```csharp
// ❌
var document = repository.GetAsync(id).Result;
public async void Send() { ... }
// ✅
var document = await repository.GetAsync(id, cancellationToken);
public async Task SendAsync(CancellationToken cancellationToken) { ... }
```

**NET-08 · `using` e `IHttpClientFactory`**
```csharp
// ❌
var client = new HttpClient();
var response = await client.GetAsync(url);
// ✅
using var response = await clientFactory.CreateClient(Clients.Sunat).GetAsync(url, cancellationToken);
await using var transaction = await db.Database.BeginTransactionAsync(cancellationToken);
```

**NET-09 · Sin `!` ni conversiones innecesarias**
```csharp
// ❌
var name = customer!.Name;
var total = (decimal)document.Total;   // ya es decimal
// ✅
if (customer is null) { return ...; }
var name = customer.Name;
```

**NET-10 · Guard clauses, ternario simple, `switch`**
```csharp
// ❌
var label = a ? "x" : b ? "y" : "z";
var value = input ?? throw new ArgumentException();   // throw dentro del ternario
if (type == "01") { ... } else if (type == "03") { ... } else if (type == "07") { ... }
// ✅
if (input is null) { throw new ArgumentNullException(nameof(input)); }
var label = isCredit ? Labels.Credit : Labels.Cash;
var prefix = type switch { DocumentTypes.Invoice => "F", DocumentTypes.SalesReceipt => "B", _ => "N" };
```

**NET-11 · Listas**
```csharp
IReadOnlyList<string> codes = [.. lines.Select(l => l.Code)];   // destino con tipo declarado
var codes = lines.Select(l => l.Code).ToList();                // con var
```

**NET-12 · Logs y objetos costosos**
```csharp
// ❌
logger.LogInformation("Total {Total}", CalculateTotal(document));   // se calcula aunque el log esté apagado
var options = new JsonSerializerOptions(...);                       // en cada llamada
// ✅
if (logger.IsEnabled(LogLevel.Information)) { logger.LogInformation(TechnicalLogs.DocumentTotal, CalculateTotal(document)); }
private static readonly JsonSerializerOptions JsonOptions = new(JsonSerializerDefaults.Web);
```

**NET-13 · Fechas**
```csharp
// ❌
var date = DateTime.Parse(text);
var now = DateTime.Now;
// ✅
DateTime.TryParseExact(text, "yyyy-MM-dd", CultureInfo.InvariantCulture, DateTimeStyles.None, out var date);
var now = clock.GetUtcNow().UtcDateTime;   // TimeProvider inyectado
```

**NET-14 · Pruebas con NUnit**
```csharp
// ❌
Assert.That(result.Status, Is.True);
Assert.That(result.Value.Total, Is.EqualTo(118m));
// ✅
using (Assert.EnterMultipleScope())
{
    Assert.That(result.Status, Is.True);
    Assert.That(result.Value.Total, Is.EqualTo(ExpectedTotal));
}
private static readonly decimal ExpectedTotal = 118m;
```

**NET-15 · Formato del archivo**
```csharp
using System.Globalization;      // System primero
using InvoiceSystemPE.Domain;
using Microsoft.Extensions.Logging;
...
}                                // ← última línea del archivo, sin línea vacía después
```
