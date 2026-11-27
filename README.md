# Actividad: análisis de patrones de datos distribuidos

**Curso:** Patrones de Diseño de Software · Unidad 3 (3.3.1 y 3.3.2)
**Duración:** 30 minutos · **Modalidad:** equipos de 3 o 4 estudiantes
**Patrones en foco:** Database per Service + Saga · CQRS · Event Sourcing

> En esta actividad **no se implementa código**. El objetivo es analizar un caso real y decidir **qué patrones aplican, dónde y cómo**, y también **dónde no aplican**. Un patrón aplicado sin necesidad es un error de diseño tan grave como omitirlo cuando hace falta.

---

## Objetivos de aprendizaje

Al terminar, cada equipo será capaz de:

1. Identificar las fronteras de servicio y los datos que posee cada uno (Database per Service).
2. Detectar operaciones de negocio que cruzan servicios y diseñar su Saga: pasos, compensaciones y transacción pivote.
3. Reconocer consultas que justifican un modelo de lectura separado (CQRS) y aceptar su consistencia eventual.
4. Decidir si un agregado amerita Event Sourcing, o justificar por qué no.
5. Argumentar cada decisión con un atributo de calidad y nombrar el costo que se acepta.

## Material de apoyo

- Guía *Patrones arquitectónicos y de sistemas distribuidos*, capítulos 12 (Saga), 15 (CQRS) y 16 (Event Sourcing).
- [`plantilla-analisis.md`](plantilla-analisis.md): estructura obligatoria de la respuesta.
- [`ejemplo-resuelto.md`](ejemplo-resuelto.md): un caso corto resuelto como modelo (léanlo en 2 minutos).

## Casos de estudio

Cada equipo recibe **un caso** (lo asigna el docente). Todos los casos tienen la misma estructura y se responden con la misma plantilla.

| # | Caso | Dominio | Pista de dificultad |
|---|---|---|---|
| 1 | [Matrícula universitaria en línea](casos/01-matricula-universitaria.md) | Educación | Picos de consulta extremos |
| 2 | [Billetera digital «PagaYa»](casos/02-billetera-digital.md) | Finanzas | Regulación y auditoría |
| 3 | [Farmacia en línea con domicilio](casos/03-farmacia-domicilio.md) | Comercio | Proveedor de pagos inestable |
| 4 | [Paquetes turísticos vuelo + hotel + auto](casos/04-agencia-viajes.md) | Turismo | Reservas que expiran |
| 5 | [Rastreo de envíos «RutaExpress»](casos/05-rastreo-envios.md) | Logística | La historia es el producto |
| 6 | [Citas e historia clínica en una IPS](casos/06-historia-clinica-ips.md) | Salud | Datos sensibles y Habeas Data |

## Agenda (30 minutos)

| Minuto | Actividad | Quién |
|---|---|---|
| 0 – 3 | Presentación, asignación de casos y lectura del ejemplo resuelto | Docente |
| 3 – 8 | Lectura individual del caso y subrayado de requisitos clave | Cada estudiante |
| 8 – 22 | Análisis en equipo con la plantilla (secciones A a E) | Equipo |
| 22 – 25 | Publicación de la entrega en GitHub (ver abajo) | Equipo |
| 25 – 30 | Socialización: dos equipos presentan su tabla de decisión (2 min c/u) y cierre | Docente y equipos |

> **Consejo de tiempo:** dediquen unos 3 minutos a cada patrón (A–D) y 2 minutos a la tabla de decisión final (E). Si no alcanzan a todo, prioricen la tabla E: es lo que se socializa.

## Guía rápida de decisión

Úsenla como punto de partida, no como respuesta automática.

```mermaid
flowchart TD
    A[¿La operación de negocio modifica datos<br/>de más de un servicio?] -->|Sí| B[Saga<br/>pasos locales + compensaciones]
    A -->|No| C[Transacción local<br/>no se necesita Saga]
    B --> D{¿Hay pasos que pueden fallar<br/>por reglas de negocio?}
    D -->|Sí| E[Ubicar el pivote lo más tarde posible<br/>y definir compensaciones]
    D -->|No| F[Pasos reintentables]
    G[¿Las pantallas o reportes leen datos<br/>muy distintos a los que se escriben<br/>o con mucho más volumen?] -->|Sí| H[CQRS<br/>proyecciones a la medida]
    G -->|No| I[Un solo modelo basta]
    H --> J{¿El negocio tolera unos segundos<br/>de atraso en esa consulta?}
    J -->|No| K[Leer del lado de escritura<br/>para ese caso puntual]
    L[¿La historia de cambios es un requisito<br/>de negocio, legal o de auditoría?] -->|Sí| M[Event Sourcing<br/>en ese agregado + CQRS]
    L -->|No| N[Guardar estado actual]
```

## Cómo entregar en GitHub

1. Abran un **Issue** en este repositorio con la plantilla **«Entrega de análisis»** (botón *New issue*).
2. Título: `Caso N – Equipo X` (por ejemplo, `Caso 3 – Equipo Ámbar`).
3. Completen el formulario siguiendo [`plantilla-analisis.md`](plantilla-analisis.md). Pueden incluir diagramas en Mermaid: GitHub los dibuja automáticamente.
4. Escriban en el Issue el usuario de GitHub de cada integrante (por ejemplo, `@usuario`) para que todos queden asociados a la entrega.

Alternativa para equipos con más experiencia en Git: hagan *fork*, copien la plantilla en `entregas/caso-N-equipo-X.md` y abran un *Pull Request*.

## Criterios de evaluación

| Criterio | Peso |
|---|---|
| Fronteras de servicio y propiedad de los datos coherentes con el caso | 20 % |
| Saga: pasos, compensaciones, pivote y estilo (orquestada o coreografiada) justificados | 25 % |
| CQRS: consultas, proyecciones y tolerancia a la consistencia eventual | 20 % |
| Event Sourcing: decisión justificada (aplicarlo **o descartarlo**) con eventos bien nombrados | 20 % |
| Tabla de decisión final: atributo de calidad y costo aceptado por cada patrón | 15 % |

## Estructura del repositorio

```text
.
├── README.md                         ← este archivo
├── plantilla-analisis.md             ← estructura de la respuesta
├── ejemplo-resuelto.md               ← modelo de respuesta (caso corto)
├── casos/
│   ├── 01-matricula-universitaria.md
│   ├── 02-billetera-digital.md
│   ├── 03-farmacia-domicilio.md
│   ├── 04-agencia-viajes.md
│   ├── 05-rastreo-envios.md
│   └── 06-historia-clinica-ips.md
└── .github/
    └── ISSUE_TEMPLATE/
        └── entrega-analisis.md       ← plantilla del Issue de entrega
```
