# Ejemplo resuelto: librería en línea (modelo de respuesta)

> Caso corto, basado en los capítulos 12, 15 y 16 de la guía. Úsenlo como referencia del nivel de detalle esperado, no como respuesta para copiar.

**Contexto.** Una librería vende en línea. Un pedido reserva libros del inventario y se cobra con tarjeta. La página principal muestra «los 10 más vendidos» y recibe 50 veces más visitas que compras. No hay requisitos legales de auditoría más allá de la facturación.

## A. Database per Service

| Servicio | Datos que posee | Quién más los necesita y cómo |
|---|---|---|
| Pedidos | pedidos, líneas, estado | Catálogo (ventas) por el evento `PedidoConfirmado` |
| Inventario | stock por SKU, reservas | Pedidos por comando `ReservarStock` |
| Pagos | cobros, cupos | Pedidos por comando `CobrarPago` |
| Catálogo | productos, precios | Pedidos lee el precio por API al crear el pedido |

## B. Saga «CrearPedido» (orquestada)

| Paso | Servicio | Transacción local | Compensación | Tipo |
|---|---|---|---|---|
| T1 | Pedidos | crear pedido PENDIENTE | cancelar pedido | compensable |
| T2 | Inventario | reservar stock | liberar stock | compensable |
| T3 | Pagos | cobrar | — | **pivote** |
| T4 | Pedidos | confirmar pedido | — | reintentable |

- **Pivote al final:** devolver una reserva es barato; devolver un cobro no.
- **Orquestada:** hay compensaciones y cuatro pasos; el flujo debe ser auditable en un solo lugar.
- **Bloqueo semántico:** el usuario ve «Pedido en proceso» mientras el estado es PENDIENTE.

```mermaid
sequenceDiagram
    participant O as Orquestador
    participant P as Pedidos
    participant I as Inventario
    participant G as Pagos
    O->>P: T1 crear pedido (PENDIENTE)
    O->>I: T2 reservar stock
    O->>G: T3 cobrar
    G-->>O: pago rechazado
    O->>I: C2 liberar stock
    O->>P: C1 cancelar pedido
```

## C. CQRS

| Consulta | Por qué no sirve el modelo de escritura | Proyección | Eventos | Atraso tolerable |
|---|---|---|---|---|
| Top 10 más vendidos | Sumar miles de ventas en cada visita compite con las compras | `vista_mas_vendidos(sku, nombre, unidades)` | `PedidoConfirmado` | Minutos |

## D. Event Sourcing

- **No aplica.** Ningún requisito pide reconstruir estados pasados de un pedido; la facturación ya guarda lo necesario. Aplicarlo agregaría versionado de eventos y proyecciones sin beneficio.

## E. Tabla de decisión

| Patrón | ¿Aplica? | Dónde | Atributo que gana | Costo que acepta |
|---|---|---|---|---|
| Database per Service | Sí | 4 servicios | Autonomía de despliegue | Consultas entre servicios por API o eventos |
| Saga | Sí | CrearPedido | Consistencia sin 2PC | Estados intermedios visibles |
| CQRS | Sí | Top 10 | Rendimiento de lectura | Ranking atrasado unos minutos |
| Event Sourcing | No | — | — | — |

**Riesgo principal:** si el proveedor de pagos falla mucho, muchos pedidos quedan PENDIENTES; se necesita un tiempo máximo de saga.
