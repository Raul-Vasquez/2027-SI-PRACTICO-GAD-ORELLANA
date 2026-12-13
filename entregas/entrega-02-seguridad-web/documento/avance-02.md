# Avance 02 — Seguridad web

Se propone una arquitectura de tres capas para un portal y módulo de trámites académico: navegador ciudadano → CDN/WAF o reverse proxy → servidor web/aplicación → API privada → base de datos. La administración requiere MFA, roles separados y acceso restringido. Todo tráfico debe usar HTTPS con configuración vigente, cookies Secure/HttpOnly/SameSite, encabezados de seguridad y gestión de sesiones con expiración.

La superficie de ataque incluye inicio de sesión, carga de documentos, consultas, parámetros, API, cookies, sesiones y panel administrativo. La revisión se realizará solo sobre OWASP Juice Shop o DVWA local, usando OWASP ZAP en modo pasivo o una lista manual. No se probará `orellana.gob.ec`.

Controles: validación de entradas en servidor, consultas preparadas, autorización por objeto, límites de carga, antivirus de archivos, secretos fuera del código, dependencias actualizadas, mensajes de error genéricos, registro de eventos y revisión de accesibilidad. Los hallazgos deben registrar condición, riesgo, evidencia del laboratorio y corrección, sin publicar credenciales ni datos reales.
