# 2. Base de datos: Firestore vs SQL Connect (PostgreSQL)

## Aclaración de nombres

Firebase ofrece dos bases de datos principales:

- **Cloud Firestore**: NoSQL, de documentos y colecciones. **No es relacional.**
- **Firebase SQL Connect** (antes *Firebase Data Connect*, renombrado en abril de 2026): una base de datos **relacional PostgreSQL** alojada en Google **Cloud SQL**. Se define el esquema y las consultas en GraphQL y Firebase genera SDKs tipados para la web.

(Existe también *Realtime Database*, más antigua; no se recomienda para este proyecto.)

## ¿Es gratis? ¿Puedo usarla?

**Sí, puedes usarla.** Pero tiene dos componentes de coste distintos:

### Componente 1: el servicio SQL Connect (operaciones)

| Plan | Cuota |
|------|-------|
| Spark | ~8.300 operaciones/día; al superarlas, se rechazan |
| Blaze | **250.000 operaciones/mes gratis**; después 0,90 USD por millón |
| Tráfico de salida | Gratis hasta 10 GiB/mes |

Se cobra por operación (consulta o mutación), no por fila leída. Para este proyecto, esta parte será prácticamente gratuita durante mucho tiempo.

### Componente 2: la instancia PostgreSQL (Cloud SQL)

Aquí está el coste real: una base de datos PostgreSQL es un servidor encendido 24 h, así que tiene **coste fijo mensual**.

| Situación | Qué ocurre |
|-----------|-----------|
| **Prueba en Spark** (sin tarjeta) | 90 días gratis, 1 instancia pequeña (equivalente a `db-f1-micro`: 1 vCPU, 10 GB, ~628 MB RAM, PostgreSQL 17). Configuración bloqueada, sin réplicas ni copias manuales. Al terminar, la instancia se **suspende/archiva**; si no pasas a Blaze dentro del periodo de gracia, **se elimina con los datos**. |
| **Prueba en Blaze** | 3 meses gratis con la configuración por defecto. **Cambiar la configuración termina la prueba** y empieza a facturarse. |
| **Después de la prueba** | Precio estándar de Cloud SQL, **desde ~9,37 USD/mes** la instancia más pequeña; más si se añade alta disponibilidad, más CPU/RAM o copias. |

> La documentación oficial menciona periodos de gracia distintos tras la prueba en Spark (30 o 90 días según la página). Si usas la prueba de Spark, **no guardes datos que no puedas perder** y planifica el paso a Blaze antes de que termine.

**Resumen:** SQL Connect no es gratis a largo plazo como servicio de base de datos, pero el coste inicial es bajo (unos 10 USD/mes) y predecible. Firestore puede costar 0 € en un piloto, pero el coste crece con cada lectura.

## ¿Qué conviene a este proyecto?

Los datos del proyecto son claramente relacionales:

```text
Centro 1──N Sala N──M Equipamiento
Sala 1──N Reserva N──1 Usuario
Reserva 1──N Pago
Centro 1──N Miembro (usuario + rol)   ← permisos por centro
Empresa 1──N Intervención ──► Bloqueo de sala
```

### Comparativa aplicada

| Criterio | Firestore | SQL Connect (PostgreSQL) |
|----------|-----------|--------------------------|
| Relaciones centro–sala–reserva–pago | Manual: duplicar datos o varias lecturas | Nativas: claves foráneas y *joins* |
| **Evitar dos reservas solapadas** (requisito crítico) | No hay restricción nativa; hay que inventar *slots* o candados (ver `docs/modelo-firestore.md`) | PostgreSQL tiene **restricciones de exclusión de rangos** (`EXCLUDE ... tstzrange ... &&`), pensadas exactamente para esto |
| Informes económicos (sumas por centro, mes, estado) | Limitado; a menudo exige exportar a BigQuery | SQL estándar: `GROUP BY`, `SUM`, filtros por fecha |
| Integridad (no borrar un centro con reservas) | Debe programarse | Claves foráneas |
| Coste en piloto | Puede ser 0 € | ~10 USD/mes tras la prueba |
| Tiempo real en pantalla | Muy maduro | Disponible, más reciente |
| Funciona sin conexión | Sí | Limitado |
| Curva de aprendizaje | Reglas propias de Firestore | SQL + esquema GraphQL de SQL Connect |

### Recomendación

**Usar SQL Connect (PostgreSQL) como base de datos principal**, con Firebase Authentication, Storage y Functions alrededor. Motivos:

1. El requisito más delicado del proyecto, **no confirmar dos reservas solapadas**, lo resuelve PostgreSQL a nivel de base de datos.
2. Los **informes económicos** son consultas SQL directas.
3. Los **permisos por centro** se modelan bien con una tabla de miembros (ver doc 4).
4. El coste fijo (~10 USD/mes) es pequeño frente al de programar y mantener a mano la exclusión de intervalos en Firestore.

Firestore sigue siendo razonable si el presupuesto de base de datos debe ser 0 € al inicio y se acepta reservar por bloques fijos (por ejemplo, de 30 minutos).

> **Decisión pendiente del propietario del producto.** Si se elige SQL Connect, `docs/modelo-firestore.md` deberá sustituirse por un modelo relacional. Este documento no lo cambia.

### Punto a validar en un prototipo

SQL Connect gestiona el esquema y las migraciones desde GraphQL. Antes de comprometerse, hay que **probar que la restricción de exclusión** (requiere la extensión `btree_gist`) puede crearse y convivir con las migraciones de SQL Connect. Si no pudiera, la reserva atómica se haría desde una Cloud Function conectada directamente a PostgreSQL, que sigue siendo la misma base de datos.

## Boceto de esquema SQL Connect (orientativo)

```graphql
# dataconnect/schema/schema.gql  — boceto, no validado
type User @table {
  id: String! @col(name: "uid")          # = UID de Firebase Auth
  email: String!
  displayName: String
  isPlatformAdmin: Boolean! @default(value: false)
  createdAt: Timestamp! @default(expr: "request.time")
}

type Center @table {
  name: String!
  timezone: String!                       # IANA, p. ej. "Europe/Madrid"
  status: String!
}

type CenterMember @table(key: ["user", "center"]) {
  user: User!
  center: Center!
  role: String!                           # "center_admin" | "center_staff"
}

type Room @table {
  center: Center!
  name: String!
  status: String!                         # available | maintenance | cleaning | out_of_service
  priceMinor: Int!
}

type Booking @table {
  room: Room!
  customer: User!
  startAt: Timestamp!
  endAt: Timestamp!
  status: String!                         # pending_payment | confirmed | ...
}
```

Equivalente conceptual en SQL de la garantía contra solapes:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
ALTER TABLE booking ADD CONSTRAINT booking_no_overlap
  EXCLUDE USING gist (room_id WITH =, tstzrange(start_at, end_at, '[)') WITH &&)
  WHERE (status IN ('pending_payment', 'confirmed'));
```

Con esto, si dos personas intentan reservar la misma sala en horas que se solapan, PostgreSQL rechaza la segunda inserción aunque lleguen en el mismo milisegundo.
