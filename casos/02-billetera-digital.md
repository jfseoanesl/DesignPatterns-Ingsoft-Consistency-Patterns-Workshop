# Caso 2 · Billetera digital «PagaYa»

## Contexto

«PagaYa» es una billetera digital vigilada por la Superintendencia Financiera. Sus 2 millones de usuarios recargan saldo desde su banco (por PSE), envían dinero a otros usuarios con su número de celular y pagan en comercios con código QR. Las áreas del negocio son **Cuentas** (saldo y movimientos de cada usuario), **Transferencias** (envíos entre usuarios), **Recargas** (integración con PSE), **Comercios** (pagos con QR y liquidación diaria a cada comercio) y **Prevención de fraude**.

## Requisitos

1. **R1.** El saldo nunca puede ser negativo.
2. **R2.** Una transferencia entre dos usuarios debita al emisor y acredita al receptor; si el receptor no existe o su cuenta está bloqueada, el dinero debe volver al emisor.
3. **R3.** Una recarga por PSE puede tardar hasta 10 minutos en ser confirmada por el banco; mientras tanto el usuario debe ver la recarga «en proceso».
4. **R4.** El regulador exige poder reconstruir **el saldo de cualquier cuenta en cualquier fecha y hora de los últimos 5 años**, y saber qué operación produjo cada cambio.
5. **R5.** La aplicación muestra el extracto mensual con filtros por tipo de movimiento, y Prevención de fraude necesita un tablero con los usuarios que hicieron más de 10 transferencias en la última hora.
6. **R6.** Dos pagos simultáneos desde el mismo celular no pueden gastar dos veces el mismo saldo.
7. **R7.** Un usuario puede pedir la eliminación de sus datos personales (Habeas Data), pero los movimientos financieros deben conservarse.

## Preguntas guía

- ¿Por qué R4 y R6 apuntan directamente a un patrón concreto? ¿Qué eventos tendría la cuenta?
- La transferencia de R2, ¿necesita una saga si emisor y receptor están en el mismo servicio? ¿Y la recarga de R3?
- ¿Cómo conciliar R4 con R7 si los eventos son inmutables? (Pista: capítulo 16, *crypto-shredding*).
