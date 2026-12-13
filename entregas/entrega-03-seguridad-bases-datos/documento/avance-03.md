# Avance 03 — Seguridad de bases de datos

El modelo académico considera expedientes de trámites, usuarios, roles, solicitudes y documentos. Los datos personales se clasifican como sensibles para el diseño. Roles: `admin_bd` (mantenimiento excepcional), `app_runtime` (operaciones limitadas), `operador` (funciones de negocio) y `consulta` (solo lectura). La aplicación nunca debe conectarse con una cuenta administradora.

Controles mínimos: contraseñas robustas y almacenamiento con hash, secretos en un gestor, separación de ambientes, privilegios mínimos, cifrado en tránsito, cifrado de respaldos, auditoría de accesos, retención definida, respaldos 3-2-1 y pruebas de restauración. La inyección SQL se previene con consultas preparadas, validación de tipos, procedimientos seguros, mensajes de error controlados y límites de privilegios; no se ejecutarán payloads contra sistemas municipales.

La disponibilidad se valida con una restauración local documentada y la integridad con conteos, checksums o controles de consistencia. Los tiempos RPO/RTO definitivos requieren decisión institucional; en este trabajo son parámetros a acordar, no hechos confirmados.
