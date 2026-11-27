---
name: Entrega de análisis
about: Entrega del equipo para la actividad de patrones de datos distribuidos
title: "Caso N – Equipo X"
labels: entrega
assignees: ''
---

**Caso:** <!-- 1 a 6 y nombre -->
**Integrantes (usuarios de GitHub):** <!-- @usuario1 @usuario2 @usuario3 -->

## A. Database per Service

| Servicio | Datos que posee | Quién más los necesita y cómo (API o eventos) |
|---|---|---|
| | | |

## B. Saga

**Operación:** 

| Paso | Servicio | Transacción local | Compensación | Tipo |
|---|---|---|---|---|
| T1 | | | | |
| T2 | | | | |
| T3 | | | | |

- **Pivote y por qué:** 
- **Orquestada o coreografiada y por qué:** 
- **Estado intermedio que ve el usuario:** 

## C. CQRS

| Consulta | Por qué no sirve el modelo de escritura | Proyección | Eventos | Atraso tolerable |
|---|---|---|---|---|
| | | | | |

## D. Event Sourcing

- **Agregado candidato:** 
- **¿Aplica? Justificación:** 

| Evento | Datos | Regla validada antes de emitirlo |
|---|---|---|
| | | |

- **Consulta temporal que habilita:** 
- **Costo aceptado:** 

## E. Tabla de decisión

| Patrón | ¿Aplica? | Dónde | Atributo de calidad que gana | Costo que acepta |
|---|---|---|---|---|
| Database per Service | | | | |
| Saga | | | | |
| CQRS | | | | |
| Event Sourcing | | | | |

**Riesgo principal del diseño:** 
