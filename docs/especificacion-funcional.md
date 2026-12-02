# Especificación funcional

## Objetivo
Aplicación web para administrar reservas de salas de trabajo completamente equipadas en uno o varios centros de estética. Profesionales consultan disponibilidad, reservan por periodos, pagan online y gestionan sus reservas.

## Actores
### Administrador / propietario
Gestiona centros, salas, usuarios, reservas, equipamiento, empresas externas, parámetros generales e informes económicos. El alcance de múltiples administradores y permisos delegados está por definir.

### Cliente / profesional de estética
Se registra, inicia sesión, consulta disponibilidad, reserva, modifica o cancela reservas, paga y consulta su histórico.

## Centros
Nombre, dirección, teléfono, email, horario de apertura y cierre, descripción y fotografías. Cada centro contiene varias salas. La plataforma debe ser escalable a múltiples centros.

## Salas
Nombre, número, descripción, fotografías, precio, estado (Disponible, Mantenimiento, Limpieza, Fuera de servicio), capacidad, dimensiones y equipamiento asociado. Ejemplos: camilla eléctrica, lámpara LED, radiofrecuencia, láser, vapor facial, ultrasonidos, IPL, mesa auxiliar y taburete.

## Capacidades
- Descubrir centros y salas, consultar disponibilidad y detalles.
- Crear reservas por periodo y pagar online.
- Consultar histórico y gestionar reservas propias.
- Administrar centros, salas, usuarios, reservas, equipamiento, empresas externas, parámetros e informes.
- Gestionar bloqueos operativos, intervenciones, precios y cancelaciones (reglas pendientes).

## Requisitos transversales
- Separación estricta de permisos entre cliente y administración.
- Disponibilidad coherente con horarios, estado de sala, reservas y bloqueos.
- No confirmar dos reservas solapadas para la misma sala.
- Trazabilidad de cambios administrativos y pagos; minimizar PII.
- Zona horaria explícita por centro y almacenamiento de instantes normalizados.

## Fuera de alcance
Código de aplicación, pantallas, despliegue y configuración real de Firebase/Stripe. Framework, moneda, impuestos, facturación, reembolsos y reglas comerciales están por decidir.
