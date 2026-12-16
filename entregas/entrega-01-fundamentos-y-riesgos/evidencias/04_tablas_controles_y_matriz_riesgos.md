# Controles y matriz de riesgos

## 1. Conceptos CIA y fundamentos

| Concepto | Ejemplo concreto |
|---|---|
| Confidencialidad | Restringir expedientes de trámites a personal autorizado. |
| Integridad | Aprobar y versionar publicaciones LOTAIP antes de publicarlas. |
| Disponibilidad | Mantener portal y trámites con monitoreo y recuperación probada. |
| Autenticación | Usar identidad institucional reforzada y MFA. |
| Autorización | Aplicar mínimo privilegio por función y publicación. |
| Trazabilidad | Registrar usuario, hora y acción en publicación y administración. |
| No repudio | Conservar aprobación y registro de cambios firmados o auditables. |
| Continuidad | Restaurar servicios según RPO/RTO aprobados. |

## 1.1 Controles prioritarios

| Activo / amenaza | Vulnerabilidad | Impacto | ISO/IEC 27002:2022 | CIS Controls v8 IG1 | NIST CSF 2.0 | Origen |
|---|---|---|---|---|---|---|
| ACT-06 / phishing | MFA insuficiente | Toma de identidad | 5.17; 8.5 | 5.1; 6.3 | PR.AA-02; PR.AA-03 | 🟣 |
| ACT-09 / ransomware | Respaldos no probados | Pérdida y parada | 8.13; 8.14 | 11.1; 11.2 | PR.DS-11; RC.RP-03 | 🟣 |
| ACT-02 / alteración | Publicación sin doble revisión | Pérdida de integridad | 5.33; 8.15 | 3.11; 8.2 | PR.DS-01; DE.CM-09 | 🟢🟣 |
| ACT-05 / exposición | Acceso excesivo | Daño de privacidad | 5.34; 8.3 | 3.3; 6.8 | PR.DS-01; PR.AA-05 | 🟣 |
| ACT-08 / Wi-Fi | Red plana o clave débil | Acceso lateral | 8.20; 8.22 | 12.2; 12.7 | PR.PS-01 | 🟣 |

Las referencias deben validarse con la versión oficial adquirida por la organización; los puntos anteriores son mapeos académicos.

## 2. Amenazas y perfiles

Se consideran malware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, malas configuraciones, ataques web/base de datos e interceptación Wi-Fi. Perfiles: interno negligente, interno malintencionado, externo, ciberdelincuente, bot automatizado, competidor desleal y oportunista.

## 3. Matriz 5×5

Escala: Crítico 16–25, Alto 10–15, Moderado 5–9, Bajo 1–4.

| ID | Activo | Amenaza | Vulnerabilidad | P | I | NR | Clasificación | Tratamiento | Plazo | Origen |
|---|---|---|---|---:|---:|---:|---|---|---|---|
| R-01 | ACT-06 | Phishing | MFA ausente o débil | 4 | 5 | 20 | 🔴 Crítico | Mitigar: MFA, formación y bloqueo | 0–30 d | 🟣 |
| R-02 | ACT-04 | Ransomware | Respaldo no confirmado o insuficiente | 4 | 5 | 20 | 🔴 Crítico | Mitigar: 3-2-1 y restauración | 0–30 d | 🟣 |
| R-03 | ACT-05 | Exposición de datos | Acceso excesivo o cifrado insuficiente | 3 | 5 | 15 | 🟠 Alto | Mitigar: minimización, RBAC y cifrado | 0–30 d | 🟣 |
| R-04 | ACT-02 | Alteración LOTAIP | Sin doble revisión | 3 | 5 | 15 | 🟠 Alto | Mitigar: aprobación y versionado | 0–30 d | 🟢🟣 |
| R-05 | ACT-03 | Pérdida/corrupción | Respaldos o repositorio no probados | 3 | 5 | 15 | 🟠 Alto | Mitigar: respaldo y prueba de restauración | 0–30 d | 🟣 |
| R-06 | ACT-08 | Acceso Wi-Fi no autorizado | Red plana o clave débil | 3 | 4 | 12 | 🟠 Alto | Mitigar: Enterprise, VLAN y ACL | 1–3 m | 🟣 |
| R-07 | ACT-07 | Configuración insegura | Valores por defecto o servicios innecesarios | 3 | 4 | 12 | 🟠 Alto | Evitar: baseline y deshabilitar servicios | 1–3 m | 🟣 |
| R-08 | ACT-01 | Indisponibilidad web | Continuidad y monitoreo no confirmados | 3 | 4 | 12 | 🟠 Alto | Mitigar: alertas, RPO/RTO y redundancia | 1–3 m | 🟢🟣 |
| R-09 | ACT-07 | Ataque web o a BD | Validación o segmentación insuficiente | 3 | 4 | 12 | 🟠 Alto | Mitigar: diseño seguro y laboratorio autorizado | 1–3 m | 🟣 |
| R-10 | ACT-11 | Compromiso de nube/tercero | Accesos o contratos no documentados | 2 | 5 | 10 | 🟠 Alto | Transferir/mitigar: revisión contractual y revocación | 1–3 m | 🟣 |
| R-11 | ACT-12 | Error humano | Capacitación o doble control insuficiente | 4 | 3 | 12 | 🟠 Alto | Mitigar: formación y listas de verificación | 0–30 d | 🟣 |
| R-12 | ACT-05 | Divulgación indebida | Confundir información pública y dato personal | 3 | 5 | 15 | 🟠 Alto | Evitar: revisión LOTAIP/LOPDP y anonimización | 0–30 d | 🟢🟣 |
| R-13 | ACT-09 | Falta de trazabilidad | Logs incompletos o sin revisión | 3 | 4 | 12 | 🟠 Alto | Mitigar: centralizar y revisar logs | 1–3 m | 🟣 |
| R-14 | ACT-10 | Robo o pérdida móvil | Bloqueo, cifrado o borrado no confirmados | 2 | 4 | 8 | 🟡 Moderado | Mitigar: cifrado, MDM y bloqueo | 3–6 m | 🟣 |

## 4. Mapa de calor

| I \ P | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 5 | - | - | R-03, R-04, R-05, R-12 | R-02 | R-01 |
| 4 | - | R-14 | R-06, R-07, R-08, R-09, R-13 | R-11 | - |
| 3 | - | - | - | - | - |
| 2 | - | - | - | - | - |
| 1 | - | - | - | - | - |

## Justificación de controles críticos

R-01 combina probabilidad 4 e impacto 5; MFA reduce inmediatamente la toma de cuentas con menor costo que sustituir infraestructura. R-02 requiere disponibilidad e integridad del trámite: respaldos 3-2-1 y restauraciones probadas cierran pérdida y ransomware antes de controles de mayor inversión.
