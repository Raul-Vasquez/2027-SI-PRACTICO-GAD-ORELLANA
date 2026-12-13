# Informe final — Propuesta integral de seguridad informática para el GADMFO

## Resumen

Este informe aplica la Guía de Prácticas #01 a un entorno municipal documentado con fuentes públicas oficiales. El objetivo es identificar activos, riesgos y controles para servicios web, bases de datos, LAN y Wi-Fi, y proponer una arquitectura de seguridad verificable en laboratorios propios. La información pública permite describir funciones, transparencia, servicios y estructura general; no permite afirmar la topología, inventario o configuración interna del GADMFO. Por eso, la propuesta distingue hechos publicados, supuestos de diseño y puntos pendientes de confirmación.

## 1. Introducción, antecedentes y justificación

Una entidad municipal depende de la disponibilidad y autenticidad de sus servicios de atención, documentos, trámites y transparencia. El portal oficial del GADMFO ofrece secciones de trámites, normativa, documentos, empresas adscritas y LOTAIP. La página LOTAIP organiza transparencia activa, pasiva, focalizada y colaborativa, con información por años y meses. Este contexto hace necesario proteger tanto los datos personales de trámites como la integridad y disponibilidad de la información pública.

La práctica se justifica porque permite conectar principios de seguridad con un servicio público concreto, sin intervenir sistemas reales. El análisis se guía por ISO/IEC 27001 e ISO/IEC 27002 como referencias de gestión y controles, y por el NIST Cybersecurity Framework 2.0 como lenguaje para gobernar, identificar, proteger, detectar, responder y recuperar. OWASP se usa como referencia para aplicaciones web.

## 2. Desarrollo del escenario

El escenario comprende Alcaldía/Concejo, direcciones municipales, atención ciudadana, transparencia, gestión documental y áreas operativas conectadas a servicios tecnológicos. El organigrama LOTAIP público identifica niveles legislativo, ejecutivo, asesor, de apoyo y operativo, así como entidades adscritas. La misión municipal publicada menciona desarrollo local, autogestión, servicios de calidad, transparencia, ambiente y participación ciudadana.

**Datos institucionales no publicados en las fuentes consultadas:** número de usuarios, cantidad de equipos, servidores, sistemas operativos, SGBD, proveedor de internet, VLAN, reglas de firewall, herramientas de monitoreo, RPO/RTO y arquitectura real. Estos campos deben levantarse mediante entrevista o documento autorizado antes de convertirlos en requisito técnico.

### Inventario de diseño

| Activo | Propietario funcional a validar | C/I/D | Control propuesto |
|---|---|---|---|
| Portal institucional | Comunicación/TI, por confirmar | M/A/A | HTTPS, WAF, parches, respaldos, monitoreo |
| LOTAIP y documentos | Secretaría/Transparencia, por confirmar | M/A/A | flujo de publicación, firma/revisión, hash, control de versiones |
| Trámites y expedientes | Atención/TI, por confirmar | A/A/A | RBAC, cifrado, minimización, auditoría |
| Identidad institucional | TI/Talento Humano, por confirmar | A/A/A | MFA, ciclo de vida, mínimo privilegio |
| LAN/Wi-Fi | TI, por confirmar | M/M/A | VLAN, ACL, WPA2-Enterprise/WPA3, logs |
| Respaldo y recuperación | TI, por confirmar | A/A/A | 3-2-1, copias inmutables, prueba de restauración |

## 3. Fundamentos y controles

Confidencialidad limita el acceso a expedientes y credenciales; integridad evita alterar documentos, pagos o estados de trámite; disponibilidad mantiene portal, atención y consulta; autenticación verifica identidad; autorización decide qué puede hacer cada rol; trazabilidad conserva quién, qué, cuándo y desde dónde; no repudio vincula una acción con evidencia; continuidad permite operar y recuperar después de una interrupción.

Controles físicos: acceso restringido a cuartos de comunicaciones, inventario, energía protegida, ambiente y custodia de respaldos. Controles lógicos: MFA, parches, EDR/antimalware, contraseñas, segregación de funciones, cifrado, backups, registro y revisión. La existencia actual de estos controles en el GADMFO no se presume.

## 4. Gestión de riesgos

| Riesgo | P | I | Nivel | Prioridad | Respuesta |
|---|---:|---:|---:|---|---|
| Robo de cuenta por phishing | 4 | 5 | 20 | Inmediata | MFA resistente a phishing, capacitación, alertas |
| Alteración de contenido LOTAIP | 3 | 5 | 15 | Alta | RBAC, doble revisión, versionado, hash y backup |
| Exposición de datos de trámites | 3 | 5 | 15 | Alta | minimización, cifrado, pruebas de autorización |
| Ransomware en estaciones | 4 | 5 | 20 | Inmediata | EDR, segmentación, parches, backup offline |
| Wi-Fi no autorizado | 3 | 4 | 12 | Alta | WPA3/Enterprise, red de invitados, monitoreo |
| Caída del servicio web | 3 | 4 | 12 | Alta | redundancia, alertas, restauración y plan de continuidad |

P e I usan escala 1–5; el resultado es referencial y debe recalibrarse con responsables institucionales.

## 5. Seguridad web

El diseño recomendado separa presentación, aplicación y datos. El portal público no debe exponer la base de datos; el panel administrativo debe quedar detrás de VPN o control equivalente y MFA. Se deben revisar inyección, fallas de autenticación, control de acceso roto, exposición de datos, configuración insegura, XSS, componentes vulnerables y registro/monitoreo insuficiente.

La actividad experimental se ejecuta en Juice Shop/DVWA local con ZAP pasivo y navegador. Evidencia mínima: fecha, laboratorio, versión, configuración, captura sin secretos, hallazgo conceptual y corrección. No se hará spider, fuzzing ni prueba activa sobre el portal municipal.

## 6. Base de datos

Se recomienda separar cuentas de administración, aplicación, operación y consulta. El acceso se otorga por función, con consultas parametrizadas y sin privilegios DDL para la cuenta de ejecución. Los respaldos deben cifrarse, probarse y conservarse según una política aprobada. Debe existir auditoría de cambios relevantes, alerta de accesos anómalos y separación de desarrollo/pruebas/producción.

## 7. LAN e inalámbrico

Topología lógica propuesta: Internet → firewall/router → DMZ web → switch core → VLAN de administración, usuarios, servidores, voz/IoT y visitantes. El Wi-Fi corporativo usa WPA3-Enterprise o WPA2-Enterprise mientras se valida compatibilidad; visitantes quedan aislados de la LAN. ACL permiten solo flujos necesarios. Se deshabilitan puertos no usados, se aplica seguridad de puertos, gestión cifrada, NTP, logs y firmware soportado.

La topología es una propuesta de diseño, no un mapa de la infraestructura real. Se debe simular en Packet Tracer/GNS3 o diagramar en Draw.io y documentar las decisiones.

## 8. Tráfico, monitoreo y respuesta

En un laboratorio propio se observarán ARP, ICMP, DNS, DHCP y TLS con Wireshark, asociando origen, destino, protocolo, puerto y riesgo. Los logs recomendados cubren autenticación, cambios administrativos, publicación documental, firewall, web, base de datos y respaldos. Un SIEM/Wazuh puede centralizar alertas, sujeto a disponibilidad y autorización.

Plan básico: identificar y registrar; contener sin destruir evidencia; erradicar causa; recuperar desde copia validada; comunicar según roles; revisar lecciones aprendidas. El plan debe tener contactos y tiempos aprobados por la entidad, por lo que no se inventan nombres ni teléfonos internos.

## 9. Propuesta y plan de implementación

**0–30 días:** responsables, inventario autorizado, MFA para cuentas críticas, política de respaldos, revisión de permisos y capacitación contra phishing.

**31–60 días:** segmentación priorizada, hardening, gestión de parches, revisión de aplicación, logging central y prueba de restauración.

**61–90 días:** simulacro de incidente, revisión de continuidad, auditoría de controles, métricas y plan de mejora.

Indicadores: porcentaje de cuentas críticas con MFA; activos inventariados; parches críticos dentro del SLA; éxito de restauraciones; eventos revisados; tiempo de detección y respuesta; hallazgos web corregidos; cobertura de logs.

## 10. Conclusiones

La seguridad del entorno municipal debe centrarse en identidad, integridad de información pública, protección de datos de trámites, continuidad y trazabilidad. La propuesta es aplicable como arquitectura de referencia y debe pasar por validación institucional antes de implementarse. El uso de fuentes públicas y laboratorios controlados permite demostrar competencias técnicas sin invadir sistemas reales.

## Bibliografía básica (APA 7)

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0*. https://doi.org/10.6028/NIST.CSWP.29

OWASP Foundation. (2021). *OWASP Top 10: The ten most critical web application security risks*. https://owasp.org/Top10/

Gobierno Autónomo Descentralizado Municipal Francisco de Orellana. (s. f.). *Portal institucional, LOTAIP, misión, servicios y organigrama*. https://orellana.gob.ec/

International Organization for Standardization. (2022). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. https://www.iso.org/standard/82875.html

> Nota académica: confirmar en la versión final las fechas de consulta y las referencias recientes solicitadas por la guía, conforme a los documentos disponibles en la biblioteca institucional.
