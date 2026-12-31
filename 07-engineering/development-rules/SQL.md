# Reglas para bases de datos (SQL Server, EF Core y scripts)

Además de las [generales](GENERALES.md). Aplican a entidades y su configuración, migraciones, consultas y cualquier
script SQL (incluidos los de emergencia).

| Código | Regla | Nivel | Verificación |
|---|---|---|---|
| SQL-01 | Todo cambio de base va en una **migración nueva** con nombre descriptivo (`AddAuditDateIndex`). La migración inicial se congela con el primer despliegue a la nube. No faltan migraciones (`has-pending-model-changes`). | Obligatoria | Auto |
| SQL-02 | Tipos modernos: `varchar`/`char` (nunca `nvarchar`, `text`, `ntext`, `image`, `datetime` ni `money`); fechas `datetime2`/`date`; importes `decimal` con precisión; booleanos `bit`. La base usa la intercalación **UTF-8** (`Latin1_General_100_CI_AS_SC_UTF8`), así `varchar` guarda cualquier idioma. | Obligatoria | Auto + IA |
| SQL-03 | Claves foráneas para toda relación e índice para cada filtro o búsqueda frecuente; en tablas grandes (auditoría, eventos), índice por fecha. | Obligatoria | IA |
| SQL-04 | Consultas con solo las columnas necesarias (nunca `SELECT *`), `AsNoTracking` en lecturas y paginación en listados. | Obligatoria | IA |
| SQL-05 | **Script de datos** (insert, update, delete o regularización): dentro de `BEGIN TRY` y `BEGIN TRANSACTION`, con `COMMIT` al final y `ROLLBACK` + `THROW` en el `CATCH`; **idempotente** (se puede ejecutar dos veces sin daño); comprueba las filas afectadas y, si no son las esperadas, hace `ROLLBACK`. | Obligatoria | IA |
| SQL-06 | SQL escrito a mano: lista de columnas en `INSERT`, `IF EXISTS (SELECT 1 ...)`, `JOIN` explícito, parámetros (`sp_executesql`) en SQL dinámico, palabras reservadas en mayúsculas, `SET NOCOUNT ON` en procedimientos y comentario de cabecera (qué hace, por qué, fecha, issue). | Obligatoria | IA |
| SQL-07 | Las migraciones son compatibles hacia atrás: primero se agrega y en una versión posterior se quita, para que la versión anterior de la aplicación siga funcionando si hay que revertir. | Obligatoria | IA + Persona |
| SQL-08 | Índices en tablas con datos de producción con `ONLINE = ON` cuando el plan lo permite. | Recomendada | IA |
| SQL-09 | **Una sola migración por rama**: las de prueba se quitan antes del PR y queda una con el cambio final. La migración no se aplicó a mano en la base de dev compartida sin el [turno de migración](../FLUJO-GIT.md#migraciones-de-base-de-datos), y se revirtió antes del PR. | Obligatoria | Auto + Persona |
| SQL-10 | **Nombres según la [nomenclatura](#nomenclatura)**: base, esquemas, tablas y columnas en inglés y PascalCase; tablas en singular y sin palabras reservadas; objetos con su sigla (`PK_`, `FK_`, `IX_`, `UX_`, `CK_`, `DF_`, `USP_`, `VW_`, `FN_`, `TVF_`, `TR_`, `SEQ_`). | Obligatoria | Auto + IA |
| SQL-11 | **Toda tabla y objeto en un esquema de módulo**, nunca en `dbo`; el objeto va en el esquema de la tabla con la que trabaja, y en el SQL se escribe siempre con su esquema (`Audit.USP_PurgeAuditLog`). | Obligatoria | IA |
| SQL-12 | **Datos de referencia en tablas, no en archivos ni en código**: catálogos oficiales (SUNAT, ubigeos), códigos de respuesta de proveedores y textos de la interfaz viven en la base y se cambian con un script, sin desplegar. Los archivos oficiales del repo solo sirven para la carga inicial de un ambiente nuevo (insertan lo que falta, nunca pisan lo editado). En el código quedan como constantes solo los códigos de los que depende la lógica, con una prueba que verifica que existan en el catálogo. | Obligatoria | IA + Persona |
| SQL-13 | Triggers solo si no hay alternativa en la aplicación, con comentario de por qué. | Recomendada | IA |

## Nomenclatura

Regla general: los **nombres propios** (base, esquema, tabla, columna) van en inglés y **PascalCase, sin prefijo**; los
**objetos** llevan su **sigla en mayúsculas + `_` + nombre en PascalCase** (`SIGLA_Nombre`), el mismo formato que
generan SQL Server y EF Core.

| Objeto | Regla | Ejemplo |
|---|---|---|
| Base de datos | PascalCase, nombre del producto; **sin el ambiente** (lo dice el servidor) ni prefijos como `BD_` | `InvoiceSystemPE` |
| Esquema | PascalCase, uno por módulo | `Billing`, `Catalog`, `Security`, `Platform`, `Integration`, `Localization`, `Audit` |
| Tabla | Singular, PascalCase, sin prefijo; sin palabras reservadas (`User`, `Order`, `Plan`, `Key` llevan calificativo) | `Billing.Invoice`, `Security.AppUser`, `Platform.SubscriptionPlan` |
| Columna | PascalCase; `Id` la clave, `<Tabla>Id` la foránea; booleanos `Is`/`Has`/`Can`; fecha y hora UTC `…At`; solo fecha `…Date`; importes `…Amount`; cantidades `…Count` | `CustomerId`, `IsActive`, `IssuedAt`, `IssueDate`, `TotalAmount` |
| Clave primaria | `PK_<Tabla>` | `PK_Invoice` |
| Clave foránea | `FK_<Tabla>_<TablaReferida>_<Columna>` (formato de EF Core) | `FK_Invoice_Customer_CustomerId` |
| Índice | `IX_<Tabla>_<Columnas>` | `IX_Invoice_CompanyId_IssuedAt` |
| Índice único | `UX_<Tabla>_<Columnas>` | `UX_AppUser_Email` |
| Check | `CK_<Tabla>_<Regla>` | `CK_Invoice_TotalAmount` |
| Default | `DF_<Tabla>_<Columna>` | `DF_Invoice_CreatedAt` |
| Procedimiento | `USP_<Verbo><Objeto>`; nunca `SP_` (SQL Server lo busca primero en `master`) | `Audit.USP_PurgeAuditLog` |
| Vista | `VW_<Nombre>` | `Billing.VW_SalesByDay` |
| Función escalar / de tabla | `FN_<Nombre>` / `TVF_<Nombre>` | `Billing.FN_CalculateIgv`, `Billing.TVF_InvoicesByPeriod` |
| Trigger | `TR_<Tabla>_<Momento><Acción>` | `TR_Invoice_AfterUpdate` |
| Secuencia | `SEQ_<Nombre>` | `Billing.SEQ_InvoiceNumber` |
| Script de datos | `<issue>_<orden>_<TIPO>_<Esquema>.<Objeto>.sql` | `42_01_UPDATE_Localization.TextTranslation.sql` |

Los nombres de un objeto se escriben con dos partes, `Esquema.Objeto`; `dbo` no se usa. Tres partes son
`Base.Esquema.Objeto` (solo para consultar desde otra base). Los recursos de Azure (servidor `sql-zrn-dev`) siguen la
convención de Azure; la base dentro de cada servidor se llama igual en todos los ambientes.

## Ejemplos

**SQL-01 · Migración nueva con nombre descriptivo**
```text
❌ dotnet ef migrations add Cambios2
✅ dotnet ef migrations add AddAuditDateIndex
```

**SQL-02 · Tipos modernos**
```sql
-- ❌
Nombre NVARCHAR(200), Fecha DATETIME, Total MONEY, Activo INT
-- ✅
Name VARCHAR(200) NOT NULL, IssuedAt DATETIME2(3) NOT NULL, TotalAmount DECIMAL(18,2) NOT NULL, IsActive BIT NOT NULL
```

**SQL-03 · Claves foráneas e índices**
```sql
CONSTRAINT FK_Document_Customer_CustomerId FOREIGN KEY (CustomerId) REFERENCES Billing.Customer (Id),
INDEX IX_Document_CompanyId_IssuedAt (CompanyId, IssuedAt)          -- filtro frecuente del listado
```

**SQL-04 · Consultas**
```csharp
// ❌
var documents = await db.Documents.ToListAsync();
// ✅
var page = await db.Documents.AsNoTracking()
    .Where(d => d.CompanyId == companyId)
    .OrderByDescending(d => d.IssuedAt)
    .Select(d => new DocumentSummary(d.PublicId, d.Number, d.TotalAmount))
    .Skip(skip).Take(pageSize)
    .ToListAsync(cancellationToken);
```

**SQL-05 · Script de datos**
```sql
SET NOCOUNT ON;
BEGIN TRY
    BEGIN TRANSACTION;

    UPDATE Billing.DocumentSeries
    SET IsActive = 0
    WHERE CompanyId = 15 AND Code = 'F002' AND IsActive = 1;   -- idempotente: la segunda vez no cambia nada

    IF @@ROWCOUNT NOT IN (0, 1)
    BEGIN
        THROW 50001, 'Se esperaba como máximo 1 fila.', 1;
    END

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
    THROW;
END CATCH;
```

**SQL-06 · SQL escrito a mano**
```sql
-- ❌
insert into Customer values ('20131312955', 'ACME')
select * from Document d, Customer c where d.CustomerId = c.Id
-- ✅
INSERT INTO Billing.Customer (Ruc, LegalName) VALUES (@Ruc, @LegalName);
SELECT d.Id, d.Number, c.LegalName
FROM Billing.Document AS d
INNER JOIN Billing.Customer AS c ON c.Id = d.CustomerId;
IF EXISTS (SELECT 1 FROM Billing.Customer WHERE Ruc = @Ruc) ...
```

**SQL-07 · Compatible hacia atrás**
```text
❌ Una sola migración que renombra la columna Total a TotalAmount (la versión anterior deja de funcionar).
✅ Versión 1: se agrega TotalAmount y el código escribe en las dos. Versión 2: se quita Total.
```

**SQL-08 · Índice en tabla con datos**
```sql
CREATE INDEX IX_AuditLog_CreatedAt ON Audit.AuditLog (CreatedAt) WITH (ONLINE = ON);
```

**SQL-09 · Una sola migración por rama**
```text
❌ Migrations/20270110_AddColumn.cs, 20270111_FixColumn.cs, 20270112_FixAgain.cs
✅ Migrations/20270112_AddDocumentDueDate.cs
```

**SQL-10 · Nomenclatura**
```sql
-- ❌
CREATE TABLE dbo.tbl_clientes (id_cliente INT, nom NVARCHAR(100), activo INT);
CREATE PROCEDURE sp_depurar ...;
CREATE INDEX idx_cliente_ruc ON ...;
CREATE TABLE Security.[User] (...);
-- ✅
CREATE TABLE Billing.Customer (
    Id INT IDENTITY NOT NULL CONSTRAINT PK_Customer PRIMARY KEY,
    Ruc CHAR(11) NOT NULL,
    LegalName VARCHAR(200) NOT NULL,
    IsActive BIT NOT NULL CONSTRAINT DF_Customer_IsActive DEFAULT (1),
    CreatedAt DATETIME2(3) NOT NULL CONSTRAINT DF_Customer_CreatedAt DEFAULT (SYSUTCDATETIME()),
    CONSTRAINT CK_Customer_Ruc CHECK (LEN(Ruc) = 11)
);
CREATE UNIQUE INDEX UX_Customer_Ruc ON Billing.Customer (Ruc);
CREATE PROCEDURE Audit.USP_PurgeAuditLog ...;
CREATE TABLE Security.AppUser (...);
```

**SQL-11 · Siempre con esquema, nunca `dbo`**
```sql
-- ❌
EXEC USP_PurgeAuditLog;            -- busca en el esquema por defecto
SELECT * FROM dbo.Customer;
-- ✅
EXEC Audit.USP_PurgeAuditLog;
SELECT Id, LegalName FROM Billing.Customer;
```

**SQL-12 · Datos de referencia en tablas**
```csharp
// ❌ lista en el código o en un archivo que se lee al ejecutar
private static readonly Dictionary<string, string> ResponseMessages = new() { ["2335"] = "El número ya existe" };
// ✅ en la tabla Catalog.SunatResponseCode; en el código, solo la constante que usa la lógica
public const string DuplicateNumber = "2335";   // una prueba verifica que exista en la tabla
```

**SQL-13 · Triggers solo si no hay alternativa**
```text
❌ Un trigger que recalcula el total del comprobante al insertar líneas (lo hace la aplicación).
✅ (si fuera inevitable) TR_Document_AfterUpdate, con comentario de por qué no puede hacerlo la aplicación.
```
