# UrbanFix — Reporte de bugs

Tinal · QA · 23/12/2026

## Resumen

| ID | Título | Severidad | Prioridad | Estado | Retest |
| --- | --- | --- | --- | --- | --- |
| UFS-92 | Cancelar una solicitud PENDING devuelve 500 | Alta | Alta | Finalizado | OK, 18/12/2026 |
| UFS-94 | type incorrecto al re-ofertar al técnico que rechazó | Menor | Baja | Finalizado | Sin registrar |
| UFS-95 | type incorrecto al enviar una segunda oferta | Menor | Baja | Finalizado | Sin registrar |

Severidad y prioridad de UFS-94 y UFS-95: propuestas, a confirmar con el PM.

## UFS-92 — PATCH /api/solicitudes/:id/cancelar devuelve 500 en una solicitud PENDING

**Entorno:** API QA (urbanfix-api-test.onrender.com), Postman. 12/12/2026.

**Precondiciones:** cuentas Ana (Cliente titular) y A1 (Admin). Solicitud PENDING con oferta vigente al técnico c4000002-0000-4000-8000-000000000001. Ejemplo: c9d07eea-3cfc-4d22-a188-1e8dc2a02a05 (PLUMBING, Almagro).

**Pasos para reproducir:**

1. Iniciar sesión como Ana y crear una solicitud con POST /api/solicitudes. Queda PENDING.
2. Con el token de Ana, enviar PATCH /api/solicitudes/{id}/cancelar sin body.
3. Repetir el paso 2 con el token de A1.

**Resultado actual:** 500 /problems/internal-error con traceId, en ambos roles. Un GET posterior muestra la solicitud en PENDING con cancelledAt null.

**Resultado esperado:** 200 con status CANCELLED, cancelledAt y cancelledById (Contrato, bloque 19; D-025 y D-026).

**Alcance:** falló 5 de 5 intentos: Admin con oferta vencida (2), Admin con oferta vigente (1) y Cliente titular (2). No se probaron otros estados.

**Impacto:** no se pudo cancelar ninguna solicitud PENDING probada. Bloqueaba la verificación de los cambios del Admin en el dashboard del Cliente.

**Evidencia:** capturas en el ticket UFS-92.

**Retest (18/12/2026):** 200 como Admin (ADM-003) y como Cliente (FLU-010).

## UFS-94 — Re-ofertar al técnico que rechazó devuelve technician-not-eligible

**Entorno:** API QA, Postman Collection Runner. 19/12/2026. Reproducido en 3 corridas con cuentas nuevas.

**Precondiciones:** Cliente A y Técnico A aprobado y disponible, de categoría ELECTRICITY.

**Pasos para reproducir:**

1. El Cliente A crea una solicitud ELECTRICITY dirigida al Técnico A.
2. El Técnico A envía PATCH /api/solicitudes/:id/rechazar. Devuelve 200 REJECTED.
3. El Cliente A consulta GET /api/tecnicos con category, neighborhoodId y requestId. El Técnico A no aparece.
4. El Cliente A envía POST /api/solicitudes/:id/ofertas con el technicianId del Técnico A.

**Resultado actual:** 409, type /problems/technician-not-eligible, «El técnico seleccionado ya no cumple los requisitos para recibir esta solicitud.»

**Resultado esperado:** 409, type /problems/technician-excluded, «Ese técnico ya rechazó esta solicitud o dejó vencer su oferta. Elegí otro técnico.» (Contrato v2, errores bloque 8; RN-008).

**Evidencia:** capturas en el ticket UFS-94.

## UFS-95 — Segunda oferta con una vigente devuelve offer-not-available

**Entorno:** API QA, Postman Collection Runner. 19/12/2026. Reproducido en 3 corridas con cuentas nuevas.

**Precondiciones:** solicitud PENDING del Cliente A sin oferta vigente, después del rechazo del Técnico A (pasos 1 y 2 de UFS-94). Técnico B aprobado y disponible.

**Pasos para reproducir:**

1. El Cliente A envía POST /api/solicitudes/:id/ofertas con el Técnico B. Devuelve 201, oferta PENDING.
2. Repetir enseguida el mismo POST.

**Resultado actual:** 409, type /problems/offer-not-available, «La oferta ya no está disponible para esta operación.»

**Resultado esperado:** 409, type /problems/active-offer-exists, «La solicitud ya tiene una oferta vigente.» (Contrato v2, errores bloques 8 y 13).

**Evidencia:** capturas en el ticket UFS-95.
