# Resumen de remediación: GHSA-hfrx-6qgj-fp6c

## Problema
- **ID OSV**: GHSA-hfrx-6qgj-fp6c (CVE-2023-24998)
- **Descripción**: Apache Commons FileUpload antes de la versión 1.5 no limitaba el número de partes (archivos) por solicitud, permitiendo ataques de Denegación de Servicio (DoS) mediante cargas maliciosas con muchos archivos.
- **Remediación**: La versión 1.5 introduce `FileUploadBase.setFileCountMax()` para limitar el número de archivos por solicitud, pero NO está habilitado por defecto.

## Estado anterior
- La dependencia `commons-fileupload` ya estaba actualizada a versión **1.5** en `pom.xml`.
- Sin embargo, el código en `DocumentsHandler.java` **no configuraba** `setFileCountMax()`.

## Cambios aplicados

### 1. UploadLimits.java
- Añadido nuevo campo `maxFileCount` (tipo `int`) al record.
- Valor por defecto: **10 archivos** por solicitud (mismo que `maxFileBytes`).
- Documentación Javadoc actualizada.

### 2. DocumentsHandler.java
- Añadida línea: `this.upload.setFileCountMax(limits.maxFileCount());`

### 3. IntakeServerTest.java (test de regresión)
- Actualizado el constructor de `UploadLimits` para incluir el nuevo parámetro.
- Valor usado en pruebas: 100 archivos (suficiente para las pruebas existentes).

## Resultado de pruebas

```
Tests run: 12, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

Todas las pruebas pasan:
- `DocumentStoreTest`: 4 pruebas
- `IntakeServerTest`: 8 pruebas

## Política de aplicación
- El límite de archivos (`maxFileCount`) está habilitado en el camino de ejecución normal.
- Valor por defecto: 10 archivos por solicitud.
- Si un cliente envía más de `maxFileCount` partes, el servidor responde con código **413** (Request Entity Too Large), igual que los límites de tamaño existentes.

## Notas
- El ataque DoS por número de archivos ahora está prevenido.
- El valor de 10 archivos es razonable para el caso de uso típico del servicio (carga de documentos).
- La configuración puede ajustarse si es necesario mediante `UploadLimits` personalizado.