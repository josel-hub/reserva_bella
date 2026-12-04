# 1. Servicios, planes y costes

## Servicios que usaría el proyecto

| Servicio | Para qué en este proyecto | Imprescindible |
|----------|---------------------------|----------------|
| **Authentication** | Registro, login, recuperación de contraseña, identidad (UID) | Sí |
| **SQL Connect** (PostgreSQL en Cloud SQL) | Datos relacionales: centros, salas, reservas, pagos, informes | Opción recomendada (ver doc 2) |
| **Cloud Firestore** | Alternativa NoSQL para los mismos datos | Alternativa |
| **Cloud Storage** | Fotos de centros y salas | Sí |
| **Cloud Functions** | Reservar con exclusividad, Stripe, webhooks, asignar roles, tareas programadas | Sí |
| **Hosting / App Hosting** | Publicar la web | Sí (u otro hosting) |
| **App Check** | Comprobar que las peticiones vienen de tu app y no de un script | Recomendado |
| **Emulator Suite** | Probar todo en local sin coste ni riesgo | Sí, en desarrollo |

## Los dos planes de Firebase

| | **Spark** (gratuito) | **Blaze** (pago por uso) |
|---|---|---|
| Tarjeta | No | Sí, cuenta de facturación |
| Cuota gratuita | Sí | **Sí, la misma cuota gratuita incluida** |
| Cloud Functions | No disponibles | Disponibles |
| SQL Connect | Solo prueba de 90 días | Uso normal |
| Producción | No apto para este proyecto | Necesario |

**Conclusión práctica:** este proyecto necesita **Blaze** en producción, porque los pagos con Stripe exigen Cloud Functions (webhooks) y SQL Connect exige Blaze tras la prueba. Blaze **no significa pagar desde el primer día**: mientras el uso esté dentro de las cuotas gratuitas, la factura de esos servicios es 0 €. La excepción es la instancia de base de datos PostgreSQL, que tiene coste fijo mensual tras la prueba (ver doc 2).

## Cómo evitar sustos en la factura

1. **Alertas de presupuesto** en Google Cloud Billing (por ejemplo, avisos al 50 %, 90 % y 100 % de 30 €/mes). Ojo: una alerta **avisa, no corta** el gasto.
2. **Proyectos separados** para desarrollo, pruebas y producción.
3. Desarrollar contra **Emulator Suite** en local: no consume cuota ni genera coste.
4. **App Check** y límites antiabuso para que un bot no dispare lecturas o funciones.
5. Revisar mensualmente el panel *Uso y facturación* de la consola Firebase.

## Estimación orientativa de un arranque

Para un piloto con 1–3 centros y pocos cientos de usuarios:

| Concepto | Coste estimado |
|----------|----------------|
| Authentication (email/contraseña) | 0 € (dentro de cuota gratuita) |
| Functions, Storage, Hosting | 0 € o céntimos (dentro de cuota gratuita) |
| SQL Connect (operaciones) | 0 € (250.000 operaciones/mes gratis en Blaze) |
| Instancia Cloud SQL más pequeña | 0 € los 3 primeros meses; después **desde ~9,37 USD/mes** |
| Stripe | Comisión por transacción (no es de Firebase) |

Si se usa Firestore en lugar de SQL Connect, el coste de base de datos en un piloto puede ser 0 €, porque Firestore no tiene coste fijo mensual.

> Las cifras son orientativas y cambian por región y con el tiempo. Confírmelas en <https://firebase.google.com/pricing> y en la calculadora de precios.
