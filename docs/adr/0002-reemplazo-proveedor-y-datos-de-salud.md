# ADR-0002: Reemplazo del módulo del proveedor y manejo de datos de salud

**Date**: 2026-11-28
**Status**: accepted
**Deciders**: Andrés Caero (Jefe de Sistemas), Claude

## Context

La clínica usa un sistema clínico web de un proveedor externo que ya tiene triaje. Enfermería lo llena por turno y Sistemas cuenta los registros a mano por turno y responsable. Hubo tres opciones: complementar al proveedor, reemplazar su módulo o hacer un piloto independiente. Este sistema maneja datos de salud de pacientes, que son sensibles.

## Decision

Construir un sistema propio de triaje que **reemplace** el módulo del proveedor, con estas reglas de datos de salud desde la fase 1:
- acceso por rol mínimo;
- bitácora de auditoría de solo escritura (quién, qué, cuándo, turno);
- ningún dato de paciente en logs, URLs ni mensajes de error;
- respaldo diario;
- repositorio privado.

## Alternatives Considered

### Alternative 1: Complementar al proveedor
- **Pros**: sin doble registro ni migración; menos riesgo.
- **Cons**: depende del proveedor para el flujo principal.
- **Why not**: el Jefe de Sistemas decidió reemplazar el módulo.

### Alternative 2: Piloto independiente
- **Pros**: se prueba sin compromiso.
- **Cons**: doble registro durante el piloto.
- **Why not**: la decisión fue ir al reemplazo; el piloto queda como fase de corte controlado (fase 5).

## Consequences

### Positive
- El flujo y los reportes por turno quedan a medida de la clínica.
- El conteo por turno y responsable sale del sistema, sin revisión manual.

### Negative
- Hay que planificar la migración y la capacitación, y convivir con el proveedor durante el corte.
- Responsabilidad propia sobre seguridad, disponibilidad y respaldo de datos clínicos.

### Risks
- **Registro de pacientes duplicado con `ucebol-internacion`**: decidir antes de la fase 1 de ambos si se comparte la base o se integran por API (pregunta abierta en el PRD).
- **Normativa boliviana sobre datos de salud y registros clínicos electrónicos**: TBD, necesita investigación antes de producción.
