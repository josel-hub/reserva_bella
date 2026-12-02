# Arquitectura e infraestructura (propuesta)

```text
Web → Firebase Auth / Firestore / Storage
    → Cloud Functions → transacciones Firestore + Stripe
Stripe → webhook firmado → Cloud Function → estado de pago/reserva
```

## Responsabilidades
- **Firebase Authentication:** identidad y UID. Perfil en `users/{uid}`. Un campo de rol editable por el usuario nunca concede privilegios.
- **Autorización:** roles administrativos por canal de confianza (p. ej. Admin SDK/Custom Claims); Security Rules como barrera. Definir permisos por centro solo si el negocio lo requiere.
- **Firestore:** fuente de verdad de centros, salas, recursos, reservas, bloqueos, pagos y configuración. Limitar lecturas de cliente a datos públicos y propios.
- **Storage:** fotografías con rutas/metadatos en Firestore; validar tamaño, tipo y acceso.
- **Cloud Functions:** cotización y reserva, expiración/liberación de retenciones, operaciones sensibles, Stripe y notificaciones. Diseñar idempotencia.
- **Security Rules:** denegar por defecto, propiedad y lista de campos permitidos. Admin SDK omite Rules y requiere validación propia.
- **Stripe:** no guardar datos de tarjetas. Confirmar con webhook firmado y eventos deduplicados, no con el retorno del navegador.
- **Hosting/Cloud Run:** decisión pendiente; Hosting para SPA, Cloud Run si SSR/API u operación persistente lo justifica.

## Entornos y operación
Separar desarrollo, pruebas/staging y producción en proyectos y credenciales distintos. Usar Emulator Suite para Auth, Firestore, Functions y Storage. Elegir región por latencia y residencia de datos; definir presupuestos, alertas, copias, retención y observabilidad antes de producción.

## Límite de confianza de una reserva
1. Function deriva UID de token verificado; ignora UID aportado como autoridad.
2. Valida entrada, permisos, horario, estado, bloqueos, precio y disponibilidad.
3. Transacción adquiere exclusividad de sala/intervalo y crea reserva pendiente.
4. Pago se crea idempotentemente; webhook firmado confirma transición.
5. Fallos se compensan o quedan recuperables con expiración y reconciliación.

## Seguridad y privacidad
Permisos mínimos y revocables; reglas de Storage específicas; no almacenar PAN/CVC; reducir y retener PII solo lo necesario; verificar firma de webhooks; deduplicar eventos; evaluar App Check, límites antiabuso, backups y auditoría.

## Decisiones abiertas
Framework y hosting, región, países/moneda/impuestos, Stripe Connect, Checkout vs PaymentIntents, modelo administrativo, notificaciones, analítica, objetivos de disponibilidad y recuperación.
