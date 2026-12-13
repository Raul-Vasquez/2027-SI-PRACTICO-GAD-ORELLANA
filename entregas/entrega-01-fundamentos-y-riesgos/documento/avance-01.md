# Avance 01 — Entorno, fundamentos y riesgos

## 1. Contexto

El GADMFO es una entidad pública municipal de Ecuador. Su portal oficial presenta información institucional, concejo municipal, direcciones, normativa, trámites, empresas adscritas y transparencia. La misión publicada señala que el municipio trabaja por el desarrollo local, la participación ciudadana, la calidad de sus servicios, la transparencia y la preservación ambiental. El organigrama LOTAIP consultado identifica niveles legislativo, ejecutivo, asesor, de apoyo y operativo, además de entidades adscritas.

Para este estudio se analizan, sin afirmar su implementación real, los servicios digitales que una institución municipal necesita proteger: portal institucional, publicación LOTAIP, trámites, documentos públicos, atención ciudadana, correo institucional, gestión administrativa y redes de oficina. La cantidad exacta de usuarios, servidores, equipos, proveedores, direcciones IP, versiones y controles existentes queda **por confirmar** mediante autorización o documentación interna.

## 2. Activos y clasificación CIA

| Activo | Uso | C | I | D | Clasificación |
|---|---|---:|---:|---:|---|
| Portal y contenidos públicos | Información y servicios | Media | Alta | Alta | Crítico |
| Repositorio LOTAIP | Transparencia y rendición | Media | Alta | Alta | Crítico |
| Datos de trámites y contribuyentes | Atención y gestión | Alta | Alta | Alta | Crítico |
| Identidades y cuentas institucionales | Acceso a sistemas | Alta | Alta | Alta | Crítico |
| Documentos administrativos | Gestión y evidencia | Alta | Alta | Media | Alto |
| LAN, Wi-Fi y equipos | Operación diaria | Media | Media | Alta | Alto |
| Copias de respaldo | Recuperación | Alta | Alta | Alta | Crítico |

## 3. Riesgos prioritarios

| Activo | Amenaza/vulnerabilidad | P | I | Nivel | Tratamiento |
|---|---|---:|---:|---:|---|
| Cuentas | Phishing y MFA ausente | 4 | 5 | 20 alto | MFA, capacitación, bloqueo y logs |
| Portal | Componente vulnerable o mala configuración | 3 | 5 | 15 alto | SDLC, parches, WAF y revisión autorizada |
| LOTAIP | Alteración de archivos o permisos excesivos | 3 | 5 | 15 alto | Integridad, revisión, mínimo privilegio y respaldo |
| Trámites | Exposición de datos personales | 3 | 5 | 15 alto | Minimización, cifrado y controles de acceso |
| LAN/Wi-Fi | Segmentación insuficiente | 4 | 4 | 16 alto | VLAN, ACL, WPA3/WPA2-Enterprise y monitoreo |
| Respaldo | Copias no recuperables | 3 | 5 | 15 alto | Regla 3-2-1, prueba de restauración y RPO/RTO |

La escala es académica: probabilidad e impacto de 1 a 5; nivel = P × I. No representa una evaluación oficial del municipio.

## 4. Conclusión del avance

El mayor valor de la propuesta está en proteger identidad, datos personales, disponibilidad de servicios y autenticidad de documentos públicos. La siguiente etapa debe probar controles en un laboratorio local y mantener la separación entre evidencia simulada y evidencia institucional.
