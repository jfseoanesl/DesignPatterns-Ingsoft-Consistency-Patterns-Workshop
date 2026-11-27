# Caso 4 · Paquetes turísticos vuelo + hotel + auto

## Contexto

Una agencia de viajes en línea vende paquetes que combinan **vuelo**, **hotel** y **alquiler de auto**. Cada uno lo provee un sistema externo distinto (aerolíneas, cadenas hoteleras, arrendadoras), con el que la agencia se integra mediante sus propios servicios: **Vuelos**, **Hoteles**, **Autos**, **Paquetes** (arma y vende el paquete) y **Pagos**.

## Requisitos

1. **R1.** Un paquete se vende completo o no se vende: el cliente no acepta un vuelo sin hotel.
2. **R2.** Las aerolíneas permiten **bloquear** una silla durante 15 minutos sin costo; los hoteles, una habitación durante 30 minutos; las arrendadoras confirman de inmediato pero cobran una penalidad de 20 USD si se cancela.
3. **R3.** El cobro al cliente se hace una sola vez, por el valor total del paquete.
4. **R4.** Si algún proveedor no confirma, se liberan los bloqueos ya hechos y no se cobra nada.
5. **R5.** El buscador muestra combinaciones de vuelos, hoteles y autos con precio total para fechas y destino, y recibe unas 500 búsquedas por cada paquete vendido. Los precios de los proveedores cambian varias veces al día.
6. **R6.** El cliente ve en «Mis viajes» el estado de su reserva y los códigos de confirmación de cada proveedor.
7. **R7.** El área legal solo exige conservar la factura y los códigos de confirmación.

## Preguntas guía

- ¿En qué orden harían los bloqueos y confirmaciones para minimizar costos (R2)? ¿Dónde queda el pivote?
- ¿Qué compensación corresponde a cada paso? ¿Qué pasa si el bloqueo expira mientras la saga sigue en curso?
- ¿El buscador (R5) es un buen candidato a CQRS? ¿Qué atraso de precios es aceptable y cómo se protege al cliente de un precio desactualizado al momento de pagar?
