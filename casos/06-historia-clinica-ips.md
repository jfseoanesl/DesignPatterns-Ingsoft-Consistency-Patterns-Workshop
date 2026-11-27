# Caso 6 · Citas e historia clínica en una IPS

## Contexto

Una IPS (institución prestadora de servicios de salud) con 15 sedes atiende pacientes de varias EPS. Las áreas son **Agenda** (citas por médico, sede y especialidad), **Autorizaciones** (integración con las EPS, que deben autorizar ciertos servicios), **Facturación** (copagos y cobro a las EPS), **Historia clínica** (registros de cada atención) y **Pacientes**.

## Requisitos

1. **R1.** Agendar una cita de especialista exige: reservar el espacio en la agenda, obtener la autorización de la EPS (puede tardar de segundos a 24 horas) y cobrar el copago en línea. Si la EPS niega la autorización, la cita se libera y no se cobra nada.
2. **R2.** Si el paciente no paga el copago en 2 horas, la cita se libera.
3. **R3.** La historia clínica es un documento legal: **ningún registro se borra ni se modifica**. Una corrección se agrega como una nota nueva que referencia la anterior, con el médico que la hizo y la hora.
4. **R4.** Ante una auditoría o un proceso legal, la IPS debe mostrar **qué información tenía el médico disponible en el momento exacto** en que tomó una decisión clínica.
5. **R5.** Los médicos consultan, antes de cada cita, un resumen del paciente (alergias, medicamentos actuales, últimos diagnósticos). La agenda del día de cada médico y la ocupación por sede son las consultas más frecuentes del sistema.
6. **R6.** La ley de protección de datos (Habeas Data) aplica a los datos personales del paciente, pero la ley de historia clínica exige conservar los registros por al menos 15 años.

## Preguntas guía

- ¿Qué servicio tiene una necesidad evidente de Event Sourcing por R3 y R4, y cuál claramente no la tiene (por ejemplo, Agenda)?
- ¿La saga de R1 es orquestada o coreografiada? ¿Dónde queda el pivote si la autorización puede tardar 24 horas?
- ¿Qué proyecciones necesita el médico (R5) y cómo se conjuga R6 con eventos inmutables?
