# Caso 1 · Matrícula universitaria en línea

## Contexto

Una universidad con 18.000 estudiantes abre la matrícula de asignaturas durante tres días por semestre. El sistema actual es un monolito con una sola base de datos y, en las primeras dos horas de cada jornada, colapsa: miles de estudiantes consultan la oferta de cursos al mismo tiempo que otros intentan inscribirse.

La universidad quiere reconstruirlo con servicios separados para las áreas que hoy comparten tablas: **Oferta académica** (asignaturas, grupos, horarios, cupos), **Matrícula** (inscripción de asignaturas por estudiante), **Financiero** (liquidación y orden de pago) y **Bienestar** (carné y seguro estudiantil).

## Requisitos

1. **R1.** Inscribir un grupo descuenta un cupo. Si no hay cupo, la inscripción se rechaza.
2. **R2.** Un estudiante no puede superar 20 créditos ni inscribir dos grupos con cruce de horario.
3. **R3.** Al confirmar la matrícula se genera la liquidación (valor por crédito) y la orden de pago, con 48 horas de plazo para pagar.
4. **R4.** Si la orden no se paga en el plazo, la matrícula se anula y los cupos vuelven a quedar disponibles.
5. **R5.** La pantalla «Oferta de cursos» muestra, por asignatura, cada grupo con su horario, docente y **cupos disponibles en tiempo casi real**. En el pico recibe unas 3.000 consultas por segundo; las inscripciones son unas 80 por segundo.
6. **R6.** Bienestar debe expedir el carné solo a estudiantes con matrícula pagada.
7. **R7.** No hay requisito legal de reconstruir el historial de cambios de una matrícula: basta con su estado final y la fecha de pago.

## Preguntas guía

- ¿Qué operación cruza más servicios y cuál es su pivote? ¿Qué pasa con los cupos si el pago nunca llega (R4)?
- ¿Cuántos segundos de atraso puede tener el número de cupos que ve el estudiante antes de que sea un problema? ¿Qué pasa si ve un cupo que ya no existe?
- ¿Algún agregado de este caso justifica Event Sourcing, o R7 lo descarta?
