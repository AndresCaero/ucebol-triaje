# Triaje · Emergencias y consulta externa · Clínica UCEBOL

## Planteamiento del problema

Enfermería hace triaje en emergencias y en consulta externa (signos vitales antes de la consulta de especialidad) en el módulo de un proveedor externo. La clínica decidió reemplazarlo. En emergencias, lo que importa es atender primero al más grave y que nadie espere más de lo seguro para su prioridad. Sin una cola por prioridad con tiempos a la vista, eso depende de la memoria del turno.

## Evidencia

- Decisión del Jefe de Sistemas (2026-11-28): reemplazar los módulos de triaje e internación del proveedor.
- Hoy el triaje se registra por turno y responsable:
  - emergencias: 08:00–14:00, 14:00–20:00 y 20:00–08:00;
  - consulta externa: 08:00–18:00.
- El conteo por turno se arma a mano en una revisión diaria.
- Escala de triaje que usa la clínica, volumen diario y tiempos de espera actuales: **supuesto, validar con la dirección médica en la fase 1**.

## Solución propuesta

Un sistema web de triaje con:
- registro rápido de llegada;
- signos vitales: presión arterial, frecuencia cardíaca, frecuencia respiratoria, temperatura, saturación, glucemia, peso, talla y dolor de 0 a 10;
- clasificación de prioridad en 5 niveles con color, con la escala que defina la dirección médica;
- cola de espera ordenada por prioridad y tiempo, con alertas cuando se supera el tiempo objetivo;
- reevaluación y destino del paciente (consulta, alta, observación o internación, que pasa a `ucebol-internacion`).

Consulta externa usa el mismo registro de signos vitales, sin la cola de emergencias.

## Hipótesis clave

Creemos que una cola de emergencias ordenada por prioridad, con tiempo objetivo visible, reducirá las esperas que superan lo seguro para cada nivel.
Sabremos que acertamos cuando más del 90% de los pacientes de prioridad alta sea atendido dentro de su tiempo objetivo.

## Lo que NO construimos

- Historia clínica, atención médica completa, recetas ni facturación: siguen en el sistema del proveedor por ahora.
- Diagnóstico automático o sugerencia clínica: la prioridad la decide enfermería con la escala; el sistema solo ayuda a aplicarla.
- Pantalla pública con nombres de pacientes: la sala de espera muestra solo códigos.

## Métricas de éxito

| Métrica | Meta | Cómo se mide |
|---|---|---|
| Pacientes de prioridad alta atendidos dentro de su tiempo objetivo | > 90% | Reporte de tiempos |
| Tiempo para registrar un triaje | < 2 minutos | Bitácora |
| Conteos manuales por turno | 0 | Reporte por turno y responsable |

## Preguntas abiertas

- [ ] ¿Qué escala de triaje adopta la clínica (Manchester, ESI, canadiense u otra) y con qué tiempos objetivo? Lo decide la dirección médica.
- [ ] Registro único de pacientes compartido con `ucebol-internacion`: ¿base compartida o API? Decidirlo antes de la fase 1.
- [ ] Normativa boliviana sobre datos de salud: TBD, necesita investigación.
- [ ] ¿Se registra a la persona en triaje o en caja/admisión primero?
- [ ] ¿Hay monitores para mostrar la cola en el puesto de enfermería o en la sala de espera?

---

## Usuarios y contexto

**Usuario principal**
- **Quién**: enfermería de emergencias, en su turno.
- **Comportamiento actual**: registra el triaje en el módulo del proveedor.
- **Detonante**: llega un paciente a emergencias.
- **Estado de éxito**: clasifica en menos de 2 minutos y ve la cola ordenada.

**Usuarios secundarios**
- Enfermería de consulta externa: signos vitales antes de la consulta.
- Médico de guardia: toma al siguiente paciente de la cola.
- Jefatura / Sistemas: tiempos, reportes por turno y responsable.

**Trabajo por hacer**
Cuando llega un paciente a emergencias, quiero registrar sus signos y su prioridad en segundos, para que el más grave sea atendido primero y nadie quede olvidado en la sala.

**No usuarios**
Pacientes (solo ven su código en la pantalla de espera, si se implementa).

---

## Detalle de la solución

### Capacidades (MoSCoW)

| Prioridad | Capacidad | Justificación |
|---|---|---|
| Must | Registro de llegada y búsqueda de paciente (por CI o nombre) | Inicio del triaje |
| Must | Signos vitales con rangos de alerta por valor | Seguridad |
| Must | Prioridad de 5 niveles con color y tiempo objetivo configurables | La escala la define la clínica |
| Must | Cola de emergencias por prioridad y tiempo, con alerta de tiempo vencido | Núcleo del valor |
| Must | Destino: consulta, observación, alta o internación (pase a internación) | Cierre del triaje |
| Must | Roles, auditoría y registro firmado por usuario y turno | Datos de salud |
| Should | Signos vitales de consulta externa por especialidad | Reemplaza el triaje de consulta externa |
| Should | Reevaluación en espera | Cambios de estado |
| Should | Reporte por turno y responsable, tiempos por prioridad (Excel/PDF) | Control |
| Could | Pantalla de sala con códigos y prioridad | Comunicación |
| Won't | Diagnóstico automático | Riesgo clínico |

### Alcance del MVP

Llegada, signos vitales, prioridad con escala configurable, cola de emergencias con alertas, destino, roles y auditoría.

### Flujo de usuario

Llega el paciente → se busca o crea por CI → se registran sus signos → se elige la prioridad (el sistema sugiere según los signos fuera de rango) → entra a la cola → el médico lo llama → se registra el destino.

---

## Enfoque técnico

**Factibilidad**: MEDIA. La cola y el registro son directos; la escala clínica y la seguridad de los datos requieren validación médica y controles.

**Notas de arquitectura**
- Escala de triaje como configuración (niveles, colores, tiempos objetivo), no código fijo, hasta que la dirección médica la defina.
- Cola ordenada por prioridad y luego por hora de llegada; el tiempo vencido se calcula en el servidor.
- Datos de salud: mismas reglas que `ucebol-internacion` (ADR-0002).

**Riesgos técnicos**

| Riesgo | Probabilidad | Mitigación |
|---|---|---|
| Escala no definida | A | Configurable; arrancar con borrador y validar con la dirección médica |
| Paciente duplicado | A | Búsqueda por CI obligatoria y registro único compartido |
| Caída del sistema en emergencias | M | Formulario en papel de respaldo y procedimiento de carga posterior |

---

## Fases de implementación

| # | Fase | Descripción | Estado | Paralelo | Depende | Plan PRP |
|---|---|---|---|---|---|---|
| 1 | Base, pacientes y seguridad | Stack, registro de pacientes (decisión compartida), roles, auditoría | pending | - | - | - |
| 2 | Registro de triaje | Llegada, signos vitales, prioridad configurable | pending | - | 1 | - |
| 3 | Cola de emergencias | Orden por prioridad, alertas, llamado y destino | pending | con 4 | 2 | - |
| 4 | Consulta externa | Signos vitales por especialidad | pending | con 3 | 2 | - |
| 5 | Reportes y piloto | Reportes por turno, tiempos, prueba en un turno | pending | - | 3, 4 | - |

### Detalle de fases

**Fase 1: Base, pacientes y seguridad**: igual que en internación. Éxito: auditoría y roles probados.

**Fase 2: Registro de triaje**: formulario rápido de signos y prioridad. Éxito: un triaje completo en menos de 2 minutos.

**Fase 3: Cola de emergencias**: cola en vivo. Éxito: un paciente de prioridad alta queda arriba de la cola y avisa al vencer su tiempo.

**Fase 4: Consulta externa**: signos vitales previos a la consulta. Éxito: el registro aparece listo para el médico de la especialidad.

**Fase 5: Reportes y piloto**: control y uso real. Éxito: un turno completo trabaja solo en el sistema nuevo.

### Notas de paralelismo

Las fases 3 y 4 usan el registro de la fase 2 pero tocan pantallas distintas, así que pueden ir en paralelo.

---

## Registro de decisiones

| Decisión | Elección | Alternativas | Justificación |
|---|---|---|---|
| Relación con el proveedor | Reemplazar su módulo de triaje | Complementar; piloto | Decisión del Jefe de Sistemas (2026-11-28) |
| Escala de triaje | Configurable | Una escala fija en código | La define la dirección médica |
| Repositorio | Privado | Público | Datos de salud |
