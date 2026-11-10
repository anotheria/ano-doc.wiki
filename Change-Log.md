## change log

### 5.1.1 - 2026-11-10
* Generated CMS dialogs now escape the values of single-line input fields — `<ano:write>` defaults to `filter=false`, so values containing double quotes were cut off in the browser and the truncated text overwrote the stored value on save (refs anotheria/houseid-backend#259)
* Updated parent to 4.6 and migrated tests from JUnit 4 to JUnit 5 (junit-jupiter 5.11); removed the redundant JUnit 4 `MirrorTestSuite`
* Bumped ano-util to 4.0.10 and moskito to 5.0.2

### 5.1.0 - 2026-10-02
* Added auto-transfer support: documents now remember when they were last transferred to another instance (`AbstractASGDocument.getLastTransferTimestamp()`/`setLastTransferTimestamp()`, kept as an internal property so it doesn't change footprint, author or last update timestamp)
* `ObjectInfo` exposes `lastTransferTimestamp` and `getLastTransferTimestampAsISO()` ("never" if not transferred); also included in its XML representation
* New `ASGService.markDocumentsTransferred(Map<String, List<String>>, long)` (default no-op); CMS-based services generate an implementation that stamps all documents of a transfer and stores the module once, without firing update events (which would retrigger the transfer)
* Fixed JSP name clash between container pages and document show pages (e.g. `Parent.elements` vs. document `ParentElement`), which made one page silently overwrite the other and failed at runtime with "No bean found under attribute key pagingControl"; container pages are now named `Show<Document>Container<Property>`
* Generator now fails loudly when two artefacts with different content would be written to the same file

### 5.0.7 - 2026-09-28
* New transfer logic built on the REST API: added `TransferAPIGenerator` and `TransferSupportGenerator`, which generate a per-module `<Module>TransferSupport` (loads documents and collects their links) and a `TransferSupportRegistrar`; the transfer engine itself now lives in ano-site (`net.anotheria.anosite.transfer.DocumentTransferService`)
* Removed the old JSON-based transfer code from generated services (`fetch<Document>`, `executeParsingForDocument`, generated `ModuleName`/`DocumentName` enums and parsing util service) and from `ModuleActionsGenerator`
* Extended REST VO and REST resource generators for the transfer

### 5.0.6 - 2026-06-26
* `McpToolsGenerator` now generates a Create tool per document (`{module}_create_{document}`) alongside the existing List/Get/Update tools — builds an empty document via its factory, sets any provided fields (with type parsing for primitives and per-language handling for multilingual fields/links), persists via `create{Document}`, and returns the new id; the tool is registered in the per-document and `all()` bundle methods

### 5.0.5 - 2026-06-26
* Generation failures now fail the Maven build instead of being logged and ignored: `GeneratorMojo` rethrows caught exceptions as `MojoExecutionException` (previously logged at INFO and swallowed, so the build kept going)
* `datadef.xml` and `context.xml` parse errors now propagate and fail the build (were `printStackTrace` + partial result); `FileWriter` now fails on write errors of generated files; `CMSFilterGenerator`, `CMSMappingsConfiguratorGenerator` and `ModuleActionsGenerator` section generation now propagate instead of print-and-continue
* Optional config files (datatypes/decorators/filters/validators) are now skipped with a WARN only when absent; a present-but-malformed one fails the build instead of being silently ignored with partial data
* `editview_def.xml` stays optional — data-only generation is still supported

### 5.0.4
* **Breaking:** removed `getLastUpdateTimestamp()` and `getFootprint()` from `DataObject` interface — use `getObjectInfo().getLastChangeTimestamp()` and `getObjectInfo().getFootprint()` instead
* Added REST API generator layer: `RestVOGenerator` (per-document VO), `RestResourceGenerator` (per-module JAX-RS resource with full CRUD), `RestAPIGenerator` (orchestrator)
* Added MCP tools generator layer: `McpToolsGenerator` (per-module `{Module}McpTools.java` with List/Get/Update inner classes per document), `McpAPIGenerator` (orchestrator)
* Retired legacy `generateRestAction` from `ModuleActionsGenerator`; `generateTransferAction` now uses the REST PUT endpoint
* Generator: optional config files (datatypes, decorators, filters, validators) now print a WARN to stderr instead of silently swallowing parse errors

### 5.0.1
* changed default items on page to 100, changed options: removed 5,10, 25
* removed generation of not-required exceptions (NonFound exception in service layer, which were not used)

### 5.0.0
* Restructured plugin and ano-doc into one project (this). Main reason is the easier release cycle. 

### 4.1.3
* https://github.com/anotheria/ano-doc/issues/34
