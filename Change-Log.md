## change log

### 5.0.5-SNAPSHOT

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
