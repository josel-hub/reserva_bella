# 6. Functions, Storage, entornos y operación

## Cloud Functions: el "backend de confianza"

Todo lo que no debe decidir el navegador pasa por una Function. Requieren plan **Blaze**.

| Function | Tipo | Qué hace |
|----------|------|----------|
| `onUserCreated` | Trigger de Auth | Crea el perfil `User` en la base de datos |
| `quoteBooking` | Callable | Calcula precio y disponibilidad en servidor |
| `createBooking` | Callable | Verifica token y reglas, inserta reserva `pending_payment` (la exclusión de solapes la garantiza PostgreSQL) y crea el pago en Stripe |
| `stripeWebhook` | HTTP | Verifica firma, deduplica el evento y confirma o cancela la reserva |
| `cancelBooking` | Callable | Aplica política de cancelación y reembolso |
| `expireHolds` | Programada | Libera reservas `pending_payment` caducadas |
| `grantCenterRole` / `revokeCenterRole` | Callable | Asigna o retira permisos por centro con auditoría |
| `reconcilePayments` | Programada | Repara estados que no cuadran con Stripe |

Recuerde: **Admin SDK omite las reglas de seguridad**. Cada Function debe comprobar por sí misma quién llama y qué puede hacer.

Secretos (clave de Stripe, secreto del webhook): en **Secret Manager** (`defineSecret`), nunca en el código ni en el repositorio.

## Cloud Storage

- Rutas por entidad: `centers/{centerId}/photos/...`, `centers/{centerId}/rooms/{roomId}/photos/...`.
- La base de datos guarda la **ruta** y metadatos, no el binario.
- Limitar tamaño y tipo de archivo en las reglas; considerar redimensionado automático.

## Entornos

| Proyecto Firebase | Uso | Datos |
|-------------------|-----|-------|
| `reserva-belleza-dev` | Desarrollo | Ficticios |
| `reserva-belleza-staging` | Pruebas de aceptación | Ficticios o anonimizados |
| `reserva-belleza-prod` | Producción | Reales |

Cada uno con sus credenciales, su cuenta de Stripe en modo test o live, y sus alertas de presupuesto. Los nombres son ejemplos.

**Región:** elegir una europea (por ejemplo `europe-west1` o `europe-southwest1` Madrid) para latencia y protección de datos (RGPD). Algunas ubicaciones no se pueden cambiar después de crearlas.

## Emulator Suite: desarrollar en local

```bash
npm install -g firebase-tools
firebase login
firebase init          # elegir Auth, SQL Connect (o Firestore), Functions, Storage, Emulators
firebase emulators:start
```

- Emula Auth, SQL Connect (PostgreSQL local), Firestore, Functions y Storage.
- Sin coste ni riesgo para datos reales.
- Permite **tests automáticos de reglas**: "un profesional no ve reservas ajenas", "un staff del Centro Norte no ve el Centro Sur".
- Stripe se prueba con su CLI (`stripe listen`) reenviando webhooks al emulador.

## Primeros pasos prácticos (sin código de producto)

1. Crear cuenta y un proyecto **de desarrollo** en <https://console.firebase.google.com>.
2. Activar Authentication con email/contraseña y crear 3 usuarios de prueba.
3. Probar la **prueba gratuita de SQL Connect** con el boceto de esquema del doc 2.
4. Escribir las consultas `MyBookings` y `CenterBookings` del doc 5 y comprobar en el emulador que cada usuario ve solo lo suyo.
5. Probar la restricción anti-solape: dos inserciones simultáneas sobre la misma sala y hora.
6. Con eso, decidir entre SQL Connect y Firestore y registrar la decisión en `docs/arquitectura.md`.
