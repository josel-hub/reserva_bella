# Plataforma de reserva de salas para centros de estética

Repositorio de **planificación y documentación**, sin código de aplicación ni credenciales. Centraliza requisitos, decisiones pendientes y diseño técnico antes de implementar una plataforma web para alquilar salas equipadas a profesionales de estética.

## Objetivo

Permitir que profesionales consulten disponibilidad, reserven salas por un periodo, paguen online y gestionen reservas. El negocio debe admitir uno o varios centros. Administración gestiona centros, salas, usuarios, reservas, equipamiento, empresas externas, parámetros e informes económicos.

**Estado:** discovery/diseño. Firebase y Stripe son la propuesta de arquitectura de la conversación de referencia, no infraestructura ya creada ni decisiones de producción cerradas.

## Documentación

- [Guía: subir este proyecto a GitHub](docs/guia-github.md)
- [Especificación funcional](docs/especificacion-funcional.md)
- [Arquitectura e infraestructura Firebase](docs/arquitectura.md)
- [Guía Firebase: servicios, costes, base de datos, autenticación y permisos por centro](docs/firebase/README.md)
- [Modelo de datos Firestore](docs/modelo-firestore.md)
- [Flujo de reservas, disponibilidad y pagos](docs/flujo-reservas.md)
- [Reglas de negocio por definir](docs/reglas-negocio.md)
- [Fases de desarrollo](docs/fases.md)

## Arquitectura candidata

- **Firebase Authentication**: identidad; los perfiles viven en Firestore.
- **Cloud Firestore**: centros, salas, recursos, reservas, bloqueos, pagos y configuración.
- **Firebase Storage**: fotografías; los documentos conservan rutas y metadatos.
- **Cloud Functions**: operaciones sensibles, exclusión de reservas, pagos y webhooks.
- **Firebase Security Rules**: autorización mínima; no sustituyen validación de negocio en servidor.
- **Stripe**: procesamiento de pagos. La confirmación procede del webhook firmado, no de la redirección del navegador.

## Decisiones pendientes antes de implementación

Zona horaria y granularidad; duración y horarios reservables; retención/expiración de reservas; método y momento de captura del pago; cancelaciones y reembolsos; moneda, impuestos y facturación; Stripe Connect si hay pagos a terceros; alcance de permisos por centro; mantenimiento/limpieza como estado o bloqueo; definición de informes.

## Inicio recomendado

1. Resolver reglas comerciales del calendario, precio y pago.
2. Planificar entornos Firebase, emuladores, regiones, seguridad, presupuestos y secretos.
3. Validar esquema Firestore e índices con consultas reales.
4. Probar primero la adquisición atómica de disponibilidad bajo concurrencia.
5. Diseñar webhooks, recuperación y reconciliación de pagos antes de pantallas completas.

## Codex y Git

Esta carpeta es un repositorio inicial apto para abrir como proyecto local de Codex. En esta sesión no hay una acción directa para crear un elemento Proyecto nuevo de Codex ni un remoto Git. Abra esta carpeta desde la sección Proyectos de Codex y conecte un remoto desde su proveedor si desea sincronización. No suba claves, datos personales ni secretos.

```text
README.md  docs/  .gitignore
```
