# Reglas de negocio por definir

No asumir políticas que la especificación aún no fija.

## Calendario y disponibilidad
- Zona horaria IANA por centro, horario semanal, festivos y horarios especiales.
- Granularidad, duración mínima/máxima, antelación, preparación/limpieza entre reservas.
- Precio por hora/bloque/día, horario de verano y límites de apertura.
- Significado de Disponible, Mantenimiento, Limpieza y Fuera de servicio; quién y cuándo cambia cada estado.

## Bloqueos
Bloqueos manuales, mantenimiento, limpieza y eventos: intervalo, motivo, estado, autor y auditoría. Definir si intervención externa bloquea sala, equipo o centro y excepciones.

## Empresas e intervenciones
Datos necesarios, contactos, documentos e historial; planificación, bloqueo, coste y aprobación; permisos de proveedor solo si se define identidad y alcance.

## Precio y pago
Moneda, unidad, impuestos, descuentos, depósito, tarifas por sala/centro/periodo, redondeo y snapshot de cotización. Reglas para cambios, penalizaciones, no presentación y reembolsos. Definir cuenta Stripe y si Stripe Connect es necesario para pagar a terceros; captura, métodos, 3DS y expiración de retención.

## Cancelación y cambios
Ventana gratuita, tramos de reembolso, quién cancela, cancelación administrativa, disputa, excepciones, diferencia de precio y registro de consentimiento.

## Configuración e informes
Configuración global o por centro, autoridad, versionado y auditoría. Definir ingresos bruto/neto, impuestos, reembolsos, pagos pendientes, fecha contable, exportación y retención del histórico.
