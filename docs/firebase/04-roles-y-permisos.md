# 4. Roles y permisos por centro

## Modelo propuesto: rol global + pertenencia a centros

Un usuario tiene **como mucho un rol global** y **cero o más pertenencias a centros**, cada una con su rol en ese centro.

```text
Usuario ana@…   platformAdmin = true                    → todo, en todos los centros
Usuario luis@…  miembro de Centro Norte (center_admin)  → gestiona solo Centro Norte
                miembro de Centro Sur   (center_staff)  → opera recepción en Centro Sur
Usuario eva@…   sin rol global, sin pertenencias        → profesional: reserva y ve lo suyo
```

### Roles

| Rol | Ámbito | Dónde se guarda | Quién lo concede |
|-----|--------|-----------------|------------------|
| `platform_admin` (propietario) | Toda la plataforma | Custom claim `platformAdmin: true` + espejo en `User.isPlatformAdmin` | Solo otro `platform_admin` vía Function |
| `center_admin` | Uno o varios centros concretos | Tabla `CenterMember` | `platform_admin`, o `center_admin` del mismo centro (por decidir) |
| `center_staff` (recepción) | Uno o varios centros concretos | Tabla `CenterMember` | `center_admin` del centro o `platform_admin` |
| `professional` (cliente) | Sus propios datos | Implícito: cualquier usuario autenticado | Registro |
| `provider` (empresa externa) | Sus intervenciones | Futuro; solo si se define identidad y alcance | Por decidir |

### ¿Por qué no poner todos los permisos en custom claims?

| | Custom claims | Tabla `CenterMember` |
|---|---|---|
| Tamaño | Máx. 1.000 bytes | Sin límite práctico |
| Efecto de un cambio | Tras renovar el token (hasta 1 h) | Inmediato |
| Listar "quién gestiona el centro X" | No se puede consultar | Una consulta |
| Auditoría | Difícil | Tabla de historial |

Por eso: **claims solo para el rol global**; **pertenencia por centro en la base de datos**.

## Matriz de permisos (borrador para validar)

Leyenda: ✅ permitido · 🏢 solo en sus centros · 👤 solo lo propio · ❌ denegado · ⚙️ solo vía Function

| Acción | Visitante | Profesional | Staff | Admin centro | Admin plataforma |
|--------|:--:|:--:|:--:|:--:|:--:|
| Ver centros y salas activos (catálogo) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Ver disponibilidad | ✅ | ✅ | ✅ | ✅ | ✅ |
| Crear reserva propia | ❌ | ⚙️👤 | ⚙️🏢 (en nombre de cliente, por decidir) | ⚙️🏢 | ⚙️ |
| Ver reservas | ❌ | 👤 | 🏢 | 🏢 | ✅ |
| Cancelar reserva | ❌ | ⚙️👤 (según política) | ⚙️🏢 | ⚙️🏢 | ⚙️ |
| Ver datos personales de clientes | ❌ | 👤 | 🏢 (mínimos) | 🏢 | ✅ |
| Cambiar estado de sala (limpieza, mantenimiento) | ❌ | ❌ | 🏢 | 🏢 | ✅ |
| Crear bloqueos | ❌ | ❌ | 🏢 | 🏢 | ✅ |
| Crear/editar salas, precios, equipamiento | ❌ | ❌ | ❌ | 🏢 | ✅ |
| Crear/eliminar centros | ❌ | ❌ | ❌ | ❌ | ✅ |
| Asignar miembros a un centro | ❌ | ❌ | ❌ | ⚙️🏢 (por decidir) | ⚙️ |
| Conceder `platform_admin` | ❌ | ❌ | ❌ | ❌ | ⚙️ |
| Ver informes económicos | ❌ | ❌ | ❌ | 🏢 | ✅ |
| Ver/registrar pagos | ❌ | 👤 solo lectura | 🏢 lectura | 🏢 lectura | ✅ lectura; escritura solo webhook |
| Parámetros globales | ❌ | ❌ | ❌ | ❌ | ✅ |

## Cómo se evalúa un permiso

```text
¿Hay token válido?                         no → solo catálogo público
        │ sí
¿auth.token.platformAdmin == true?         sí → permitido (con auditoría)
        │ no
¿La operación es sobre datos propios
 (customer == auth.uid)?                   sí → permitido si la acción es de cliente
        │ no
¿Existe CenterMember(auth.uid, centro)
 con un rol suficiente?                    sí → permitido en ese centro
        │ no
                                           → DENEGADO
```

## Asignación segura de roles

1. Un administrador usa un panel que llama a una Function `grantCenterRole(userId, centerId, role)`.
2. La Function verifica el token del **llamante** y comprueba que tiene autoridad sobre ese centro.
3. Escribe `CenterMember` y una entrada de auditoría (quién, a quién, qué, cuándo).
4. Para `platform_admin`, además ejecuta `setCustomUserClaims(uid, { platformAdmin: true })`.
5. Para retirar acceso: borra la pertenencia y, si es grave, revoca los tokens del usuario.

**Primer administrador:** se crea una sola vez con un script local que usa Admin SDK y credenciales del proyecto, nunca con un botón público.

## Decisiones pendientes

- ¿Puede un `center_admin` nombrar a otros miembros de su centro?
- ¿Puede el staff crear reservas en nombre de un cliente? ¿Con qué pago?
- ¿Qué datos personales del cliente ve el staff (nombre y teléfono sí, email no…)?
- ¿Habrá cuentas para empresas externas (`provider`)?
- ¿Se necesita un rol "solo lectura/contable" para informes?
