# Plan: Remediation for GHSA-hfrx-6qgj-fp6c (CVE-2023-24998)

## SHAs de referencia
- **HEAD actual:** `7ff3a5de7a875bd43ec79d9beaa461ded779ed5f`
- **Origen esperado:** `6668b80de12c1a567ba8b144d3324ecc650a35e2`

## Análisis del problema

### Vulnerabilidad
El OSV GHSA-hfrx-6qgj-fp6c (CVE-2023-24998) describe una vulnerabilidad de denegación de servicio en Apache Commons FileUpload anterior a la versión 1.5. El problema es que no existía límite en el número de partes (archivos) de una solicitud multipart, permitiendo a un atacante enviar un número infinito de partes pequeñas para agotar recursos.

### Paquete afectado en este proyecto
- **commons-fileupload:commons-fileupload** (versiones anteriores a 1.5)
- En el commit 6668b80 el proyecto usaba versión `1.4`
- En HEAD (7ff3a5d) ya está actualizada a versión `1.5`

## Cambio defensivo aplicado

El commit `7ff3a5d` ya aplicó el cambio:
- Actualización de `commons-fileupload.version` de `1.4` a `1.5` en `pom.xml`

## Código relevante

### Entry point de la aplicación
- **Archivo:** `src/main/java/com/example/intake/Application.java`
- Crea el servidor HTTP y configura los límites de upload

### Donde se usa FileUpload
- **Archivo:** `src/main/java/com/example/intake/DocumentsHandler.java`
- Línea 34: `this.upload = new FileUpload(factory);`
- Líneas 36-37: Configura límites de tamaño:
  ```java
  this.upload.setSizeMax(limits.maxRequestBytes());
  this.upload.setFileSizeMax(limits.maxFileBytes());
  ```

### Límites existentes
- **Archivo:** `src/main/java/com/example/intake/UploadLimits.java`
-Define `maxRequestBytes` y `maxFileBytes`
- Valores por defecto: 50 MiB por solicitud, 10 MiB por archivo

## Protección activa

Con Commons FileUpload 1.5, existe un nuevo método `setFileCountMax(long)` que limita el número de archivos por solicitud. Sin embargo, **esta protección NO está habilitada por defecto** y debe configurarse explícitamente.

**Hallazgo:** El código actual en `DocumentsHandler.java` NO configura `setFileCountMax()`. La actualización a versión 1.5 proporciona la API, pero la protección contra cantidad infinita de archivos **no está activa** porque falta configuración explícita.

## Criterios de prueba funcional

1. Ejecutar `mvn -B clean test` - todos los tests deben pasar
2. Verificar que se usa commons-fileupload 1.5
3. Opcional: agregar configuración de `setFileCountMax` en `DocumentsHandler` para activar protección completa

## Decisión de política no especificada

El OSV indica que `FileUploadBase.setFileCountMax` "is not enabled by default and must be explicitly configured". El mantenedor no especificó:
- Cuál es el límite máximo apropiado de archivos por solicitud
- Si debe integrarse con `UploadLimits` o configurarse independientemente

**Recomendación:** Agregar en `DocumentsHandler.java` la línea:
```java
this.upload.setFileCountMax(limits.maxFileCount()); // si se añade este método a UploadLimits
```
o un valor fijo razonable (ej: 100 archivos).