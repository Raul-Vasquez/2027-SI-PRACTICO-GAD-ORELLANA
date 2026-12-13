# Matriz de riesgos — Entrega 1

Escala: probabilidad e impacto de 1 a 5; nivel = P × I. Bajo: 1–4; medio: 5–9; alto: 10–16; crítico: 17–25. Es una valoración académica, no una auditoría.

| ID | Activo | Amenaza | Vulnerabilidad hipotética | P | I | Nivel | Tratamiento |
|---|---|---|---|---:|---:|---:|---|
| R-01 | Cuentas | Phishing | MFA o capacitación insuficiente | 4 | 5 | 20 crítico | MFA, formación, bloqueo y logs |
| R-02 | Portal/LOTAIP | Alteración | Roles amplios o sin doble revisión | 3 | 5 | 15 alto | Mínimo privilegio, aprobación, versionado |
| R-03 | Trámites | Exposición de datos | Acceso o cifrado insuficiente | 3 | 5 | 15 alto | RBAC, cifrado, minimización |
| R-04 | Equipos | Ransomware | Parches, EDR, segmentación o backups insuficientes | 4 | 5 | 20 crítico | Hardening, EDR, 3-2-1, restauración |
| R-05 | Documentos | Pérdida/corrupción | Respaldo no probado | 3 | 5 | 15 alto | Copias protegidas y pruebas |
| R-06 | LAN/Wi-Fi | Acceso no autorizado | Red plana o claves débiles | 3 | 4 | 12 alto | VLAN, ACL y WPA2/3-Enterprise |
| R-07 | Aplicaciones | Configuración insegura | Valores por defecto o componentes obsoletos | 3 | 4 | 12 alto | Baseline, parches, revisión autorizada |
| R-08 | Servicios | Indisponibilidad | Continuidad y monitoreo no confirmados | 3 | 4 | 12 alto | Alertas, redundancia, RPO/RTO |
| R-09 | Logs | Falta de trazabilidad | Retención o revisión indefinida | 3 | 4 | 12 alto | Centralización y revisión |
| R-10 | Proveedores | Compromiso de tercero | Accesos o requisitos no documentados | 2 | 5 | 10 alto | Evaluación, contratos y revocación |
| R-11 | Personal | Error humano | Capacitación insuficiente | 4 | 3 | 12 alto | Formación y doble control |
| R-12 | Publicación | Divulgación indebida | Confusión entre LOTAIP y dato personal | 3 | 5 | 15 alto | Revisión LOTAIP/LOPDP y anonimización |
