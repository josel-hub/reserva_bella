# Fases de desarrollo

Orden deliberado: decisiones estructurales y reglas de reserva primero; las pantallas vienen después.

## 0. Aclarar producto
Acordar país/moneda, calendario/zona, slots, retenciones, cancelaciones, precio/impuestos, permisos por centro y pagos a terceros. Registrar decisiones.

## 1. Infraestructura y seguridad base
Elegir framework/hosting y región; preparar entornos Firebase separados, Emulator Suite, presupuestos, secretos, logging y reglas con pruebas. Definir asignación segura de roles.

## 2. Esquema Firestore y consultas
Validar colecciones, IDs, documentos de exclusión, índices, auditoría, permisos y versionado. Probar Rules e índices en emuladores.

## 3. Reserva y pago (núcleo crítico)
Cuando se autorice implementación: cotización servidor, adquisición atómica, retención, expiración, Stripe, webhook idempotente, reconciliación, cambios/cancelación y pruebas de concurrencia/fallo.

## 4. Catálogo y operación administrativa
Centros, salas, equipamiento, fotos, horarios, estados, bloqueos, empresas/intervenciones y permisos.

## 5. Experiencia de cliente
Registro/login, búsqueda, disponibilidad, checkout, confirmaciones, cambios/cancelaciones e histórico.

## 6. Informes y lanzamiento
Definir métricas/contabilidad, exportación, accesibilidad, observabilidad, backups, recuperación, pruebas de seguridad/carga/privacidad, despliegue y runbooks.

## Criterios de avance
Antes de producción: evidencia de que concurrencia no confirma intervalos incompatibles; webhook firmado e idempotente; reglas denegadas por defecto; comportamiento probado ante pago fallido, expirado y cancelado.
