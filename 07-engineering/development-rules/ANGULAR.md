# Reglas para Angular (TypeScript, plantillas y estilos)

Además de las [generales](GENERALES.md). Cada producto suma las suyas en su repositorio (`docs/REGLAS-DESARROLLO.md`).
Comandos sin `npx`: `ng build`, `ng lint`, `ng test`.

| Código | Regla | Nivel | Verificación |
|---|---|---|---|
| NG-01 | `ng build` sin errores ni advertencias, `ng lint` sin errores y formato de Prettier. | Obligatoria | Auto |
| NG-02 | Componentes standalone, `ChangeDetectionStrategy.OnPush`, `inject()` en lugar del constructor y **signals** para el estado. | Obligatoria | Auto + IA |
| NG-03 | PascalCase en clases, interfaces y tipos; camelCase en variables, funciones y propiedades; constantes de módulo en MAYÚSCULAS_CON_GUION; archivos `kebab-case.tipo.ts`. | Obligatoria | Auto + IA |
| NG-04 | Comentario `/** … */` en funciones, métodos y propiedades públicas. | Obligatoria | IA |
| NG-05 | Sin `any` (el tipo real o `unknown`), sin `console.log` ni código muerto. | Obligatoria | Auto |
| NG-06 | Las pantallas no usan `HttpClient` directo: un servicio por entidad con las rutas en un archivo de configuración. | Obligatoria | IA |
| NG-07 | Suscripciones cerradas (`takeUntilDestroyed`, `toSignal`); sin suscripciones anidadas. | Obligatoria | IA |
| NG-08 | Tokens y datos sensibles solo en memoria: nunca en `localStorage`, `sessionStorage`, la URL ni la consola. | Obligatoria | IA |
| NG-09 | Plantillas con control de flujo moderno (`@if`, `@for` con `track`, `@switch`). | Obligatoria | Auto |
| NG-10 | Accesibilidad: cada campo con su `label`, botones con texto o `aria-label`, todo usable con teclado y foco visible. | Obligatoria | Auto + IA |
| NG-11 | Ningún texto escrito en la plantilla ni en el código: todo sale de la clave de traducción (`{{ 'sales.issue.title' \| t }}`). Los textos (en cada idioma) son claros, sin jerga técnica ni IDs internos, y los errores dicen qué hacer. | Obligatoria | Auto + IA |
| NG-12 | CSP: sin `<script>` en línea, sin atributos `on*=` y sin recursos de otros dominios. | Obligatoria | IA |
| NG-13 | Colores siempre por token de diseño, nunca fijos; CSS de un componente dentro de su presupuesto. | Obligatoria | Auto + IA |
| NG-14 | Se ve bien en modo claro y oscuro y de 320 px a 4K, sin scroll horizontal. | Obligatoria | Persona (capturas) |
| NG-15 | Lógica con su prueba (`*.spec.ts`): servicios, utilidades y reglas de formularios. | Recomendada | IA + Persona |

## Ejemplos

**NG-02 · Standalone, OnPush, `inject()` y signals**
```typescript
// ❌
@Component({ selector: 'app-issue', templateUrl: './issue.component.html' })
export class IssueComponent {
  documents: Document[] = [];
  constructor(private api: DocumentsApi) {}
}
// ✅
@Component({
  selector: 'app-issue',
  templateUrl: './issue.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class IssueComponent {
  private readonly api = inject(DocumentsApi);
  protected readonly documents = signal<Document[]>([]);
}
```

**NG-03 · Nombres**
```text
Clases y tipos:      DocumentsApi, IssueComponent, DocumentSummary
Variables/funciones: selectedCustomer, loadDocuments()
Constantes:          MAX_LINES = 1000
Archivos:            issue.component.ts, documents.api.ts, auth.guard.ts, document.model.ts
```

**NG-04 · Comentarios**
```typescript
/** Recalcula los totales del formulario cuando cambia una línea o la moneda. */
private recalculateTotals(): void { ... }
```

**NG-05 · Sin `any` ni `console.log`**
```typescript
// ❌
handle(error: any) { console.log(error); }
// ✅
handle(error: unknown): void { this.toast.showError(errorMessage(error)); }
```

**NG-06 · Servicios por entidad, rutas centralizadas**
```typescript
// ❌ en el componente
this.http.get('/api/documents');
// ✅ documents.api.ts
getAll(filter: DocumentFilter) { return this.http.get<Page<Document>>(API_ROUTES.documents, { params: toParams(filter) }); }
```

**NG-07 · Suscripciones**
```typescript
// ❌
this.route.params.subscribe((p) => this.api.get(p['id']).subscribe((d) => (this.document = d)));
// ✅
protected readonly document = toSignal(
  this.route.paramMap.pipe(switchMap((p) => this.api.get(p.get('id') ?? ''))),
);
this.form.valueChanges.pipe(takeUntilDestroyed()).subscribe(() => this.recalculateTotals());
```

**NG-08 · Nada sensible en el navegador**
```typescript
// ❌
localStorage.setItem('token', accessToken);
this.router.navigate(['/reset'], { queryParams: { token } });
// ✅ el token vive en memoria (signal del servicio de sesión); el refresco va en cookie HttpOnly.
```

**NG-09 · Control de flujo moderno**
```html
<!-- ❌ -->
<li *ngFor="let line of lines">{{ line.description }}</li>
<!-- ✅ -->
@for (line of lines(); track line.id) {
  <li>{{ line.description }}</li>
} @empty {
  <li>{{ 'sales.issue.noLines' | t }}</li>
}
```

**NG-10 · Accesibilidad**
```html
<!-- ❌ -->
<input formControlName="ruc" placeholder="RUC" />
<button (click)="remove(line)"><app-icon name="trash" /></button>
<!-- ✅ -->
<label for="ruc">{{ 'customers.ruc' | t }}</label>
<input id="ruc" formControlName="ruc" />
<button type="button" [attr.aria-label]="'common.delete' | t" (click)="remove(line)"><app-icon name="trash" /></button>
```

**NG-11 · Textos por clave**
```html
<!-- ❌ --> <p>No se pudo emitir el comprobante (error 2335).</p>
<!-- ✅ --> <p>{{ 'sales.issue.error.duplicateNumber' | t }}</p>
```
En la base, `es-PE`: «Ese número ya fue usado. Elige otra serie o deja que el sistema asigne el siguiente.»

**NG-12 · CSP**
```html
<!-- ❌ -->
<button onclick="save()">…</button>
<script>window.config = {...}</script>
<img src="https://otro-dominio.com/logo.png" />
<!-- ✅ -->
<button type="button" (click)="save()">…</button>
```

**NG-13 · Colores por token**
```css
/* ❌ */ .badge { color: #1a7f37; }
/* ✅ */ .badge { color: var(--color-success-text); }
```

**NG-15 · Prueba de la lógica**
```typescript
it('rejects a RUC with an invalid check digit', () => {
  expect(validateRuc('20131312956')).toBe(false);
});
```
