# Caso 3 · Farmacia en línea con domicilio

## Contexto

Una cadena de 120 farmacias vende en línea con entrega a domicilio en menos de 2 horas. Las áreas son **Catálogo** (productos, precios, medicamentos que requieren fórmula), **Pedidos**, **Inventario** (stock por farmacia), **Pagos** (proveedor externo de tarjetas y PSE), **Domicilios** (asignación de repartidor) y **Facturación electrónica** (envío a la DIAN).

En temporada de gripa y en los días sin IVA, el proveedor de pagos se degrada: responde lento o rechaza transacciones por intermitencia.

## Requisitos

1. **R1.** Un pedido se surte desde **una sola farmacia**: la más cercana que tenga stock de todos los productos.
2. **R2.** Los medicamentos con fórmula requieren que un químico farmacéutico apruebe la fórmula cargada por el cliente **antes de cobrar**. La aprobación puede tardar hasta 15 minutos.
3. **R3.** Si el pago se rechaza, el pedido se cancela y el stock vuelve a estar disponible para otros clientes.
4. **R4.** Después del pago se asigna un repartidor; si no hay repartidores en 20 minutos, el pedido se pasa a otra farmacia cercana.
5. **R5.** La factura electrónica debe emitirse a la DIAN en las 48 horas siguientes al pago.
6. **R6.** La pantalla «Mis pedidos» muestra el estado de cada pedido (en revisión, pagado, en camino, entregado) y el tablero de cada farmacia muestra los pedidos por despachar. Hay unas 40 consultas de estado por cada pedido creado.
7. **R7.** No se exige reconstruir estados pasados de los pedidos más allá de la factura.

## Preguntas guía

- ¿Dónde ubican la aprobación de la fórmula (R2) dentro de la saga y por qué antes del cobro?
- ¿Cuál es el pivote? ¿Qué pasos son reintentables después de él (R4, R5)?
- ¿Qué proyecciones necesitan «Mis pedidos» y el tablero de la farmacia, y qué eventos las alimentan?
