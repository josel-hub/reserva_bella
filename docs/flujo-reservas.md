# Disponibilidad, reserva y pago

## Consistencia
Disponibilidad en pantalla es orientativa; el servidor decide atómicamente bajo concurrencia. Una sala no admite reservas o bloqueos incompatibles. Usar intervalos semiabiertos `[inicio, fin)` para permitir reservas consecutivas.

## Flujo propuesto
1. Cliente elige centro, sala y periodo; consulta disponibilidad y precio estimado.
2. Function valida identidad, periodo, zona horaria, duración, horario, estado, bloqueos y reservas; devuelve cotización con vencimiento.
3. Al confirmar, Function recalcula y vuelve a comprobar. Transacción adquiere exclusividad temporal y crea retención idempotente.
4. Function crea operación Stripe enlazada a la reserva con clave de idempotencia; no guarda datos de tarjeta.
5. Webhook firmado se verifica y deduplica; Function actualiza pago y reserva de forma idempotente.
6. Pago confirmado → reserva confirmada. Fallo, vencimiento o cancelación → actualizar estado y liberar exclusividad; reconciliación repara estados huérfanos.
7. El retorno del navegador no declara un pago exitoso.

## Estados candidatos (pendientes de validar)
Reserva: `pending_payment` → `confirmed` → `completed`; terminales posibles: `cancelled`, `expired`, `payment_failed`.
Pago: `requires_action`, `processing`, `succeeded`, `failed`, `cancelled`, `refunded`, `partially_refunded`.
Bloqueo: `active`, `cancelled` o expirado por fecha.

Definir transiciones, captura inmediata/diferida, reintentos, liberación y compensación. El cliente no debe poder saltar estados.

## Prevención de doble reserva
- Function es el único escritor de retenciones y confirmaciones.
- Transacción verifica y escribe documentos deterministas de exclusión (slots o candado por decidir) junto al booking; conflicto aborta toda la operación.
- Expiración lógica por Function; TTL es limpieza eventual, no reloj exacto de negocio.
- Comandos y webhooks idempotentes; guardar IDs de evento procesados.
- Prueba concurrente: dos solicitudes al mismo periodo producen como máximo una retención exitosa.

## Cambios/cancelaciones
Cambio de horario debe comprobar y adquirir el nuevo periodo y liberar el antiguo solo si todo se confirma; definir diferencia de precio. Cancelación depende de ventana, reembolso, coste y actor. Reglas comerciales aún pendientes.
