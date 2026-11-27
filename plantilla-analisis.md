# Plantilla de análisis

> Copien esta estructura en su entrega. Respuestas cortas y concretas: tablas y listas, no párrafos largos.
> Toda decisión debe responder **por qué** (atributo de calidad) y **a qué costo**.

**Caso:** N – nombre del caso
**Equipo:** nombre · integrantes

---

## A. Database per Service: fronteras y propiedad de los datos

Identifiquen entre 3 y 6 servicios. Cada dato tiene **un solo dueño**.

| Servicio | Datos que posee (su base) | Otros servicios que necesitan esos datos y cómo los obtienen (API o eventos) |
|---|---|---|
| | | |

Pregunta de control: ¿algún servicio necesita leer la base de otro? Si la respuesta es sí, corrijan las fronteras o expliquen cómo obtiene el dato.

## B. Saga: la operación que cruza servicios

1. **Operación de negocio** que modifica datos de varios servicios: …
2. **Pasos** en orden, con su compensación:

| Paso | Servicio | Transacción local | Compensación | Tipo (compensable / pivote / reintentable) |
|---|---|---|---|---|
| T1 | | | | |
| T2 | | | | |
| T3 | | | | |

3. **Pivote:** ¿cuál es y por qué está en esa posición?
4. **Estilo:** ¿orquestada o coreografiada? Justifiquen en una frase.
5. **Estados intermedios visibles** (bloqueo semántico): ¿qué ve el usuario mientras la saga está en curso?

*Opcional:* un diagrama de secuencia en Mermaid del camino de fallo.

## C. CQRS: consultas que justifican un modelo de lectura

| Consulta o pantalla | ¿Por qué no sirve el modelo de escritura? | Proyección (tabla o vista de lectura) | Eventos que la alimentan | Atraso tolerable |
|---|---|---|---|---|
| | | | | |

Si deciden **no** usar CQRS en alguna parte, díganlo y expliquen por qué.

## D. Event Sourcing: ¿qué agregado lo amerita?

- **Agregado candidato:** …
- **¿Aplica?** Sí / No. **Justificación** (auditoría, consultas temporales, requisito legal, etc.): …
- Si aplica, **eventos** (nombre en pasado, verbo del negocio, datos del hecho):

| Evento | Datos | Qué regla se valida **antes** de emitirlo |
|---|---|---|
| | | |

- **Consulta temporal** que el negocio podrá responder gracias a los eventos: …
- **Costo aceptado** (versionado de eventos, datos personales, curva de aprendizaje): …

## E. Tabla de decisión final (la que se socializa)

| Patrón | ¿Aplica? | Dónde (servicio u operación) | Atributo de calidad que gana | Costo que acepta |
|---|---|---|---|---|
| Database per Service | | | | |
| Saga | | | | |
| CQRS | | | | |
| Event Sourcing | | | | |

**Riesgo principal del diseño** (una frase): …
