# 3. Autenticación (Firebase Authentication)

## Qué hace y qué no hace

**Hace:** registrar usuarios, iniciar y cerrar sesión, verificar email, recuperar contraseña y emitir un **ID token** firmado que demuestra quién es el usuario.

**No hace:** decidir permisos de negocio, guardar el perfil completo ni saber a qué centro pertenece alguien. Eso vive en la base de datos y en los *custom claims*.

## Conceptos clave

| Concepto | Qué es |
|----------|--------|
| **UID** | Identificador único e inmutable del usuario. Es la clave que enlaza Auth con la base de datos. |
| **ID token** | JWT firmado por Google que el SDK adjunta a cada petición. Caduca cada hora y se renueva solo. |
| **Custom claims** | Datos extra que **solo el servidor** (Admin SDK) puede poner en el token, por ejemplo `platformAdmin: true`. Máximo 1.000 bytes. |
| **Proveedor** | Método de login: email/contraseña, Google, Apple, teléfono, enlace mágico… |
| **Email verificado** | `email_verified` en el token; útil para exigir verificación antes de reservar. |

## Métodos de acceso recomendados

| Usuario | Métodos | Notas |
|---------|---------|-------|
| Profesional (cliente) | Email/contraseña + Google | Exigir email verificado antes de pagar |
| Personal de centro y administración | Email/contraseña con **MFA** | MFA requiere *Identity Platform* (mejora gratuita dentro de su cuota) |

## Flujo de registro

```text
1. Usuario se registra en la web          → Firebase Auth crea UID
2. Se envía email de verificación
3. Trigger o Function "onUserCreated"     → crea fila User(uid, email) en la base de datos
4. Rol inicial = profesional (sin claims, sin pertenencia a centros)
5. Un administrador puede después darle permisos sobre uno o varios centros
```

Nadie se convierte en administrador al registrarse. Los permisos se conceden siempre después, por un administrador, a través de una Function.

## Flujo de una petición autenticada

```text
Navegador ──(ID token)──► SQL Connect / Firestore / Storage / Function
                              │
                              ├─ verifica firma y caducidad del token
                              ├─ lee auth.uid y auth.token (claims)
                              └─ aplica la regla de autorización
```

El servidor **nunca** confía en un `uid` enviado en el cuerpo de la petición; siempre usa el del token verificado.

## Cambios de permisos y caducidad del token

Los custom claims viajan dentro del token, que se renueva cada hora. Consecuencias:

- Tras dar o quitar un claim, el usuario no lo ve hasta que su token se renueva (o la app fuerza `getIdToken(true)`).
- Para **retirar acceso de inmediato** (despido, abuso): deshabilitar el usuario y revocar sus *refresh tokens* desde la Function de administración.
- Por eso este diseño guarda en claims **solo lo global y poco cambiante** (`platformAdmin`), y los permisos por centro en la base de datos, que se consultan en cada petición (ver doc 4).

## Coste

Login con email/contraseña y redes sociales: nivel gratuito amplio (decenas de miles de usuarios activos mensuales). SMS de verificación por teléfono y MFA por SMS **se cobran por mensaje**. Confírmelo en la página de precios.
