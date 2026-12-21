# clarifications.md

Auditoría independiente (reviewer) sobre la v0.2, 2026-11-28. Resolución en v0.3, 2026-12-01.

| ID | Tipo | Sección | Hallazgo | Pregunta | Opción recomendada | Respuesta del humano | Resuelto en versión |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CL-01 | contradicción | §1, §4.1, §8, AC-10 | `data` y `errors` se omiten del JSON (`@JsonInclude(NON_NULL)` en ApiResponse.java:36 y `non_null` en application.yml:113); el 403 de clave temporal lleva `errors:["PASSWORD_CHANGE_REQUIRED"]`. | ¿Claves presentes u omitidas? ¿`errors` con códigos estables? | Documentar omisión; `errors` = detalles opcionales. | Aceptado (corrección técnica) | 0.3 |
| CL-02 | hecho técnico falso | §1, §2 | En Spring 6.1 la ruta inexistente lanza `NoResourceFoundException`; hoy da 500 (GlobalExceptionHandler.java:216). | ¿Qué excepción se maneja? | Manejar `NoResourceFoundException`; no tocar propiedades yml. | Aceptado | 0.3 |
| CL-03 | no verificable | AC-002-09 | El 403 PASSWORD_CHANGE_REQUIRED no tiene test; el 401 solo comprueba status. | ¿Test nuevo? | Sí, con `esPasswordTemporal=true` y token real. | Aceptado | 0.3 |
| CL-04 | no verificable | AC-002-06/07 | Sin mocks en los tests; difícil provocar 500/409 sin tocar producción. | ¿Controller de test? | `@TestConfiguration` con controller dedicado en `src/test`. | Aceptado | 0.3 |
| CL-05 | contradicción | AC-002-07, §7 | El texto 500 vigente difiere del propuesto. | ¿Cambiar texto? | Mantener el vigente. | Default (DF-002-01) | 0.3 |
| CL-06 | caso límite | §2 | Errores fuera de MVC devuelven el formato de Boot; `/error` no está en `permitAll`. | ¿Entra en alcance? | Fuera de alcance; PQ para T-33. | Default (DF-002-03) | 0.3 (PQ-002-02 abierta) |
| CL-07 | ambigüedad | §2 | Otras excepciones que hoy dan 500: `sort` inválido, multipart (413), 406, etc. | ¿Cuáles entran? | Incluir `sort`, 413, 406. | Default (DF-002-04) | 0.3 |
| CL-08 | conflicto | AC-002-06 | `DataIntegrityViolation` mezcla duplicado, FK, NOT NULL. | ¿Todo 409? | 409 con mensaje fijo, sin `getMessage()`. | Default (DF-002-02), coherente con respuesta 4 del humano | 0.3 |
| CL-09 | ambigüedad | §2, §4.2 | JSON malformado y 403 por `@PreAuthorize` ya pasan por el advice y no tienen AC. | ¿No regresión? | AC de no regresión; sin handlers nuevos de seguridad. | Aceptado | 0.3 (AC-002-08, 14) |
| CL-10 | hecho no comprobado | SUP-002-01 | Sin token da 401; con clave temporal da 403 (no 404). | ¿Cerrar SUP? | Cerrar; AC-001 "sin clave temporal". | Aceptado | 0.3 |
| CL-11 | conflicto | §2 | La lista de códigos está solo en constitution.md:40. | ¿Enmienda mínima? | Cambiar la línea 40 y la tabla de enmiendas (1.0.2). | Aceptado | 0.3 |