# Guía de Prácticas #01 — Entrega 1
## Fundamentos, activos y gestión de riesgos de seguridad informática

**Caso de estudio:** Gobierno Autónomo Descentralizado Municipal Francisco de Orellana (GADMFO)  
**Asignatura:** Seguridad Informática — UEA-L-UFPTI-015  
**Secciones:** 1. Caracterización y activos; 2. Fundamentos, modelos y estándares; 3. Gestión del riesgo, amenazas y vulnerabilidades.  
**Modalidad:** investigación documental pública y pasiva.  
**Fecha de consulta:** 13 de diciembre de 2026.  
**Estado:** Entrega 1 implementada para revisión académica.

> **Límite del estudio.** Este informe no realiza ni declara escaneos, autenticaciones, pruebas de vulnerabilidad, captura de tráfico, crawling activo ni intervención sobre el portal o sistemas del GADMFO. La información interna no publicada se marca como “no confirmada” y los diseños técnicos se presentan como supuestos académicos.

## Resumen

La Entrega 1 caracteriza al GADMFO a partir de su portal institucional y sus páginas de transparencia, LOTAIP, servicios, documentos y normativa. Con base en esa lectura se construye un inventario funcional de activos, una clasificación inicial de confidencialidad, integridad y disponibilidad, un marco de estándares y normativa aplicable, y una matriz cualitativa de riesgos.

El portal institucional publica secciones de información municipal, concejo, direcciones, normativa, trámites, documentos, empresas adscritas, transparencia y participación ciudadana ([GADMFO, portal oficial](https://orellana.gob.ec/)). La misión publicada relaciona al municipio con el desarrollo local, los servicios públicos, la participación, la transparencia y la preservación ambiental ([GADMFO, Alcaldía](https://orellana.gob.ec/alcaldia/)). Estos elementos permiten definir el contexto funcional, pero no permiten inferir la arquitectura tecnológica real.

## 1. Introducción

### 1.1 Antecedentes

Un gobierno municipal administra y publica información necesaria para la atención ciudadana, la rendición de cuentas, la gestión territorial, la prestación de servicios y el funcionamiento administrativo. La superficie de información pública incluye páginas web, documentos, formularios, resoluciones, datos de transparencia y canales de trámites. A la vez, la operación puede involucrar datos personales, cuentas institucionales, expedientes, documentos administrativos, respaldos y registros de actividad que requieren protección.

La LOTAIP vigente establece el derecho de acceso a la información pública y la obligación de facilitarla mediante mecanismos de transparencia. El portal LOTAIP del GADMFO presenta información organizada por años y meses y distingue transparencia activa, pasiva, focalizada y colaborativa ([LOTAIP del GADMFO](https://orellana.gob.ec/lotaip/); [histórico LOTAIP](https://orellana.gob.ec/lotaip_years/)). La transparencia no elimina la obligación de proteger datos personales ni autoriza a suponer que todo contenido operativo sea público.

### 1.2 Justificación

El análisis es pertinente porque la disponibilidad, integridad y trazabilidad de la información municipal afectan la confianza ciudadana y la continuidad de servicios. La práctica permite relacionar un entorno público real con principios de seguridad, sin acceder a sistemas internos. El resultado será una línea base documental para las siguientes entregas sobre seguridad web, bases de datos, redes LAN/Wi-Fi y propuesta integral.

### 1.3 Objetivo general

Caracterizar, desde fuentes públicas y una metodología pasiva, los activos de información y los riesgos de seguridad informática asociados al entorno funcional del GADMFO, relacionándolos con estándares y normativa aplicables.

### 1.4 Objetivos específicos

1. Identificar el contexto institucional y los servicios que el GADMFO presenta públicamente.
2. Elaborar un inventario funcional de activos y clasificarlos de forma inicial según confidencialidad, integridad y disponibilidad.
3. Relacionar ISO/IEC 27001, ISO/IEC 27002, NIST CSF, CIS Controls, EGSI, LOPDP, LOTAIP y COOTAD con el caso.
4. Identificar amenazas, vulnerabilidades y perfiles de riesgo sin afirmar incidentes o controles internos no publicados.
5. Priorizar riesgos mediante una matriz cualitativa y proponer tratamientos defensivos para las siguientes etapas.

## 2. Alcance, método y límites éticos

### 2.1 Fuentes y método

Se consultaron páginas oficiales del GADMFO, documentos LOTAIP descargables y fuentes normativas institucionales. Para cada afirmación se distingue:

- **Dato público real:** visible en una página o documento oficial enlazado.
- **Supuesto académico:** modelo necesario para analizar seguridad, sin confirmación institucional.
- **Pendiente de validación:** información que solo podría confirmarse mediante autorización, entrevista o documentación interna.

El procedimiento fue: lectura de páginas públicas; registro de URL, título y fecha; extracción de funciones y servicios publicados; modelado funcional de activos; análisis de riesgos; y mapeo a estándares. No se usaron herramientas de enumeración, análisis de puertos, pruebas de carga, explotación, ingeniería social o autenticación.

### 2.2 Límites

No se conoce públicamente, dentro de las fuentes revisadas, la cantidad real de usuarios, equipos, servidores, proveedores, sistemas operativos, bases de datos, direcciones IP, VLAN, reglas de firewall, herramientas EDR/SIEM, respaldos, RPO/RTO, incidentes o resultados de auditoría técnica del GADMFO. Estos elementos se mantienen como no confirmados.

## 3. Sección 1 — Caracterización del entorno y activos

### 3.1 Contexto organizacional público

El GADMFO es un gobierno autónomo descentralizado municipal del Ecuador. Su portal ofrece acceso público a información institucional, normativa, trámites, documentos, empresas adscritas, transparencia, rendición de cuentas, participación y gaceta municipal. La página de direcciones publica misiones y funciones de áreas municipales; no se interpretan esas páginas como evidencia de la implementación tecnológica que las soporta.

El organigrama LOTAIP consultado identifica los niveles legislativo, ejecutivo, asesor, de apoyo y operativo. También muestra entidades adscritas y departamentos, incluido un Departamento de Tecnología y Servicios Informáticos en la estructura publicada ([organigrama LOTAIP, literal a1](https://orellana.gob.ec/media/archivos/LOTAIP-Y/2023/Abril/Conjunto-de-datos/Literal_a1-_Organigrama_de_la_Institucion.pdf)). La fecha y periodicidad del documento citado corresponden a la información que allí consta; no se extrapolan como organigrama vigente para todas las áreas en 2026.

### 3.2 Servicios y fuentes públicas relevantes

La plataforma LOTAIP del GADMFO publica conjuntos de datos y metadatos por literales. La información revisada incluye organización interna, directorio, remuneraciones, servicios, formularios, presupuesto, auditorías, contratación, planes, rendición de cuentas y responsables de información. El literal d describe la denominación de servicios, su forma de acceso, requisitos, procedimiento, horario, costo, tiempo estimado, usuarios y dependencia ([servicios LOTAIP, literal d](https://orellana.gob.ec/media/archivos/LOTAIP-Y/2023/Agosto/Conjunto-de-datos/Literal_d-_Servicios_que_ofrece_y_la_for_H8gPqp0.pdf)).

Estos servicios constituyen procesos de información para el análisis, no un inventario técnico. Por ejemplo, un trámite puede requerir formularios y documentos, pero la fuente pública no confirma qué aplicación, base de datos o integración lo procesa.

### 3.3 Inventario funcional de activos

| ID | Activo o grupo | Descripción basada en el caso | Evidencia pública | Propietario funcional | C | I | D | Estado |
|---|---|---|---|---|---:|---:|---:|---|
| A-01 | Portal institucional | Sitio para información municipal, normativa, trámites y transparencia | Portal oficial | Por confirmar | M | A | A | Público / tecnología no confirmada |
| A-02 | Publicaciones LOTAIP | Páginas y archivos de transparencia activa, pasiva, focalizada y colaborativa | Portal LOTAIP | Comité/unidad por confirmar | M | A | A | Público / flujo interno no confirmado |
| A-03 | Documentos y resoluciones | Gacetas, resoluciones, informes y archivos descargables | Portal documentos, gaceta y normativa | Por confirmar | M | A | A | Público / repositorio no confirmado |
| A-04 | Trámites y formularios | Información para acceso a servicios y solicitudes ciudadanas | Portal de trámites y literal d | Por confirmar | A | A | A | Servicio publicado / sistema no confirmado |
| A-05 | Datos personales de trámites | Datos que potencialmente pueden aparecer en solicitudes o expedientes | Riesgo derivado del tipo de servicio; no se recolectaron datos | Por confirmar | A | A | A | Supuesto a validar |
| A-06 | Cuentas institucionales | Identidades para publicar, administrar o consultar información | Necesidad funcional; no se observaron cuentas | Por confirmar | A | A | A | Supuesto a validar |
| A-07 | Aplicaciones y bases de datos | Soporte lógico hipotético de trámites y gestión | No publicado en el alcance consultado | Por confirmar | A | A | A | Supuesto académico |
| A-08 | LAN y Wi-Fi | Conectividad de oficinas y áreas municipales | No publicada | Tecnología por confirmar | M | M | A | Supuesto académico |
| A-09 | Respaldos y registros | Copias y bitácoras necesarias para recuperación y trazabilidad | No publicados en el alcance consultado | Tecnología por confirmar | A | A | A | Recomendación |
| A-10 | Personas y conocimiento | Funcionarios, operadores, ciudadanía y terceros autorizados | Roles institucionales publicados de forma parcial | Por confirmar | M | A | A | Mixto |

Escala: **A = alta**, **M = media**, **B = baja**. Es una valoración académica inicial, no una clasificación oficial del GADMFO.

### 3.4 Clasificación CIA

- **Confidencialidad:** alta para credenciales, datos personales, expedientes y configuraciones; media para documentos que deben publicarse con control de integridad y oportunidad.
- **Integridad:** alta para resoluciones, LOTAIP, estados de trámite, registros administrativos y configuraciones; una alteración puede inducir a decisiones incorrectas.
- **Disponibilidad:** alta para portal, LOTAIP, trámites, documentos y servicios de atención; una interrupción reduce acceso ciudadano y continuidad operativa.

### 3.5 Diagrama funcional propuesto

```text
Ciudadanía / funcionarios
          |
     Internet público
          |
 Portal institucional — LOTAIP — Trámites publicados
          |
 [Supuesto académico: aplicaciones y repositorios]
          |
 [Supuesto académico: bases de datos y respaldos]
          |
 [Supuesto académico: LAN / Wi-Fi / controles de acceso]
```

El diagrama no representa la topología real ni identifica direcciones, proveedores, tecnologías o controles existentes.

## 4. Sección 2 — Fundamentos, estándares y normativa

### 4.1 Principios aplicados

**Confidencialidad** limita el acceso a datos personales, expedientes, credenciales y configuraciones. **Integridad** protege la exactitud y autenticidad de documentos, registros y publicaciones LOTAIP. **Disponibilidad** mantiene el portal, trámites y servicios accesibles. **Autenticación** comprueba la identidad; **autorización** limita acciones según función; **trazabilidad** registra quién hizo qué y cuándo; **no repudio** aporta evidencia de acciones; y **continuidad** permite resistir y recuperar interrupciones.

### 4.2 Mapeo de estándares y normativa

| Referencia | Qué aporta | Aplicación propuesta al GADMFO | Cuidado de interpretación |
|---|---|---|---|
| ISO/IEC 27001 | SGSI basado en contexto, riesgos, objetivos, controles, auditoría y mejora | Formalizar alcance, responsables, riesgos y evidencias | No se afirma certificación ni implementación |
| ISO/IEC 27002 | Guía de controles de seguridad | Seleccionar acceso, activos, operaciones, proveedores, continuidad y registros | Es guía de controles, no ley por sí sola |
| NIST CSF 2.0 | Taxonomía para gobernar, identificar, proteger, detectar, responder y recuperar riesgos | Ordenar la hoja de ruta y comunicar resultados | No prescribe una tecnología única; [NIST CSWP 29](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) |
| CIS Controls v8/v8.1 | Salvaguardas priorizadas y medibles para activos, acceso, vulnerabilidades, logs y malware | Priorizar inventario, control de cuentas, registros y defensas básicas | Referencia técnica voluntaria; [CIS Controls](https://www.cisecurity.org/controls/v8) |
| EGSI v3.0 / MINTEL-MIT | Esquema gubernamental para implementar el SGSI en el sector público | Revisar gobierno, responsables, gestión de riesgos, activos y controles según ámbito aplicable | Se debe confirmar la obligación y alcance específico del GADMFO; [Acuerdo MINTEL-MINTEL-2024-0003](https://www.registroficial.gob.ec/tercer-suplemento-al-registro-oficial-no-509/) |
| LOPDP | Derechos, principios, obligaciones y medidas de protección de datos personales | Minimización, finalidad, acceso restringido, seguridad y gestión de incidentes de datos | No se recolectan ni exponen datos personales; [RO 459](https://www.registroficial.gob.ec/quinto-suplemento-al-registro-oficial-no-459/) |
| LOTAIP | Acceso y difusión de información pública, transparencia activa y pasiva | Publicar información con integridad, oportunidad y control de excepciones | Transparencia no equivale a publicar datos personales sin base legal; [LOTAIP 2023](https://www.asambleanacional.gob.ec/es/system/files/ro-245-2do-supl-07-02-2023.pdf) |
| COOTAD | Organización, competencias y funcionamiento de GAD | Ubicar la responsabilidad municipal y la prestación de servicios en su marco territorial | No sustituye una política técnica; [COOTAD](https://asambleanacional.gob.ec/sites/default/files/tomo_18.pdf) |

El EGSI v3.0 fue expedido mediante el Acuerdo MINTEL-MINTEL-2024-0003, publicado el 1 de marzo de 2024, como mecanismo para implementar el SGSI en el sector público según el Registro Oficial. La aplicabilidad concreta al GADMFO debe revisarse con su régimen institucional y documentación vigente; aquí se usa como marco de referencia y no como declaración de cumplimiento.

El COOTAD establece la organización político-administrativa y el régimen de los gobiernos autónomos descentralizados; por eso ayuda a contextualizar al GADMFO como entidad municipal, pero no permite deducir su arquitectura de seguridad.

### 4.3 Controles recomendados para la siguiente fase

| Dominio | Control recomendado | Referencias relacionadas |
|---|---|---|
| Gobierno | responsable de seguridad, alcance, riesgos, política y revisión | EGSI, ISO 27001, NIST Govern |
| Activos | inventario autorizado y clasificación | CIS 1, ISO 27002, NIST Identify |
| Identidades | ciclo de vida, mínimo privilegio, MFA para cuentas críticas | CIS 5/6, ISO 27002, LOPDP |
| Publicación | revisión de contenido, versionado, aprobación y respaldo | LOTAIP, ISO 27002, integridad |
| Datos personales | minimización, finalidad, acceso restringido y cifrado | LOPDP, ISO 27002 |
| Operación | parches, malware, copias, registros y recuperación | CIS 7/8/10, NIST Protect/Recover |
| Continuidad | RPO/RTO institucionales, pruebas y plan de incidentes | ISO 27001/27002, EGSI, NIST Recover |

## 5. Sección 3 — Gestión de riesgos

### 5.1 Actores y perfiles de amenaza

Los siguientes son perfiles genéricos de la guía, no acusaciones sobre personas o incidentes del GADMFO:

- **Usuario interno negligente:** error, contraseña reutilizada, publicación incorrecta o apertura de archivo malicioso.
- **Usuario interno malintencionado:** abuso de privilegios o modificación no autorizada.
- **Atacante externo:** intenta robar credenciales, interrumpir servicios o alterar contenidos.
- **Ciberdelincuente:** busca monetizar datos, acceso o indisponibilidad.
- **Bot automatizado:** prueba credenciales, rutas o formularios de manera masiva.
- **Actor oportunista:** aprovecha una mala configuración o un componente desactualizado.
- **Tercero o proveedor comprometido:** introduce riesgo mediante servicios, cuentas o integraciones.

### 5.2 Amenazas y vulnerabilidades de estudio

| Amenaza | Vulnerabilidad hipotética | Consecuencia posible |
|---|---|---|
| Phishing | falta de MFA o capacitación | toma de cuentas y publicación indebida |
| Malware/ransomware | equipos sin parche o segmentación | interrupción y pérdida de acceso |
| Acceso no autorizado | privilegios excesivos | lectura o modificación de datos |
| Alteración de LOTAIP | flujo de publicación sin doble revisión | pérdida de autenticidad y confianza |
| Pérdida de información | respaldos no probados | recuperación incompleta |
| Falla de configuración | valores por defecto o servicios innecesarios | exposición o interrupción |
| Ingeniería social | verificación débil de solicitudes | entrega indebida de información |
| Servicio indisponible | falta de continuidad o monitoreo | interrupción de trámites y consulta |
| Exposición de datos | clasificación y acceso insuficientes | afectación de privacidad |
| Proveedor comprometido | dependencia sin requisitos de seguridad | acceso indirecto o caída del servicio |

### 5.3 Metodología de valoración

Se usa una escala de 1 a 5:

- **Probabilidad (P):** 1 rara, 2 poco probable, 3 posible, 4 probable, 5 muy probable.
- **Impacto (I):** 1 menor, 2 bajo, 3 moderado, 4 alto, 5 crítico.
- **Nivel:** `P × I`; 1–4 bajo, 5–9 medio, 10–16 alto, 17–25 crítico.

La puntuación es académica y no constituye una auditoría ni una evaluación oficial del GADMFO.

### 5.4 Matriz de riesgos

| ID | Activo | Amenaza | Vulnerabilidad hipotética | P | I | Nivel | Prioridad | Tratamiento recomendado |
|---|---|---|---|---:|---:|---:|---|---|
| R-01 | Cuentas institucionales | Phishing | MFA ausente, débil o no generalizada | 4 | 5 | 20 | Crítica | MFA, capacitación, bloqueo, recuperación y logs |
| R-02 | Portal/LOTAIP | Alteración no autorizada | roles amplios o publicación sin revisión | 3 | 5 | 15 | Alta | mínimo privilegio, doble aprobación, versionado, hash y respaldo |
| R-03 | Datos de trámites | Exposición | acceso excesivo, cifrado o minimización insuficiente | 3 | 5 | 15 | Alta | RBAC, cifrado, minimización y revisión de autorizaciones |
| R-04 | Equipos y servidores | Ransomware | parches, EDR, segmentación o copias insuficientes | 4 | 5 | 20 | Crítica | hardening, EDR, segmentación, 3-2-1 y restauración |
| R-05 | Documentos | Pérdida o corrupción | respaldo no probado o retención indefinida | 3 | 5 | 15 | Alta | copias protegidas, pruebas, control de versiones |
| R-06 | LAN/Wi-Fi | Acceso no autorizado | contraseña débil, red plana o invitados sin aislamiento | 3 | 4 | 12 | Alta | WPA2/3-Enterprise, VLAN, ACL y monitoreo |
| R-07 | Aplicaciones | Configuración insegura | valores por defecto, errores expuestos o componentes obsoletos | 3 | 4 | 12 | Alta | baseline, parches y revisión segura en laboratorio |
| R-08 | Servicios públicos | Indisponibilidad | ausencia de monitoreo y continuidad confirmada | 3 | 4 | 12 | Alta | alertas, redundancia, RPO/RTO y recuperación |
| R-09 | Registros | Falta de trazabilidad | logs incompletos, retención o revisión no definida | 3 | 4 | 12 | Alta | centralización, sincronización horaria y revisión |
| R-10 | Proveedores | Compromiso de tercero | requisitos contractuales y accesos no documentados | 2 | 5 | 10 | Alta | evaluación, mínimo privilegio, cláusulas y revocación |
| R-11 | Personal | Error humano | capacitación insuficiente y procesos manuales | 4 | 3 | 12 | Alta | formación, listas de verificación y doble control |
| R-12 | Publicación pública | Divulgación indebida | confusión entre información pública y dato personal | 3 | 5 | 15 | Alta | revisión LOTAIP/LOPDP, anonimización y aprobación jurídica |

### 5.5 Priorización y tratamiento

Los riesgos R-01 y R-04 son críticos por combinar probabilidad e impacto altos: se recomienda priorizar identidad, malware, respaldo y recuperación. R-02, R-03, R-05 y R-12 son altos porque comprometen integridad de información pública o protección de datos. R-06 a R-11 requieren controles preventivos y monitoreo; su puntuación debe actualizarse cuando exista información autorizada sobre infraestructura y procesos.

La respuesta prevista combina:

- **Reducir:** MFA, mínimo privilegio, segmentación, parches, capacitación, revisión de publicación y controles de datos.
- **Transferir/compartir:** requisitos a proveedores y contratos, sin asumir que ya existen.
- **Evitar:** no exponer datos innecesarios, no realizar pruebas sobre sistemas no autorizados y no habilitar servicios sin necesidad.
- **Aceptar:** solo riesgos residuales documentados y aprobados por el responsable competente.

## 6. Resultados

1. El GADMFO dispone de un portal público con secciones institucionales, servicios y transparencia que debe considerarse activo de alta integridad y disponibilidad para este análisis.
2. La LOTAIP aporta evidencia pública sobre organización, servicios y mecanismos de acceso, pero no revela la arquitectura tecnológica interna.
3. Los datos personales de trámites, cuentas, aplicaciones, bases de datos, redes, respaldos y registros son activos de diseño o pendientes de confirmación, no hechos observados.
4. Los principales riesgos priorizados son robo de credenciales, ransomware, alteración de publicaciones, exposición de datos, pérdida de documentos y divulgación indebida.
5. ISO/IEC 27001/27002, NIST CSF, CIS Controls y EGSI permiten ordenar la gestión; LOPDP, LOTAIP y COOTAD aportan el marco legal e institucional que debe respetarse.

## 7. Conclusiones

La Entrega 1 demuestra que es posible construir una línea base de seguridad sin acceder ni probar sistemas reales. El enfoque correcto para el GADMFO es proteger simultáneamente la transparencia y la privacidad: la información pública debe ser auténtica, disponible y oportuna, mientras que los datos personales, credenciales y configuraciones deben conservar acceso restringido.

La matriz presentada es una priorización académica que debe validarse con responsables institucionales antes de convertirse en un plan de implementación. Las siguientes entregas podrán trabajar seguridad web, bases de datos y redes únicamente en laboratorios propios, simuladores o entornos expresamente autorizados.

## 8. Bibliografía y fuentes

- Gobierno Autónomo Descentralizado Municipal Francisco de Orellana. (s. f.). [Portal institucional](https://orellana.gob.ec/).
- Gobierno Autónomo Descentralizado Municipal Francisco de Orellana. (s. f.). [Alcaldía y misión municipal](https://orellana.gob.ec/alcaldia/).
- Gobierno Autónomo Descentralizado Municipal Francisco de Orellana. (s. f.). [LOTAIP](https://orellana.gob.ec/lotaip/).
- Gobierno Autónomo Descentralizado Municipal Francisco de Orellana. (2023). [Literal a1: Organigrama](https://orellana.gob.ec/media/archivos/LOTAIP-Y/2023/Abril/Conjunto-de-datos/Literal_a1-_Organigrama_de_la_Institucion.pdf).
- Gobierno Autónomo Descentralizado Municipal Francisco de Orellana. (2023). [Literal d: Servicios](https://orellana.gob.ec/media/archivos/LOTAIP-Y/2023/Agosto/Conjunto-de-datos/Literal_d-_Servicios_que_ofrece_y_la_for_H8gPqp0.pdf).
- Asamblea Nacional del Ecuador. (2023). [Ley Orgánica de Transparencia y Acceso a la Información Pública](https://www.asambleanacional.gob.ec/es/system/files/ro-245-2do-supl-07-02-2023.pdf).
- Asamblea Nacional del Ecuador. (2021). [Ley Orgánica de Protección de Datos Personales](https://www.asambleanacional.gob.ec/es/multimedios-legislativos/63464-ley-organica-de-proteccion-de-datos).
- Asamblea Nacional del Ecuador. (s. f.). [Código Orgánico de Organización Territorial, Autonomía y Descentralización](https://asambleanacional.gob.ec/sites/default/files/tomo_18.pdf).
- Ministerio de Telecomunicaciones y de la Sociedad de la Información. (2024). [EGSI, Acuerdo MINTEL-MINTEL-2024-0003](https://www.registroficial.gob.ec/tercer-suplemento-al-registro-oficial-no-509/).
- Pascoe, C., Quinn, S., & Scarfone, K. (2024). [The NIST Cybersecurity Framework (CSF) 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20).
- Center for Internet Security. (2025). [CIS Critical Security Controls](https://www.cisecurity.org/controls/v8).
- International Organization for Standardization. (2022). *ISO/IEC 27001:2022*. https://www.iso.org/standard/82875.html
- International Organization for Standardization. (2022). *ISO/IEC 27002:2022*. https://www.iso.org/standard/75652.html
