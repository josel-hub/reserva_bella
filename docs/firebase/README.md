# Guía Firebase del proyecto

Documentación de estudio y diseño del backend Firebase para la plataforma de reserva de salas. Explica **qué servicio hace qué**, **cuánto cuesta**, **cómo se autentica un usuario** y **cómo se decide qué puede ver o hacer en cada centro**.

> **Estado:** documento de aprendizaje y propuesta. No hay proyecto Firebase creado ni decisiones de producción cerradas. Precios consultados el 2026-12-02; confírmelos en las páginas oficiales antes de decidir.

## Orden de lectura recomendado

| # | Documento | Pregunta que responde |
|---|-----------|----------------------|
| 1 | [Servicios, planes y costes](01-servicios-y-planes.md) | ¿Qué piezas tiene Firebase y cuánto cuestan? |
| 2 | [Base de datos: Firestore vs SQL Connect](02-base-de-datos.md) | ¿Uso la base de datos relacional? ¿Es gratis? |
| 3 | [Autenticación](03-autenticacion.md) | ¿Cómo se registra e identifica un usuario? |
| 4 | [Roles y permisos por centro](04-roles-y-permisos.md) | ¿Qué ve y hace cada usuario, y en qué centros? |
| 5 | [Reglas de seguridad y autorización](05-seguridad-y-reglas.md) | ¿Dónde se aplica realmente cada permiso? |
| 6 | [Functions, Storage, entornos y operación](06-functions-storage-entornos.md) | ¿Cómo encajan pagos, fotos, entornos y pruebas? |

## Mapa general

```text
                         ┌───────────────────────────────┐
  Navegador (web app) ──►│ Firebase Authentication       │  ¿Quién eres? → UID + token (ID token)
        │                └───────────────────────────────┘
        │  token
        ├──────────────► SQL Connect (PostgreSQL)  o  Firestore   ← datos de negocio
        │                 (autoriza con @auth / Security Rules)
        ├──────────────► Cloud Storage (fotos)       ← Storage Security Rules
        └──────────────► Cloud Functions             ← operaciones sensibles (reservar, pagar, roles)
                                 ▲
  Stripe ── webhook firmado ─────┘
```

## Tres ideas que conviene fijar desde el principio

1. **Autenticar ≠ autorizar.** Firebase Auth solo dice *quién* es el usuario. *Qué puede hacer* lo decide su rol y su pertenencia a centros, comprobados en el servidor.
2. **El cliente nunca es fuente de autoridad.** Un campo `role` que el usuario pueda editar no concede nada. Los permisos se asignan por un canal de confianza (Functions con Admin SDK).
3. **Denegar por defecto.** Toda operación está prohibida salvo que una regla la permita explícitamente.

## Fuentes oficiales

- Precios: <https://firebase.google.com/pricing>
- SQL Connect: <https://firebase.google.com/docs/sql-connect>
- Precios SQL Connect: <https://firebase.google.com/docs/sql-connect/pricing>
- Autorización SQL Connect: <https://firebase.google.com/docs/sql-connect/authorization-and-security>
- Authentication: <https://firebase.google.com/docs/auth>
- Custom claims: <https://firebase.google.com/docs/auth/admin/custom-claims>
- Firestore Security Rules: <https://firebase.google.com/docs/firestore/security/get-started>
- Emulator Suite: <https://firebase.google.com/docs/emulator-suite>
