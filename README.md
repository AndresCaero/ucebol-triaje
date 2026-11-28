# Triaje · Emergencias y consulta externa · Clínica UCEBOL

Sistema de triaje de la Clínica UCEBOL que reemplaza el módulo del proveedor: llegada, signos vitales, prioridad de 5 niveles con escala configurable, cola de emergencias con tiempos objetivo, destino del paciente (incluido el pase a internación) y triaje de consulta externa.

**Estado:** archivado (solo lectura). Se cerró en la etapa de plan: tiene el PRD y las decisiones de arquitectura, pero no tiene código.

## Documentos

- Requisitos del producto (PRD, formato ECC): [`.claude/PRPs/prds/ucebol-triaje.prd.md`](.claude/PRPs/prds/ucebol-triaje.prd.md)
- Decisiones de arquitectura: [`docs/adr/`](docs/adr/README.md)
- Guía para trabajar con Claude Code + ECC: [`CLAUDE.md`](CLAUDE.md)

## Fases

1. Base, pacientes y seguridad
2. Registro de triaje
3. Cola de emergencias (en paralelo con 4)
4. Consulta externa
5. Reportes y piloto

## Stack

Next.js 16 · Prisma 7 + Neon · Better Auth · Tailwind CSS 4 · Vercel. Ver [ADR-0001](docs/adr/0001-stack-base.md).
