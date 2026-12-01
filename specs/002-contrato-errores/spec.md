# Spec 002 — Contrato de errores API
Estado: Borrador (pendiente de G-Spec) · Versión: 0.3 · Rama: feat/002-contrato-errores · RF: RNF-MAN04, RNF-MAN05 (T-09) · Depende de: 001 (baseline)

## 1. Objetivo
Que toda respuesta de error de la API que se produce dentro de Spring MVC use el mismo formato (`ApiResponse`),
con mensajes en español y sin filtrar detalles internos (stacktrace, SQL, nombres de clases o constraints).
Hoy los errores propios de Spring MVC (ruta inexistente, método no permitido, content-type no soportado,
parámetros inválidos, `sort` inválido) y las violaciones de integridad de BD caen en el handler genérico y
devuelven 500. Beneficia al frontend (interpreta errores sin lógica por endpoint) y a soporte.

## 2. Alcance
**Incluye:** nuevos handlers en `GlobalExceptionHandler` para:
ruta inexistente (`NoResourceFoundException`; `NoHandlerFoundException` solo por robustez), método no
permitido, content-type no soportado, `Accept` no soportado (406), parámetro requerido faltante, parámetro con
tipo incorrecto, `sort`/propiedad inválida (`PropertyReferenceException`), archivo demasiado grande
(`MaxUploadSizeExceededException`, 413), violación de integridad de BD. Mantener el mensaje 500 vigente.
Tests de contrato (MockMvc) que cubren también los 401/403 emitidos por filtros y los de `@PreAuthorize`.
Enmienda 1.0.2 de `docs/constitution.md` (Título IV, línea de códigos HTTP): añadir 405, 406, 413 y 415.
**No incluye:** campo `path` (D-002-01); `correlation id` (T-33); cambio del formato de `errors` en validación;
reescribir `RestAuthenticationEntryPoint` o `CambioPasswordObligatorioFilter` (solo se verifica su formato);
errores fuera de Spring MVC (ver PQ-002-02); `CorreoNoEnviadoException` (conserva su handler actual);
`ConstraintViolationException`/`HandlerMethodValidationException` (hoy sin uso verificado; el plan lo
confirmará); `/actuator` y `/swagger` (otro formato); `size`/`page` fuera de rango (Spring Data los corrige sin error).

## 3. Actores y permisos
Cualquier cliente de la API. Sin endpoints nuevos ni cambios de permisos.

## 4. Flujos
### 4.1 Flujo principal
1. Un cliente envía una petición que provoca un error dentro de Spring MVC.
2. La API responde con el código HTTP que corresponde y un cuerpo `ApiResponse`: `success=false`, `message`
   en español, `timestamp`, y `errors` solo cuando hay detalles (campos, parámetros o código estable).
   `data` y `errors` **se omiten del JSON cuando son null** (config actual de Jackson); no hay campo `path`.
### 4.2 Alternativos
- `@Valid` inválido: 400 con `errors` = lista `"campo: mensaje"` (sin cambios).
- 403 por clave temporal: `errors:["PASSWORD_CHANGE_REQUIRED"]` (código estable, sin cambios).
- 401/403 emitidos en filtros: mismo formato `ApiResponse` (ya existente).
### 4.3 Error
- Excepción no prevista: 500 con el mensaje vigente; el detalle solo en el log del servidor.

## 5. Reglas de negocio aplicables
Ninguna RN. Aplican la Constitución (Título II: errores y logging; Título IV: contrato y códigos HTTP).

## 6. Datos
Sin cambios de entidades ni migraciones.

## 7. Interfaz
N/A — API. Mensajes (español): 404 "Recurso no encontrado"; 405 "Método HTTP no permitido";
415 "Tipo de contenido no soportado"; 406 "Formato de respuesta no soportado";
400 "Falta el parámetro obligatorio: {nombre}" / "Valor inválido para el parámetro: {nombre}" /
"Parámetro de ordenamiento inválido"; 413 "El archivo supera el tamaño máximo permitido";
409 "La operación viola una restricción de datos"; 500 "Ocurrió un error interno. Por favor intenta más tarde." (vigente).

## 8. Integraciones y contratos
Contrato de error (JSON): `{ "success": false, "message": "...", "errors": [...]?, "timestamp": "..." }`
(`errors` opcional; `data` ausente). Códigos añadidos al listado del proyecto: 405, 406, 413, 415 (constitución 1.0.2).

## 9. Requisitos no funcionales y estrategia de prueba
- RNF-MAN04: mensajes en español, sin stacktrace al cliente. RNF-MAN05: excepciones centralizadas.
- Sin SQL, tablas, constraints ni clases en ninguna respuesta. El 409 usa mensaje fijo, nunca `getMessage()`.
- Los AC de 500 y 409 se prueban con un controller que existe solo en `src/test` (`@TestConfiguration`)
  que lanza las excepciones, sin tocar código de producción ni depender de datos. Resto con MockMvc +
  `AbstractAuthTest` (MySQL de CI) y tokens reales.

## 10. Criterios de aceptación
- **AC-002-01** — Dado un usuario autenticado **sin clave temporal**, cuando llama a una ruta inexistente, entonces 404, `success=false`, mensaje "Recurso no encontrado".
- **AC-002-02** — Dado un usuario autenticado, cuando usa un método HTTP no soportado por una ruta existente, entonces 405 y mensaje en español.
- **AC-002-03** — Dado un usuario autenticado, cuando envía un `Content-Type` no soportado a un endpoint con cuerpo, entonces 415 y mensaje en español.
- **AC-002-04** — Cuando falta un parámetro obligatorio, entonces 400 y el mensaje nombra el parámetro.
- **AC-002-05** — Cuando un parámetro o variable de ruta tiene tipo inválido (texto en un id numérico), entonces 400 y el mensaje nombra el parámetro.
- **AC-002-06** — Cuando ocurre una violación de integridad de BD, entonces 409 con mensaje fijo y sin SQL, tabla ni constraint.
- **AC-002-07** — Cuando ocurre una excepción inesperada, entonces 500 con el mensaje vigente, sin stacktrace ni clases en el cuerpo; el detalle queda en el log.
- **AC-002-08** — (no regresión) `@Valid` inválido sigue dando 400 con `errors` = `"campo: mensaje"`; JSON malformado sigue dando 400.
- **AC-002-09** — Un 401 (sin token o token inválido) y el 403 `PASSWORD_CHANGE_REQUIRED` (usuario con `esPasswordTemporal=true`, token real) mantienen el formato `ApiResponse`. Requiere test nuevo para el 403.
- **AC-002-10** — Ninguna respuesta de error contiene `path`; todas incluyen `timestamp` y `Content-Type: application/json`.
- **AC-002-11** — Cuando se pide un listado con `sort` por una propiedad inexistente, entonces 400 "Parámetro de ordenamiento inválido".
- **AC-002-12** — Cuando una subida excede el tamaño máximo configurado, entonces 413 con mensaje en español.
- **AC-002-13** — Cuando el `Accept` pide un formato no soportado, entonces 406 con mensaje en español.
- **AC-002-14** — (no regresión) El 403 por rol vía `@PreAuthorize` mantiene el formato `ApiResponse`.

## 11. Supuestos, decisiones y preguntas abiertas
| ID | Pregunta / decisión | Estado |
|---|---|---|
| PQ-002-01 | ¿Se amplían los códigos HTTP con 405 y 415? | Resuelta 2026-11-28: opción A (+406 y 413 por CL-07). |
| PQ-002-02 | Errores fuera de MVC (`/error` de Boot, fallos de filtro JWT con BD caída): ¿formato `ApiResponse`? | Abierta; se difiere a T-33 (observabilidad). No bloquea G-Spec. |
| SUP-002-01 | Sin token a ruta inexistente → 401; con clave temporal → 403 | Cerrada (verificada por reviewer, SecurityConfig.java:104). |
| D-002-01 | No se agrega `path` al contrato | Decidido 2026-11-28 |
| DF-002-01 | Se mantiene el texto actual del 500 | Default aceptado 2026-12-01 |
| DF-002-02 | Integridad de BD → 409 genérico (no se distingue FK/NOT NULL) | Default aceptado 2026-12-01 |
| DF-002-03 | Errores fuera de MVC fuera de alcance (PQ-002-02) | Default aceptado 2026-12-01 |
| DF-002-04 | Se incluyen `sort` inválido, 413 y 406 | Default aceptado 2026-12-01 |

## 12. Registro de cambios# Clarificaciones — Spec 002

Auditoría independiente (reviewer) sobre la v0.2, 2026-11-28. Resolución en v0.3, 2026-12-01.

| ID | Tipo | Sección | Hallazgo | Pregunta | Opción recomendada | Respuesta del humano | Resuelto en versión |
|---|---|---|---|---|---|---|---|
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
| Versión | Fecha | Cambio | Aprobado por |
|---|---|---|---|
| 0.1 | 2026-11-28 | Borrador inicial | — |
| 0.2 | 2026-11-28 | PQ-002-01 resuelta (405 y 415) | Humano |
| 0.3 | 2026-12-01 | Resuelve CL-01…CL-11 del reviewer; defaults DF-002-01…04 | Humano (defaults) |