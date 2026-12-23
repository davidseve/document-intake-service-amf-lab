# Plan de remediación: GHSA-hfrx-6qgj-fp6c

## SHAs de referencia
- **HEAD actual**: `e08c672767fc6d7151a322e7d01903b01489ea7b`
- **SHA origen (main)**: `f859bf0a1069791f405178b89202b3b2f5c4d293`
- **Baseline**: `e08c672767fc6d7151a322e7d01903b01489ea7b` (ya coincide con HEAD)

## Análisis del problema

### Vulnerabilidad
- **OSV ID**: GHSA-hfrx-6qgj-fp6c (alias CVE-2023-24998)
- **Resumen**: Apache Commons FileUpload antes de 1.5 no limita el número de partes (= archivos) de una solicitud, permitiendo ataques DoS mediante cargas maliciosas.
- **Remediación encommons-fileupload**: La versión 1.5 introduce `FileUploadBase.setFileCountMax()` para limitar el número de archivos por solicitud.

### Estado actual de la aplicación
- La dependencia `commons-fileupload` ya está actualizada a versión **1.5** en `pom.xml`.
- Sin embargo, el código en `DocumentsHandler.java` **no configura** `setFileCountMax()`.
- Según la OSV: "like all of the file upload limits, the new configuration option (FileUploadBase#setFileCountMax) is not enabled by default and must be explicitly configured."

## Código relevante

### Entry point normal
1. `Application.main()` → crea `DocumentStore` y llama a `IntakeServer.start()`
2. `IntakeServer.start()` → crea `DocumentsHandler(store, limits)` con `UploadLimits.DEFAULT`
3. `DocumentsHandler` → crea `FileUpload` y configura `setSizeMax()` y `setFileSizeMax()`

### Archivo clave: `DocumentsHandler.java`
```java
this.upload = new FileUpload(factory);
this.upload.setSizeMax(limits.maxRequestBytes());
this.upload.setFileSizeMax(limits.maxFileBytes());
// FALTA: this.upload.setFileCountMax(limits.maxFileCount());
```

### Nuevo componente necesario: `UploadLimits.java`
Extender el record para incluir el límite de archivos:
```java
public record UploadLimits(long maxRequestBytes, long maxFileBytes, int maxFileCount)
```

## Cambio defensivo requerido

1. **Modificar `UploadLimits.java`**:
   - Añadir campo `maxFileCount` (int)
   - Valor por defecto sugerido: 10 archivos por solicitud

2. **Modificar `DocumentsHandler.java`**:
   - Añadir `this.upload.setFileCountMax(limits.maxFileCount());`

3. **Propagación de configuración**:
   - `IntakeServer.start()` debe aceptar el nuevo parámetro o usar DEFAULT

## Criterio de prueba funcional

- Ejecutar `mvn -B clean test` y verificar que pasan todas las pruebas.
- El ataque DoS por número de archivos debe ser prevenido: si un cliente envía más de `maxFileCount` partes, el servidor debe responder con código 413 (como ocurre con los límites de tamaño existentes).

## Decisión de política no especificada por el mantenedor

- El valor exacto de `maxFileCount` no está definido en la OSV ni en la documentación de la librería.
- Se adoptará un valor razonable (10) igual que el límite de tamaño por archivo.