# Caso 5 · Rastreo de envíos «RutaExpress»

## Contexto

«RutaExpress» es una transportadora que mueve 250.000 paquetes diarios entre 40 centros de distribución. Cada paquete se escanea entre 6 y 12 veces en su recorrido (recibido, en bodega, en vehículo, en reparto, entregado, novedad). Las áreas son **Admisión** (registro del envío y cobro del flete), **Operaciones** (escaneos y rutas), **Reparto** (última milla y prueba de entrega), **Novedades** (dirección errada, destinatario ausente, devolución) y **Atención al cliente**.

## Requisitos

1. **R1.** El cliente consulta «¿dónde está mi paquete?» con la lista completa de escaneos, en orden, con fecha, hora y centro.
2. **R2.** Ante un reclamo, Atención al cliente debe poder responder **dónde estaba el paquete en un momento dado** y quién lo tenía.
3. **R3.** Un escaneo nunca se modifica ni se borra; si hubo un error, se registra un escaneo de corrección.
4. **R4.** El tablero de operaciones muestra, por centro de distribución, cuántos paquetes hay en cada estado, actualizado cada minuto.
5. **R5.** Una **devolución** (tras 3 intentos fallidos de entrega) genera un cobro adicional al remitente, reprograma la ruta de regreso y notifica al remitente. Si el cobro falla, el paquete queda retenido en bodega.
6. **R6.** Los escáneres de mano pueden quedar sin señal y enviar varios escaneos atrasados y en desorden cuando recuperan la conexión.

## Preguntas guía

- R1, R2 y R3 describen casi literalmente un patrón. ¿Cuál es el agregado y cuáles son sus eventos?
- ¿Cuántas proyecciones distintas necesitan (cliente, atención, tablero) y qué atraso tolera cada una?
- ¿La devolución de R5 es una saga? ¿Cuál es su pivote? ¿Cómo afecta R6 al orden de los eventos y a la concurrencia?
