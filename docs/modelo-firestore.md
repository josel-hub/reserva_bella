# Modelo inicial de Firestore

Diseño inicial que debe validarse contra consultas e invariantes. Firestore no es relacional: duplicar campos pequeños de lectura puede ser útil si se define la fuente canónica y cómo se actualiza.

```text
users/{uid}
centers/{centerId}
centers/{centerId}/rooms/{roomId}
resources/{resourceId}
centers/{centerId}/rooms/{roomId}/resourceLinks/{resourceId}
bookings/{bookingId}
roomSlots/{slotId}                 # si se elige exclusión por slots
roomBlocks/{blockId}
payments/{paymentId}
companies/{companyId}
interventions/{interventionId}
settings/{settingId}
```

## Campos orientativos
- `users`: email, nombre, teléfono, role descriptivo, status y marcas de tiempo.
- `centers`: name, address, phone, email, timezone, openingHours, description, photoPaths, status.
- `rooms`: name, number, description, photoPaths, capacity, dimensions, status y política/tarifa.
- `resources`: nombre, categoría, estado y atributos; vínculo sala incluye cantidad/estado.
- `bookings`: customerId, centerId, roomId, startAt, endAt, timezone, status, snapshot de cotización, paymentStatus, holdExpiresAt, idempotencyKey y timestamps.
- `roomBlocks`: sala/centro, intervalo, motivo, origen, autor y estado.
- `payments`: bookingId, proveedor, intentId, amountMinor, currency, status, eventos y timestamps; nunca PAN/CVC.
- `companies` e `interventions`: empresa/contacto mínimo; intervención con sala opcional, intervalo, estado y bloqueo asociado.
- `settings`: configuración global o por centro versionada; no guardar secretos.

## Consultas e índices
Planificar índices compuestos para salas activas por centro, reservas propias por fecha/estado, reservas y bloqueos por sala/rango, y panel administrativo por estado/fecha. Una consulta que encuentra candidatos no garantiza exclusividad temporal.

## Exclusión de intervalos: decisión crítica pendiente
Firestore no tiene una constraint relacional de exclusión de rangos. Dos intervalos solapados pueden tener IDs distintos. Alternativas:
1. **Slots discretos:** transacción reclama documentos deterministas por sala e instante. Requiere granularidad/duración definidas y comprobar límites de transacción.
2. **Candado por sala/día:** serializa las operaciones de un periodo; medir contención y cobertura.
3. **SQL/PostgreSQL:** evaluar si se necesitan intervalos arbitrarios, volumen alto o una garantía de exclusión más natural; Firebase Auth podría seguir siendo identidad.

La consulta de disponibilidad solo mejora UX. La Function debe adquirir exclusividad atómicamente y probar concurrencia.

## Acceso (borrador)
Cliente lee/edita su perfil con campos permitidos, catálogo público y reservas propias; no escribe reservas confirmadas ni pagos. Admin usa claims/permisos verificados y puede limitarse por centro. Operaciones sensibles solo por Functions con validación explícita. Denegar por defecto y probar Rules en Emulator Suite.
