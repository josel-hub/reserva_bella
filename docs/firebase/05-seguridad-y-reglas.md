# 5. Seguridad y reglas de autorización

Cada servicio tiene su propio mecanismo para aplicar los permisos del doc 4. Los ejemplos son **orientativos**: valídelos contra la referencia oficial y pruébelos en Emulator Suite antes de usarlos.

| Servicio | Mecanismo | Nota |
|----------|-----------|------|
| SQL Connect | Directivas `@auth`, `@check`, `@redact` en cada consulta/mutación | Sin `@auth`, la operación es `NO_ACCESS` (denegada) |
| Firestore | Security Rules (`firestore.rules`) | Denegar todo por defecto |
| Storage | Storage Security Rules (`storage.rules`) | Puede leer claims; consulta Firestore, no PostgreSQL |
| Functions | Código propio que verifica el token | Admin SDK **omite** todas las reglas: valide usted |

## SQL Connect: cómo se autoriza

En SQL Connect el cliente **no lanza SQL libre**: solo puede ejecutar las consultas y mutaciones que usted ha escrito y desplegado. Cada una declara quién puede ejecutarla.

### Niveles de `@auth`

| Nivel | Significado |
|-------|-------------|
| `PUBLIC` | Cualquiera, incluso sin login (catálogo) |
| `USER_ANON` | Usuario autenticado, incluido anónimo |
| `USER` | Usuario autenticado no anónimo |
| `USER_EMAIL_VERIFIED` | Autenticado y con email verificado |
| `NO_ACCESS` | Solo desde servidor (Admin SDK) |
| `expr: "..."` | Expresión CEL, p. ej. con claims: `auth.token.platformAdmin == true` |

### Ejemplos (boceto)

```graphql
# Catálogo público
query ListCenters @auth(level: PUBLIC) {
  centers(where: { status: { eq: "active" } }) { id name timezone }
}

# Profesional: solo sus reservas (el filtro usa el UID del token, no un parámetro)
query MyBookings @auth(level: USER) {
  bookings(where: { customerId: { eq_expr: "auth.uid" } }, orderBy: { startAt: DESC }) {
    id startAt endAt status room { name center { name } }
  }
}

# Admin de plataforma: todo
query AllBookings @auth(expr: "auth.token.platformAdmin == true") {
  bookings { id status startAt room { center { name } } }
}

# Staff/admin de centro: comprueba la pertenencia ANTES de devolver datos
query CenterBookings($centerId: UUID!) @auth(level: USER) {
  centerMember(key: { userId_expr: "auth.uid", centerId: $centerId })
    @check(expr: "this != null", message: "Sin acceso a este centro")
    @redact { role }
  bookings(where: { room: { centerId: { eq: $centerId } } }) {
    id startAt endAt status customer { displayName }
  }
}

# Operaciones sensibles: nunca expuestas al cliente
mutation ConfirmBooking($id: UUID!) @auth(level: NO_ACCESS) {
  booking_update(id: $id, data: { status: "confirmed" })
}
```

Puntos clave:

- **Filtre por `auth.uid` dentro de la consulta**, nunca aceptando el UID como parámetro.
- `@check` aborta la operación si la condición falla; `@redact` oculta el resultado auxiliar al cliente.
- Las mutaciones con varios pasos y `@check` deben ir dentro de `@transaction`.
- Confirmar reservas, registrar pagos y asignar roles: `NO_ACCESS` y se ejecutan desde Functions.

## Firestore: reglas equivalentes (si se elige Firestore)

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    function signedIn()      { return request.auth != null; }
    function isPlatformAdmin(){ return signedIn() && request.auth.token.platformAdmin == true; }
    function isMember(centerId) {
      return signedIn() &&
        exists(/databases/$(db)/documents/centers/$(centerId)/members/$(request.auth.uid));
    }

    match /centers/{centerId} {
      allow read: if resource.data.status == 'active' || isPlatformAdmin() || isMember(centerId);
      allow write: if isPlatformAdmin();
      match /rooms/{roomId} {
        allow read: if true;
        allow write: if isPlatformAdmin(); // admin de centro: vía Function o regla con rol
      }
      match /members/{uid} {
        allow read: if isPlatformAdmin() || request.auth.uid == uid;
        allow write: if false;             // solo Functions
      }
    }

    match /bookings/{bookingId} {
      allow read: if signedIn() && (
        resource.data.customerId == request.auth.uid ||
        isMember(resource.data.centerId) || isPlatformAdmin());
      allow write: if false;               // solo Functions
    }

    match /payments/{id} { allow read: if isPlatformAdmin(); allow write: if false; }
    match /{document=**} { allow read, write: if false; } // denegar por defecto
  }
}
```

Cada `exists()`/`get()` dentro de una regla cuenta como una lectura facturable.

## Storage: fotos de centros y salas

```js
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /centers/{centerId}/{allPaths=**} {
      allow read: if true;  // fotos públicas del catálogo
      allow write: if request.auth != null
                   && request.auth.token.platformAdmin == true
                   && request.resource.size < 5 * 1024 * 1024
                   && request.resource.contentType.matches('image/.*');
    }
    match /{allPaths=**} { allow read, write: if false; }
  }
}
```

Si se usa SQL Connect, las reglas de Storage **no pueden consultar PostgreSQL**. Para que un admin de centro suba fotos solo a sus centros: o bien la subida pasa por una Function (URL firmada), o bien se añade un claim limitado con sus centros.

## Lista de comprobación de seguridad

- [ ] Toda operación tiene `@auth` o regla explícita; nada abierto "temporalmente".
- [ ] Ningún permiso depende de un campo que el usuario puede escribir.
- [ ] Reservas confirmadas, pagos y roles solo los escribe el servidor.
- [ ] Las Functions verifican token, rol y centro antes de usar Admin SDK.
- [ ] Webhook de Stripe con firma verificada y eventos deduplicados.
- [ ] App Check activado en producción.
- [ ] Pruebas automáticas de reglas en emulador: un caso permitido y uno denegado por rol.
- [ ] Auditoría de cambios administrativos (quién, qué, cuándo).
