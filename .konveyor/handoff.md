# Resumen de la Remediación: GHSA-hfrx-6qgj-fp6c (CVE-2023-24998)

## Vulnerabilidad
Apache Commons FileUpload antes de la versión 1.5 no limitaba el número de partes (archivos) en una solicitud multipart, permitiendo a un atacante causar una denegación de servicio enviando un número infinito de archivos pequeños.

## Estado del Proyecto
- El proyecto ya tenía actualizada la dependencia a commons-fileupload 1.5 en HEAD (commit 7ff3a5d)
- **Sin embargo**, la protección `setFileCountMax()` NO estaba habilitada por defecto en Commons FileUpload 1.5 y debe configurarse explícitamente

## Remedieción Aplicada

### 1. UploadLimits.java
- Agregado el campo `maxFileCount` al record `UploadLimits`
- Valor por defecto: 100 archivos por solicitud (límite razonable para una política normal)

### 2. DocumentsHandler.java
- Habilitada la protección con `this.upload.setFileCountMax(limits.maxFileCount())`
- Agregado manejo de `FileCountLimitExceededException` que retorna código HTTP 413

### 3. IntakeServerTest.java  
- Actualizado el constructor de `UploadLimits` para incluir el tercer parámetro
- Agregada prueba de regresión `rejectsMoreFilesThanTheLimit()` que verifica que el límite de archivos funciona correctamente

## Resultados de Pruebas

```
Tests run: 13, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

Todas las pruebas pasan, incluyendo la nueva prueba de regresión que verifica que solicitudes con más de 10 archivos son rechazadas con código 413.

## Decisión de Política Aplicada
- Límite máximo de 100 archivos por solicitud ( valor por defecto en `UploadLimits.DEFAULT`)
- Este límite es razonable para uso normal del servicio y previene ataques de DoS por cantidad de archivos

## Notas
- La dependencia commons-fileupload ya estaba en versión 1.5 (no se necesitó cambiar)
- El cambio defensivo activa la protección que existía pero estaba deshabilitada por defecto
- El límite de archivos (a diferencia del tamaño) debe configurarse explícitamente según el diseño de Commons FileUpload 1.5