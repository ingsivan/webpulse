# Auditoría multipágina, móvil con Playwright y reporte detallado — Plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Que una auditoría "completa" recorra inicio + páginas fijas + muestra del sitemap, mida cada página en móvil con Chromium (Playwright) y produzca un reporte técnico detallado, todo levantable con `docker compose up`.

**Architecture:** Un contenedor Node con Playwright expone `POST /audit`; Laravel lo llama desde un job por página (`AuditPageJob`) dentro de un `Bus::batch` que orquesta `RunAudit` y cierra `FinalizeAudit`. Los resultados por página viven en `audit_pages`; los problemas se enlazan a su página. El monitoreo programado conserva la revisión rápida de una página sin navegador.

**Tech Stack:** Laravel 13 / PHP 8.3, SQLite, colas `database`, Blade + Tailwind 4, Node 22 + Playwright (imagen `mcr.microsoft.com/playwright`), Docker Compose.

**Spec:** `docs/superpowers/specs/2026-12-08-auditoria-multipagina-movil-design.md`

## Global Constraints

- Sin dependencias nuevas de Composer. Node/Playwright solo dentro de `docker/browser/`.
- Seguir las reglas de `CLAUDE.md`: `php artisan make:*` con `--no-interaction`, tipos de retorno explícitos, PHPDoc con array shapes, llaves siempre, `vendor/bin/pint --dirty --format agent` antes de cada commit.
- Tests con PHPUnit (`php artisan make:test --phpunit`), `LazilyRefreshDatabase`, `Http::preventStrayRequests()` y `$this->fakeDns([...])` como en `tests/Feature/SiteAuditorTest.php`. Nunca red real.
- Textos de UI y mensajes de problemas en español; identificadores en inglés.
- Rutas públicas usan `ulid`. Ver auditoría/sitio ajeno → 404 (`Response::denyAsNotFound()`).
- Valores fijos: `max_pages` 20 (`WEBPULSE_MAX_PAGES`), `max_pinned_pages` 10, sitemaps hijos máx. 5, archivo de sitemap máx. 5 MB, timeout navegación 45 s, timeout cliente PHP→browser 90 s, `AuditPageJob::$timeout` 120.
- Umbrales móviles exactamente como la tabla del spec (LCP 2500/4000, CLS 0.1/0.25, TBT 200/600, FCP 3000, tap target 24 px y ≥3, peso 3 MB).
- Un solo worker de cola (SQLite).

## Review Focus

1. **Sitio sin sitemap o con sitemap roto/gigante/HTML en vez de XML** → la auditoría sigue con inicio + fijas, sin fallar. (Test en Task 4.)
2. **Servicio `browser` apagado o lento** → cada página termina con `mobile_unavailable`, `mobile_score` null y la auditoría se completa con 4 categorías menos la móvil. (Test en Task 8.)
3. **Sitemap que lista URLs de otro host o de IPs internas** → se descartan; jamás se auditan. (Test en Task 4.)
4. **Página fija que deja de existir (404)** → se audita igual y aparece como `page_unavailable` en su fila, sin tumbar la auditoría. (Test en Task 8.)
5. **Primera auditoría completa del sitio (no hay anterior) o anterior era `quick`** → el reporte no muestra diferencias ni "qué cambió" en vez de comparar contra una auditoría rápida. (Test en Task 9.)

---

### Task 1: Stack local con Docker Compose (sin navegador)

**Files:**
- Create: `compose.yaml`
- Create: `docker/app/Dockerfile`
- Create: `docker/app/entrypoint.sh`
- Modify: `.env.example` (añadir bloque WebPulse al final)
- Modify: `.dockerignore` (ignorar `docker/browser/node_modules`)

**Interfaces:**
- Produces: servicios `app` (:8000), `queue`, `scheduler`, `vite` (:5173) compartiendo el código montado en `/var/www/html`; red `default`. Task 6 añade `browser` y la red `browser_net`.

- [ ] **Step 1: `docker/app/Dockerfile`** — `FROM php:8.3-cli-alpine`, extensiones `pdo_sqlite pcntl` (`apk add sqlite-dev`), `COPY --from=composer:2 /usr/bin/composer`, `WORKDIR /var/www/html`, `ENTRYPOINT ["/usr/local/bin/entrypoint"]`.
- [ ] **Step 2: `docker/app/entrypoint.sh`** — si no existe `vendor/autoload.php` corre `composer install`; si no existe `.env` copia `.env.example` y corre `php artisan key:generate`; si no existe `database/database.sqlite` lo crea; corre `php artisan migrate --force` solo cuando `RUN_MIGRATIONS=1`; luego `exec "$@"`.
- [ ] **Step 3: `compose.yaml`** — `app` con `command: php artisan serve --host=0.0.0.0 --port=8000`, `RUN_MIGRATIONS=1`, puertos `8000:8000`; `queue` con `php artisan queue:work --tries=1 --timeout=150` y `depends_on: app`; `scheduler` con `php artisan schedule:work`; `vite` con `image: node:22-alpine`, `command: sh -c "npm ci && npm run dev -- --host 0.0.0.0"`, puerto `5173:5173`. Todos montan `.:/var/www/html`. `vite.config.js` debe servir HMR en `localhost`: añadir `server: { host: '0.0.0.0', hmr: { host: 'localhost' } }` si hace falta.
- [ ] **Step 4: `.env.example`** — añadir:
  ```
  WEBPULSE_MAX_PAGES=20
  WEBPULSE_BROWSER_URL=
  WEBPULSE_BROWSER_TOKEN=
  ```
- [ ] **Step 5: Verificar** — `docker compose up -d --build && curl -s -o /dev/null -w "%{http_code}" http://localhost:8000` → `200`. `docker compose exec app php artisan test --compact` → 85 passed.
- [ ] **Step 6: Commit** — `git add compose.yaml docker/app .env.example .dockerignore vite.config.js && git commit -m "Entorno local con Docker Compose"`

---

### Task 2: Modelo de datos: alcance, páginas de auditoría, páginas fijas y categoría Móvil

**Files:**
- Create (con `php artisan make:migration`): `..._add_scope_and_mobile_score_to_audits_table.php`, `..._create_audit_pages_table.php`, `..._create_site_pages_table.php`, `..._add_audit_page_id_to_audit_issues_table.php`
- Create (con `php artisan make:model -f`): `app/Models/AuditPage.php`, `app/Models/SitePage.php` + factories
- Create: `app/Enums/AuditScope.php`, `app/Enums/PageSource.php`
- Modify: `app/Enums/IssueCategory.php`, `app/Models/Audit.php`, `app/Models/Site.php`, `app/Models/AuditIssue.php`, `app/Services/Audit/ScoreCalculator.php`, `config/webpulse.php`
- Test: `tests/Feature/ModelRelationshipsTest.php`, `tests/Unit/ScoreCalculatorTest.php` (nuevo)

**Interfaces:**
- Produces:
  - `enum AuditScope: string { Quick = 'quick'; Full = 'full'; }`
  - `enum PageSource: string { Home = 'home'; Pinned = 'pinned'; Sitemap = 'sitemap'; }` con `label(): string` → "Inicio" / "Fija" / "Sitemap".
  - `IssueCategory::Mobile = 'mobile'`, `label()` "Móvil".
  - `audits`: `scope` string default `'quick'`, `mobile_score` tinyint nullable, `pages_planned` uint default 0. Cast `scope => AuditScope`.
  - `audit_pages`: `id, audit_id (fk cascade), url string(2048), source string, position uint, status string default 'pending', http_status smallint null, load_time_ms uint null, performance_score/seo_score/links_score/mobile_score/overall_score tinyint null, metrics json null, resources json null, screenshot_path string null, error_message text null, timestamps`. Casts: `source => PageSource`, `status => AuditStatus`, `metrics/resources => array`.
  - `site_pages`: `id, site_id (fk cascade), url string(2048), timestamps`, `unique(site_id, url)`.
  - `audit_issues.audit_page_id` fk nullable `nullOnDelete`.
  - Relaciones: `Audit::pages(): HasMany` (orden `position`), `AuditPage::audit(): BelongsTo`, `AuditPage::issues(): HasMany`, `Site::pinnedPages(): HasMany<SitePage>`, `SitePage::site()`, `AuditIssue::page(): BelongsTo` (`audit_page_id`).
  - `Audit::previousFull(): ?Audit` — la auditoría `full` y `completed` anterior del mismo sitio (por `id`).
  - `ScoreCalculator::calculate(array $findings, array $categories = [Performance, Seo, Links]): array{performance_score: ?int, seo_score: ?int, links_score: ?int, mobile_score: ?int, overall_score: int}` — categorías no incluidas valen `null` y no entran en el promedio; los findings con código `mobile_unavailable` nunca restan.
  - `ScoreCalculator::average(list<?int> $scores): ?int` — promedio redondeado ignorando `null`; `null` si todos son `null`.
  - `config('webpulse.max_pages')` (int env `WEBPULSE_MAX_PAGES`, 20), `config('webpulse.max_pinned_pages')` 10.

- [ ] **Step 1: Tests que fallan**
  - `ScoreCalculatorTest::test_excluded_categories_are_null_and_not_averaged`: findings con 1 error de SEO, categorías `[Performance, Seo, Links]` → `['performance_score' => 100, 'seo_score' => 75, 'links_score' => 100, 'mobile_score' => null, 'overall_score' => 92]`.
  - `ScoreCalculatorTest::test_mobile_category_counts_when_included`: 1 aviso móvil, las 4 categorías → `mobile_score` 90, `overall_score` 98 (`round(390/4)` = 98).
  - `ScoreCalculatorTest::test_mobile_unavailable_does_not_penalize`: finding `mobile_unavailable` (Mobile, Info) → `mobile_score` 100.
  - `ScoreCalculatorTest::test_average_ignores_nulls`: `average([80, null, 60])` → 70; `average([null])` → null.
  - `ModelRelationshipsTest::test_audit_pages_and_pinned_pages_relationships` y `test_previous_full_skips_quick_and_failed_audits` (crea full completed #1, quick #2, full failed #3, full #4 → `#4->previousFull()->id === #1`).
- [ ] **Step 2:** `php artisan test --compact --filter='ScoreCalculatorTest|ModelRelationshipsTest'` → FAIL.
- [ ] **Step 3:** Migraciones, enums, modelos, factories (`AuditPageFactory` con `url` faker y `source` Sitemap; `SitePageFactory`), cambios en `ScoreCalculator` y `config/webpulse.php`. Añadir `'scope', 'mobile_score', 'pages_planned'` al `#[Fillable]` de `Audit`.
- [ ] **Step 4:** mismo filtro → PASS; `php artisan test --compact` → todo verde (el `SiteAuditor` actual sigue llamando `calculate($findings)` con el default).
- [ ] **Step 5: Commit** — `"Modelo de datos para auditorías multipágina y categoría móvil"`

---

### Task 3: Extraer la revisión HTTP de una página (`PageAuditor`)

**Files:**
- Create: `app/Services/Audit/PageAuditor.php`, `app/Services/Audit/PageResult.php`
- Modify: `app/Services/Audit/SiteAuditor.php`
- Test: `tests/Feature/PageAuditorTest.php` (nuevo), `tests/Feature/SiteAuditorTest.php` (debe seguir verde)

**Interfaces:**
- Consumes: `SafeHttpClient`, `PageAnalyzer` (existentes).
- Produces:
  - `final class PageResult { public function __construct(public readonly ?int $httpStatus, public readonly ?int $loadTimeMs, public readonly array $findings /* list<AuditFinding> */, public readonly ?string $error = null) {} }`
  - `PageAuditor::audit(string $url, ?callable $onProgress = null): PageResult` — exactamente la lógica actual de `SiteAuditor::run` entre la descarga y los findings (rendimiento, `PageAnalyzer`, enlaces, imágenes, `page_unavailable`). Si la URL es insegura o no conecta devuelve `PageResult(null, null, [], $mensaje)`. `$onProgress(int $done, int $total)` reemplaza a `reportProgress`.
  - Enlaces e imágenes ya revisados dentro de la misma auditoría no se repiten: `PageAuditor::withLinkCache(string $auditKey): static` usa `Cache::remember("audit:{$auditKey}:head:".sha1($url), 3600, ...)` guardando `['status' => ?int, 'bytes' => int]`.
  - `SiteAuditor::run(Audit $audit)` (scope `quick`) crea **una** fila `audit_pages` (source Home, position 0), delega en `PageAuditor`, guarda los issues con `audit_page_id`, y rellena las puntuaciones de la página y de la auditoría. Mismo comportamiento observable que hoy.

- [ ] **Step 1: Tests que fallan** — `PageAuditorTest::test_returns_findings_status_and_load_time` (copiar el escenario de `test_reports_broken_links_broken_images_and_heavy_images`; assert códigos y `httpStatus` 200), `test_returns_error_for_unreachable_url` (`Http::failedConnection()` → `error` no nulo, `findings` vacío), `test_link_cache_avoids_repeating_head_requests` (dos `audit()` con la misma caché sobre dos páginas que enlazan `/about` → `Http::assertSentCount` cuenta 1 HEAD a `/about`).
  Añadir a `SiteAuditorTest::test_a_healthy_site_gets_perfect_scores`: `$this->assertCount(1, $audit->pages)` y `assertSame(PageSource::Home, $audit->pages->first()->source)`.
- [ ] **Step 2:** `php artisan test --compact --filter='PageAuditorTest|SiteAuditorTest'` → FAIL.
- [ ] **Step 3:** Implementar `PageAuditor` moviendo los métodos privados de `SiteAuditor`; adelgazar `SiteAuditor`.
- [ ] **Step 4:** `php artisan test --compact` → todo verde.
- [ ] **Step 5: Commit** — `"Extrae la revisión HTTP por página a PageAuditor"`

---

### Task 4: Lectura de sitemap y selección de páginas

**Files:**
- Create: `app/Services/Audit/SitemapReader.php`, `app/Services/Audit/PageSelector.php`, `app/Services/Audit/SelectedPage.php`
- Test: `tests/Feature/SitemapReaderTest.php`, `tests/Feature/PageSelectorTest.php`

**Interfaces:**
- Consumes: `SafeHttpClient::get()`, `UrlNormalizer` (existente), `Site::pinnedPages()`.
- Produces:
  - `SitemapReader::urls(string $siteUrl): list<string>` — robots.txt `Sitemap:` (insensible a mayúsculas) → si no hay, `/sitemap.xml`. Sigue `<sitemapindex>` hasta 5 hijos (no recursivo más de un nivel). Rechaza cuerpos > 5 MB. `simplexml_load_string($body, options: LIBXML_NONET | LIBXML_NOERROR | LIBXML_NOWARNING)`; si falla, `[]`. Usa namespaces del protocolo sitemap (`http://www.sitemaps.org/schemas/sitemap/0.9`). Cualquier `UnsafeUrlException`/`ConnectionException`/status ≥ 400 → se ignora esa fuente. Devuelve solo URLs `http(s)` del mismo host que `$siteUrl` (ignorando prefijo `www.`), sin duplicados.
  - `final class SelectedPage { public function __construct(public readonly string $url, public readonly PageSource $source) {} }`
  - `PageSelector::select(Site $site, int $maxPages): list<SelectedPage>` — orden: Home, todas las fijas (aunque superen `$maxPages`), luego sitemap repartido por primer segmento del path en round-robin hasta completar `$maxPages`. Deduplica por `UrlNormalizer::normalize()`.

- [ ] **Step 1: Tests que fallan**
  - `SitemapReaderTest::test_reads_sitemap_listed_in_robots_txt`
  - `test_falls_back_to_sitemap_xml`
  - `test_follows_sitemap_index_up_to_five_children` (índice con 7 hijos → solo se piden 5; `Http::assertSentCount`)
  - `test_ignores_urls_from_other_hosts` (`https://otro.com/x` descartada; `https://www.example.com/a` aceptada para sitio `https://example.com/`)
  - `test_returns_empty_for_invalid_xml_or_html_response`
  - `test_returns_empty_when_sitemap_is_too_large` (`Content-Length`/cuerpo > 5 MB)
  - `test_returns_empty_when_sitemap_points_to_internal_address` (robots apunta a `http://10.0.0.5/sitemap.xml` → `[]`, sin petición a esa IP)
  - `PageSelectorTest::test_home_first_then_pinned_then_sitemap`
  - `test_pinned_pages_are_kept_even_beyond_the_limit` (12 fijas, `maxPages` 5 → 13 páginas, 0 de sitemap)
  - `test_sitemap_sample_is_spread_across_sections` (sitemap con 10 `/blog/*`, 2 `/productos/*`, 1 `/contacto`; `maxPages` 5 → incluye `/contacto`, al menos un `/productos/*` y como mucho 2 `/blog/*`)
  - `test_duplicates_are_removed` (fija igual a una URL del sitemap con barra final distinta → aparece una vez, como Pinned)
- [ ] **Step 2:** `php artisan test --compact --filter='SitemapReaderTest|PageSelectorTest'` → FAIL.
- [ ] **Step 3:** Implementar ambas clases.
- [ ] **Step 4:** mismo filtro → PASS.
- [ ] **Step 5: Commit** — `"Lee el sitemap y elige qué páginas auditar"`

---

### Task 5: Páginas fijas por sitio (UI y rutas)

**Files:**
- Create: `app/Http/Controllers/SitePageController.php`, `app/Http/Requests/StoreSitePageRequest.php`
- Modify: `routes/web.php` (grupo `auth`), `resources/views/sites/show.blade.php`, `app/Http/Controllers/SiteController.php` (`show` pasa `pinnedPages`)
- Test: `tests/Feature/PinnedPagesTest.php`

**Interfaces:**
- Produces:
  - `POST /sites/{site}/pages` → `sites.pages.store`; `DELETE /sites/{site}/pages/{page}` → `sites.pages.destroy` (`scopeBindings()`).
  - `StoreSitePageRequest`: campo `url` requerido, max 2048. `prepareForValidation` resuelve rutas relativas (`/precios`) contra `$site->url` con `UrlResolver::resolve()` y normaliza con `UrlNormalizer::normalize()`. Reglas: `SafeUrl`, mismo host que el sitio (mensaje "La página debe ser del mismo sitio."), único por sitio ("Esa página ya está fijada."), y un `after()` que falla con "Puedes fijar hasta 10 páginas." al llegar a `max_pinned_pages`. `authorize()` → `can('update', $site)`.
  - Redirige a `sites.show` con `status` "Fijamos {url}." / "Quitamos la página fija."

- [ ] **Step 1: Tests que fallan** — `test_owner_can_pin_a_relative_path` (`/precios` → guarda `https://example.com/precios`), `test_rejects_pages_from_another_host`, `test_rejects_duplicates`, `test_limits_pinned_pages_to_ten`, `test_owner_can_remove_a_pinned_page`, `test_other_users_get_404` (store y destroy), `test_page_of_another_site_cannot_be_deleted_through_this_site` (scope binding → 404), `test_site_page_lists_pinned_pages` (GET `sites.show` contiene la URL).
- [ ] **Step 2:** `php artisan test --compact --filter=PinnedPagesTest` → FAIL.
- [ ] **Step 3:** Controlador, request, rutas y sección "Páginas que siempre se auditan" en `sites/show.blade.php` (solo `@can('update')`), con el estilo de tarjetas existente.
- [ ] **Step 4:** mismo filtro → PASS.
- [ ] **Step 5: Commit** — `"Páginas fijas por sitio"`

---

### Task 6: Servicio `browser` (Node + Playwright)

**Files:**
- Create: `docker/browser/Dockerfile`, `docker/browser/package.json`, `docker/browser/package-lock.json`, `docker/browser/src/server.mjs`, `docker/browser/src/audit.mjs`, `docker/browser/src/ip.mjs`, `docker/browser/test/ip.test.mjs`, `docker/browser/test/audit.test.mjs`, `docker/browser/test/fixtures/*.html`
- Modify: `compose.yaml` (servicio `browser`, red `browser_net`; `app` y `queue` en ambas redes; `browser` solo en `browser_net`, sin `ports`)

**Interfaces:**
- Produces: contrato HTTP del spec (sección "Servicio browser"), escuchando en `:3000`. Env: `BROWSER_TOKEN` (requerido), `BROWSER_ALLOW_PRIVATE=1` solo para tests.
  - `ip.mjs`: `export function isPublicAddress(ip: string): boolean` (mismos rangos que `SafeHttpClient::isPublicAddress`, incluidos `100.64.0.0/10`, `192.0.0.0/24`, `198.18.0.0/15`, IPv6 ULA/link-local/`::1`/IPv4-mapeada) y `export async function assertPublicHost(hostname): Promise<void>`.
  - `audit.mjs`: `export async function auditPage(browser, url, { allowPrivate }): Promise<Report>`. Contexto con `devices['Pixel 7']`; CDP `Emulation.setCPUThrottlingRate({ rate: 4 })` y `Network.emulateNetworkConditions({ latency: 150, downloadThroughput: 1.6e6/8, uploadThroughput: 750e3/8, offline: false })`. `page.route('**/*')` aborta esquemas distintos de http/https/data/blob y hosts no públicos. Métricas con `PerformanceObserver` inyectado por `addInitScript` (`largest-contentful-paint`, `layout-shift` sin `hadRecentInput`, `longtask` → TBT = Σ(duración − 50) después de FCP). Recursos con `page.on('response')` usando `request.sizes()` / `resourceType()` agrupados en `document, script, stylesheet, image, font, other`. `goto` con `waitUntil: 'load'`, timeout 45 s, luego espera 2 s para LCP/CLS. Layout con `page.evaluate`: `scrollWidth - innerWidth`, viewport meta, elementos `a, button, input, select, textarea, [role=button]` visibles con `getBoundingClientRect` < 24×24 (máx. 20 en la lista). Captura `type: 'jpeg', quality: 70`, solo viewport, base64.
  - `server.mjs`: `node:http`, un único `chromium.launch()` reutilizado, cola de 1 página a la vez, `GET /health` → 200.
- `Dockerfile`: `FROM mcr.microsoft.com/playwright:v<X.Y.Z>-noble` (misma versión que `playwright` en `package.json`), `npm ci --omit=dev`, `USER pwuser`, `CMD ["node", "src/server.mjs"]`.

- [ ] **Step 1: Tests que fallan (`node --test`)**
  - `ip.test.mjs`: `127.0.0.1`, `10.1.2.3`, `169.254.169.254`, `100.64.0.1`, `::1`, `fd00::1`, `::ffff:127.0.0.1` → false; `93.184.216.34`, `2606:2800:220:1::` → true.
  - `audit.test.mjs` (sirve `fixtures/` con `node:http` en 127.0.0.1 y `allowPrivate: true`): `overflow.html` (div de 600 px) → `layout.horizontal_overflow_px > 0`; `no-viewport.html` → `has_viewport_meta === false`; `tiny-links.html` (5 enlaces de 10×10) → `small_tap_targets.length >= 3`; `console-error.html` → `console_errors.length === 1`; `missing-asset.html` (img a 404) → `failed_requests[0].status === 404`; respuesta incluye `metrics.lcp_ms` numérico y `screenshot` no vacío.
  - `audit.test.mjs`: con `allowPrivate: false`, auditar `http://127.0.0.1:<puerto>/` rechaza con error `blocked`.
  - `server` (en `audit.test.mjs`): sin `Authorization` → 401; `url: "file:///etc/passwd"` → 422.
- [ ] **Step 2:** `docker compose run --rm browser npm test` → FAIL.
- [ ] **Step 3:** Implementar `ip.mjs`, `audit.mjs`, `server.mjs`, Dockerfile y servicio en `compose.yaml` (`environment: BROWSER_TOKEN: ${WEBPULSE_BROWSER_TOKEN}`, `shm_size: 1gb`). En el `.env` local poner `WEBPULSE_BROWSER_URL=http://browser:3000` y un token aleatorio.
- [ ] **Step 4:** `docker compose run --rm browser npm test` → PASS. `docker compose exec app curl -s -H "Authorization: Bearer $TOKEN" -d '{"url":"https://example.com/"}' http://browser:3000/audit | head -c 300` → JSON con `metrics`.
- [ ] **Step 5: Commit** — `"Servicio de navegador con Playwright para métricas móviles"`

---

### Task 7: Cliente PHP del navegador y análisis móvil

**Files:**
- Create: `app/Services/Audit/BrowserClient.php`, `app/Services/Audit/BrowserReport.php`, `app/Services/Audit/MobileAnalyzer.php`, `app/Exceptions/BrowserUnavailableException.php`
- Modify: `config/webpulse.php` (bloques `browser` y `mobile`)
- Test: `tests/Feature/BrowserClientTest.php`, `tests/Unit/MobileAnalyzerTest.php`

**Interfaces:**
- Produces:
  - `config('webpulse.browser')` = `['url' => env('WEBPULSE_BROWSER_URL'), 'token' => env('WEBPULSE_BROWSER_TOKEN'), 'timeout' => 90]`; `config('webpulse.mobile')` con los umbrales del spec (`lcp_slow_ms` 2500, `lcp_poor_ms` 4000, `cls_high` 0.1, `cls_poor` 0.25, `tbt_high_ms` 200, `tbt_poor_ms` 600, `fcp_slow_ms` 3000, `tap_target_px` 24, `min_small_tap_targets` 3, `heavy_page_bytes` 3 * 1024 * 1024).
  - `BrowserClient::isEnabled(): bool` (url no vacía).
  - `BrowserClient::audit(string $url): BrowserReport` — llama primero `SafeHttpClient::assertSafe($url)`; `Http::baseUrl(url)->withToken(token)->timeout(90)->acceptJson()->post('/audit', ['url' => $url])`. `ConnectionException`, 5xx o 504 → `BrowserUnavailableException`; 422 → `UnsafeUrlException`.
  - `BrowserReport::fromArray(array $payload): self` con propiedades readonly `finalUrl, status, metrics (array{fcp_ms:?int,lcp_ms:?int,cls:?float,tbt_ms:?int,load_ms:?int}), resources (array{request_count:int,total_bytes:int,by_type:array<string,int>}), failedRequests (list<array{url:string,status:int}>), consoleErrors (list<string>), layout (array{has_viewport_meta:bool,horizontal_overflow_px:int,small_tap_targets:list<array{selector:string,width:int,height:int}>}), screenshot (?string base64)`.
  - `MobileAnalyzer::findings(BrowserReport $report, string $pageUrl): list<AuditFinding>` — códigos y severidades exactos de la tabla del spec, categoría `IssueCategory::Mobile`, `details` con el valor medido (p. ej. `['lcp_ms' => 4300]`). Mensajes, por ejemplo: "El contenido principal tarda 4,3 s en aparecer en móvil (LCP)."

- [ ] **Step 1: Tests que fallan**
  - `MobileAnalyzerTest`: un test por fila de la tabla en ambos lados del umbral (`test_lcp_over_4000_is_error`, `test_lcp_between_2500_and_4000_is_warning`, `test_lcp_at_2500_is_ok`, igual para CLS, TBT, FCP; `test_missing_viewport_is_error`, `test_horizontal_overflow_is_error`, `test_two_small_tap_targets_are_ok_three_are_warning`, `test_console_errors_warning`, `test_failed_requests_warning`, `test_page_over_3mb_is_warning`), `test_null_metrics_produce_no_findings`, `test_healthy_report_has_no_findings`.
  - `BrowserClientTest`: `test_sends_url_with_bearer_token` (`Http::assertSent` con header y body), `test_internal_url_is_rejected_before_calling_service` (`fakeDns` a `10.0.0.1` → `UnsafeUrlException`, `Http::assertNothingSent()`), `test_connection_failure_throws_browser_unavailable`, `test_disabled_when_url_is_empty`.
- [ ] **Step 2:** `php artisan test --compact --filter='MobileAnalyzerTest|BrowserClientTest'` → FAIL.
- [ ] **Step 3:** Implementar.
- [ ] **Step 4:** mismo filtro → PASS.
- [ ] **Step 5: Commit** — `"Cliente del navegador y reglas de puntuación móvil"`

---

### Task 8: Orquestación de la auditoría completa

**Files:**
- Create: `app/Jobs/AuditPageJob.php`, `app/Jobs/FinalizeAudit.php` (`php artisan make:job`)
- Modify: `app/Jobs/RunAudit.php`, `app/Services/Audit/SiteAuditor.php`, `app/Http/Controllers/AuditController.php`, `app/Http/Controllers/SiteController.php`, `app/Console/Commands/MonitorSites.php`
- Test: `tests/Feature/FullAuditTest.php` (nuevo), `tests/Feature/RunAuditJobTest.php`, `tests/Feature/MonitorSitesTest.php`

**Interfaces:**
- Consumes: `PageSelector::select()`, `PageAuditor::audit()`/`withLinkCache()`, `BrowserClient`, `MobileAnalyzer::findings()`, `ScoreCalculator::calculate()`/`average()`, `UptimeTracker::record(Audit)`.
- Produces:
  - `SiteAuditor::start(Site $site, AuditScope $scope = AuditScope::Quick): Audit`.
  - `AuditController::store`, `storeForSite` y `SiteController::store` crean `AuditScope::Full`. `MonitorSites` sigue con `Quick`.
  - `RunAudit::handle()`: si `scope` es Quick → `SiteAuditor::run()` + `UptimeTracker::record()` (como hoy). Si Full: marca Running (progress 5); `SafeHttpClient::get($site->url)`; si lanza excepción → falla la auditoría con el mensaje y registra uptime (igual que hoy). Si no: `PageSelector::select($site, config('webpulse.max_pages'))`, crea `audit_pages` (position = índice), `pages_planned`, y `Bus::batch(AuditPageJob[])->allowFailures()->finally(fn () => FinalizeAudit::dispatch($audit))->dispatch()`.
  - `AuditPageJob(public AuditPage $page)`, `$tries = 1`, `$timeout = 120`, usa `Batchable`. `handle()`: Running → `PageAuditor::withLinkCache($audit->ulid)->audit($url)` → si `BrowserClient::isEnabled()` y la página respondió < 400: `BrowserClient::audit()` + `MobileAnalyzer::findings()`; guarda captura en `Storage::disk('local')` en `screenshots/{audit_ulid}/{page_id}.jpg` y `screenshot_path`; `metrics`/`resources` en la fila. `BrowserUnavailableException`/`UnsafeUrlException` del navegador → finding `mobile_unavailable` (Mobile, Info, "No se pudieron medir los datos móviles de esta página."). Categorías para `calculate`: las 4 si hubo reporte móvil, si no las 3. Guarda issues con `audit_id` + `audit_page_id`, puntuaciones de página, status Completed (o Failed con `error` del `PageResult`). Actualiza `audits.progress = 10 + intdiv(90 * terminadas, pages_planned)`. `failed()` marca la página Failed.
  - `FinalizeAudit(public Audit $audit)`: puntuaciones de la auditoría = `ScoreCalculator::average()` por columna sobre páginas Completed; `overall_score` = `average()` de las cuatro; `http_status`/`load_time_ms` de la página Home; `pages_crawled` = páginas Completed; status Completed si la Home completó, si no Failed; `finished_at`, `progress` 100; `site.last_checked_at`; `UptimeTracker::record()`.
  - Borrar capturas al borrar un sitio: `Site::deleting` → `Storage::disk('local')->deleteDirectory("screenshots/{ulid}")` por cada auditoría (en `booted()`).

- [ ] **Step 1: Tests que fallan (`FullAuditTest`)** — con `fakeDns`, `Http::fake` del sitio, robots, sitemap y `http://browser.test/audit` (config `webpulse.browser.url` = `http://browser.test`), `Storage::fake('local')`:
  - `test_full_audit_covers_home_pinned_and_sitemap_pages` (1 fija + sitemap de 3, `max_pages` 3 → 3 páginas: Home, Pinned, 1 Sitemap; `pages_crawled` 3; status Completed; progress 100).
  - `test_mobile_findings_and_scores_are_stored_per_page` (browser devuelve LCP 4300 para `/lento` → issue `mobile_lcp_poor` con `audit_page_id` de esa página; su `mobile_score` 75; la auditoría tiene `mobile_score` = promedio).
  - `test_screenshot_is_saved_for_each_page` (`Storage::disk('local')->assertExists(...)`).
  - `test_browser_down_still_completes_audit_without_mobile_score` (`Http::failedConnection()` para browser → todas las páginas con `mobile_unavailable`, `mobile_score` null en páginas y auditoría, `overall_score` igual al promedio de 3 categorías).
  - `test_browser_disabled_skips_mobile_checks` (url vacía → `Http::assertNotSent` a browser).
  - `test_a_pinned_page_returning_404_does_not_fail_the_audit` (la fija tiene issue `page_unavailable`; auditoría Completed).
  - `test_unreachable_home_fails_the_audit_and_records_downtime` (como el test actual de `RunAuditJobTest`).
  - `test_sitemap_pages_on_internal_addresses_are_never_requested`.
  - `MonitorSitesTest::test_scheduled_checks_are_quick_audits` (la auditoría creada tiene scope Quick y no se llama al browser).
  - Ajustar `PublicAuditTest`/`SiteManagementTest` si afirman sobre el número de peticiones.
- [ ] **Step 2:** `php artisan test --compact --filter='FullAuditTest|RunAuditJobTest|MonitorSitesTest'` → FAIL.
- [ ] **Step 3:** Implementar jobs, cambios en `RunAudit`, `SiteAuditor::start`, controladores y `MonitorSites`.
- [ ] **Step 4:** `php artisan test --compact` → todo verde.
- [ ] **Step 5: Verificar en Docker** — `docker compose restart queue`, auditar un sitio real desde la UI → la barra avanza por páginas y termina en Completed con `mobile_score`.
- [ ] **Step 6: Commit** — `"Auditoría completa por lotes con revisión móvil por página"`

---

### Task 9: Datos del reporte (`AuditReport`)

**Files:**
- Create: `app/Services/Audit/AuditReport.php`, `lang/es/issues.php` (`php artisan lang:publish` no es necesario; crear el archivo a mano)
- Test: `tests/Feature/AuditReportTest.php`

**Interfaces:**
- Consumes: `Audit::pages()`, `Audit::previousFull()`, `AuditIssue::page()`.
- Produces:
  - `AuditReport::for(Audit $audit): self` (carga `site`, `pages.issues`).
  - `pages(): Collection<AuditPage>` — ordenadas por `overall_score` ascendente (null al final).
  - `issueSummary(): list<array{code: string, category: IssueCategory, severity: IssueSeverity, message: string, pages_count: int, urls: list<string>, recommendation: ?string}>` — agrupado por `code`, ordenado por severidad (error primero) y luego `pages_count` desc. `message` del primer issue. `recommendation` = `__("issues.recommendations.{$code}")` o null si no existe la clave.
  - `comparison(): ?array{previous: Audit, deltas: array{overall_score: ?int, performance_score: ?int, seo_score: ?int, links_score: ?int, mobile_score: ?int}, new_codes: list<string>, resolved_codes: list<string>}` — null si no hay `previousFull()`. Delta null si cualquiera de los dos valores es null.
  - `resourceTotals(): array<string, int>` — suma de `resources.by_type` de todas las páginas.
  - `lang/es/issues.php`: `['recommendations' => [codigo => texto]]` para todos los códigos existentes y los móviles.

- [ ] **Step 1: Tests que fallan** — `test_pages_are_sorted_worst_first`, `test_issues_are_grouped_by_code_with_page_count`, `test_summary_includes_recommendation_text`, `test_comparison_is_null_for_first_full_audit`, `test_comparison_ignores_previous_quick_audits`, `test_comparison_reports_score_deltas_and_new_and_resolved_codes` (anterior con `missing_h1`, actual con `mobile_cls_high` → `new_codes` `['mobile_cls_high']`, `resolved_codes` `['missing_h1']`), `test_delta_is_null_when_previous_had_no_mobile_score`, `test_resource_totals_sum_all_pages`.
- [ ] **Step 2:** `php artisan test --compact --filter=AuditReportTest` → FAIL.
- [ ] **Step 3:** Implementar.
- [ ] **Step 4:** mismo filtro → PASS.
- [ ] **Step 5: Commit** — `"Datos del reporte: comparación, problemas agrupados y recomendaciones"`

---

### Task 10: Reporte nuevo, página de auditoría y capturas

**Files:**
- Modify: `resources/views/audits/report.blade.php`, `resources/views/audits/show.blade.php`, `app/Http/Controllers/AuditController.php` (`report`, `show`, nuevo `screenshot`), `routes/web.php`, `resources/views/sites/show.blade.php` (columna Móvil en historial)
- Create: `resources/views/components/score-delta.blade.php`, `resources/views/components/resource-bar.blade.php`, `resources/views/components/pages-table.blade.php`
- Test: `tests/Feature/AuditReportPageTest.php`, `tests/Feature/PublicAuditTest.php`

**Interfaces:**
- Consumes: `AuditReport::for()` y sus métodos (Task 9).
- Produces:
  - `GET /audits/{audit}/pages/{page}/screenshot` → `audits.pages.screenshot`, `scopeBindings()`, `Gate::authorize('view', $audit)`, responde `Storage::disk('local')->response($page->screenshot_path)` con `Cache-Control: private, max-age=86400`; 404 si no hay captura.
  - `<x-score-delta :value="?int" />` — "+5" verde, "−3" rojo, nada si null.
  - `<x-resource-bar :bytes="array<string,int>" />` — barra SVG apilada por tipo con leyenda en KB (sin librerías, como `score-chart`).
  - `<x-pages-table :pages="Collection" :audit="Audit" />` — usada en `show` y `report`.
  - Estructura del reporte (en este orden, todo imprimible con `break-inside-avoid`): encabezado; 5 puntuaciones con `score-delta`; "Qué cambió desde {fecha}" (si hay comparación); tabla de páginas; "Problemas encontrados" desde `issueSummary()` con páginas afectadas y recomendación; "Detalle por página" con captura (`<img loading="lazy">` máx. 220 px de ancho), métricas LCP/CLS/TBT/FCP, `resource-bar` y lista de problemas de la página. Auditorías `quick` muestran el reporte sin secciones móviles.

- [ ] **Step 1: Tests que fallan** — `test_report_shows_pages_table_and_grouped_issues`, `test_report_shows_recommendations`, `test_report_shows_comparison_when_previous_full_audit_exists`, `test_report_for_quick_audit_has_no_mobile_section`, `test_screenshot_is_served_to_whoever_can_view_the_audit`, `test_screenshot_of_private_audit_is_404_for_others`, `test_screenshot_of_page_from_another_audit_is_404`, `test_issue_text_is_escaped` (mensaje con `<script>` aparece escapado). Ajustar asserts de `PublicAuditTest` que dependan del HTML viejo.
- [ ] **Step 2:** `php artisan test --compact --filter='AuditReportPageTest|PublicAuditTest'` → FAIL.
- [ ] **Step 3:** Implementar vistas, componentes, ruta y acción `screenshot`. Usar la skill `tailwindcss-development`.
- [ ] **Step 4:** `php artisan test --compact` → todo verde; `npm run build` sin errores.
- [ ] **Step 5: Verificar en el navegador** — abrir `/audits/{ulid}/report` de una auditoría completa real en Docker; revisar vista previa de impresión (Cmd+P): sin cortes feos de tablas, capturas visibles.
- [ ] **Step 6: Commit** — `"Reporte detallado con páginas, móvil, comparación y capturas"`

---

### Task 11: Seeder, CI y documentación

**Files:**
- Modify: `database/seeders/DatabaseSeeder.php` (sin factories: una auditoría `full` con 4 páginas, `mobile_score`, métricas, recursos y algunos issues móviles en "Mi tienda"; 2 páginas fijas)
- Modify: `.github/workflows/tests.yml` (job `browser`: `docker build docker/browser` y `docker run --rm <img> npm test`)
- Modify: `README.md` (sección "Ejecutar con Docker"), `docs/arquitectura.md` (flujo con lotes, `audit_pages`, `site_pages`, tabla de códigos móviles), `docs/seguridad.md` (SSRF dentro del navegador y su limitación de DNS rebinding/WebSockets)
- Test: `php artisan migrate:fresh --seed` y la suite completa

- [ ] **Step 1:** Actualizar seeder; `docker compose exec app php artisan migrate:fresh --seed` → sin errores; el reporte de "Mi tienda" se ve completo.
- [ ] **Step 2:** CI y docs.
- [ ] **Step 3:** `php artisan test --compact` → todo verde; `vendor/bin/pint --dirty --format agent`; `docker compose run --rm browser npm test` → verde.
- [ ] **Step 4: Commit** — `"Datos demo, CI del servicio de navegador y documentación"`
