# Propuesta de trabajo — Entregable 1 de Seguridad Informática

**Caso de estudio:** Gobierno Autónomo Descentralizado Municipal Francisco de Orellana (GADFO/GADMFO)  
**Estado:** propuesta para revisión; todavía no es el informe definitivo.  
**Modalidad:** lectura pública pasiva, sin escaneos, autenticación, pruebas activas ni intervención sobre sistemas reales.  
**Fecha de consulta de fuentes:** 13 de diciembre de 2026.

## 1. Propósito del entregable

La Entrega 1 cubrirá las secciones 1, 2 y 3 de la guía de prácticas: caracterización del entorno y activos; fundamentos, modelos y estándares; y gestión de riesgos, amenazas y vulnerabilidades. El resultado será un diagnóstico académico de alto nivel que sirva de base para las entregas posteriores de seguridad web, bases de datos, redes y propuesta integral.

La propuesta utilizará únicamente información publicada por el GADFO y por fuentes normativas oficiales. Cuando no exista evidencia pública suficiente, el texto lo indicará como **no confirmado** y propondrá una forma segura de validarlo, sin presentarlo como hecho.

## 2. Contexto público de la entidad

El portal institucional del GADFO publica información sobre el municipio, concejo municipal, direcciones, normativa, trámites ciudadanos, documentos, empresas adscritas, transparencia, LOTAIP, rendición de cuentas, participación ciudadana y gaceta municipal. Esta descripción corresponde a la navegación pública del portal y no implica acceso a sus sistemas internos: [portal institucional del GADFO](https://orellana.gob.ec/).

La misión publicada presenta al municipio como una institución orientada al desarrollo local, la prestación de servicios públicos, la participación ciudadana, la transparencia, la equidad y la preservación ambiental: [misión municipal](https://orellana.gob.ec/alcaldia/). La página de direcciones describe funciones de planificación y prestación de servicios municipales: [direcciones institucionales](https://orellana.gob.ec/direcciones/).

El organigrama LOTAIP consultado identifica niveles legislativo, ejecutivo, asesor, de apoyo y operativo; también enumera direcciones, departamentos y entidades adscritas. En la versión pública consultada aparece un Departamento de Tecnología y Servicios Informáticos, pero no se inferirán desde allí su personal, infraestructura, herramientas, procedimientos ni responsabilidades técnicas actuales: [organigrama LOTAIP, literal a1](https://orellana.gob.ec/media/archivos/LOTAIP-Y/2023/Abril/Conjunto-de-datos/Literal_a1-_Organigrama_de_la_Institucion.pdf).

La plataforma LOTAIP del GADFO expone información organizada por años y meses y distingue transparencia activa, pasiva, focalizada y colaborativa. La LOTAIP 2023 consultada muestra literales como organización interna, directorio, remuneraciones, servicios, formularios, presupuesto, auditorías, contratación pública, planes, rendición de cuentas y responsables de información: [portal LOTAIP](https://orellana.gob.ec/lotaip/) y [histórico LOTAIP](https://orellana.gob.ec/lotaip_years/).

Como referencia de servicio publicado, el literal d describe servicios, formas de acceso, horarios, costos, tiempos y dependencias; además, el portal de trámites presenta servicios municipales para la ciudadanía: [servicios LOTAIP](https://orellana.gob.ec/media/archivos/LOTAIP-Y/2023/Agosto/Conjunto-de-datos/Literal_d-_Servicios_que_ofrece_y_la_for_H8gPqp0.pdf) y [trámites municipales](https://orellana.gob.ec/tramites_m/).

## 3. Separación entre datos públicos y supuestos académicos

| Tema | Dato que sí puede afirmarse | Lo que se tratará solo como supuesto o pendiente |
|---|---|---|
| Organización | El portal y el organigrama LOTAIP publican niveles, direcciones y servicios | Número real de funcionarios, usuarios, equipos y responsables técnicos |
| Transparencia | Existe una sección LOTAIP con información por años/meses y literales | Flujo interno de publicación, CMS, repositorios y controles de aprobación |
| Servicios | Se publican servicios, trámites y formas de acceso | Aplicaciones, APIs, bases de datos y proveedores que los soportan |
| Datos | Es razonable considerar que ciertos trámites pueden involucrar datos personales, como materia de riesgo | Campos concretos, volúmenes, clasificación oficial y ubicación de bases de datos |
| Red | La propuesta puede modelar LAN, Wi-Fi, internet y segmentos | Topología real, IP, VLAN, firewall, Wi-Fi, monitoreo y reglas vigentes |
| Continuidad | La disponibilidad de servicios públicos es un objetivo de diseño | RPO, RTO, respaldos, sitio alterno y resultados de pruebas |

## 4. Activos de información que se analizarán

El inventario será funcional y no un inventario técnico inventado. Cada activo tendrá propietario funcional **por confirmar**, descripción, valor para el servicio, confidencialidad, integridad, disponibilidad, amenazas y controles sugeridos.

| Activo de estudio | Relación pública o funcional | Clasificación inicial propuesta |
|---|---|---|
| Portal institucional | Publica información, normativa, servicios y transparencia | C media / I alta / D alta |
| Repositorio de documentos y LOTAIP | Sostiene publicación, rendición y acceso ciudadano | C media / I alta / D alta |
| Información de trámites | Puede contener solicitudes y datos personales; se validará sin recolectar datos | C alta / I alta / D alta |
| Cuentas institucionales | Permiten administrar contenidos y servicios | C alta / I alta / D alta |
| Aplicaciones municipales | Supuesto de trabajo para soportar trámites y gestión | C alta / I alta / D alta |
| Bases de datos | Supuesto de soporte para expedientes, usuarios o trámites | C alta / I alta / D alta |
| Red LAN y Wi-Fi | Supuesto de conectividad de oficinas | C media / I media / D alta |
| Respaldos y registros | Recomendados para recuperación y trazabilidad | C alta / I alta / D alta |

Las letras C/I/D significan confidencialidad, integridad y disponibilidad. Los valores son una clasificación académica inicial, no una clasificación oficial del GADFO.

## 5. Estándares, normativa y criterios de tutoría

El entregable relacionará cada estándar con el escenario, sin afirmar certificaciones ni cumplimiento institucional:

- **ISO/IEC 27001:** sistema de gestión de seguridad de la información, contexto, riesgos, responsabilidades, mejora y evidencia.
- **ISO/IEC 27002:** catálogo de controles y buenas prácticas para acceso, activos, operaciones, proveedores, continuidad y registro.
- **NIST Cybersecurity Framework 2.0:** Govern, Identify, Protect, Detect, Respond y Recover como estructura sencilla para ordenar riesgos y controles. La referencia oficial es [NIST CSWP 29](https://doi.org/10.6028/NIST.CSWP.29).
- **OWASP:** se reservará para las entregas posteriores; en Entrega 1 solo se dejará identificado el riesgo de aplicaciones y datos web, sin ejecutar pruebas contra el portal.
- **LOTAIP:** marco para transparencia activa, acceso a información pública y clasificación del límite entre información publicable y datos que deben protegerse. La ley vigente publicada en 2023 puede consultarse en la [Asamblea Nacional](https://www.asambleanacional.gob.ec/es/system/files/ro-245-2do-supl-07-02-2023.pdf).
- **Ley Orgánica de Protección de Datos Personales:** se considerará para el tratamiento seguro de datos personales y minimización. La ley fue publicada en el Registro Oficial en 2021: [Registro Oficial, Suplemento No. 459](https://www.registroficial.gob.ec/quinto-suplemento-al-registro-oficial-no-459/).
- **Políticas institucionales propuestas:** control de acceso, contraseñas/MFA, uso aceptable, respaldos, gestión de incidentes, publicación LOTAIP, clasificación de información y continuidad. Se redactarán como recomendaciones, no como políticas vigentes.

## 6. Gestión de riesgos prevista

Se usará una matriz cualitativa de probabilidad e impacto de 1 a 5. El nivel será `probabilidad × impacto` y se etiquetará como bajo, medio o alto para priorizar, no para declarar una auditoría formal.

| Riesgo a estudiar | Activo afectado | Tratamiento inicial |
|---|---|---|
| Phishing o robo de credenciales | Cuentas y aplicaciones | MFA, capacitación, bloqueo, gestión de ciclo de vida y logs |
| Alteración no autorizada de contenidos | Portal y LOTAIP | mínimo privilegio, revisión de publicación, versionado y respaldos |
| Exposición de datos de trámites | Información de ciudadanos | minimización, roles, cifrado y revisión de autorizaciones |
| Ransomware o malware | Equipos, servidores y respaldos | parches, EDR, segmentación, copias 3-2-1 y restauración probada |
| Interrupción del portal o red | Servicios públicos | monitoreo, continuidad, redundancia y procedimiento de recuperación |
| Configuración insegura o falta de registros | Aplicaciones y red | hardening, revisión autorizada, centralización de logs |

La matriz final incluirá activo, amenaza, vulnerabilidad, probabilidad, impacto, nivel, justificación, control preventivo/correctivo/de monitoreo y fuente del supuesto. No se incorporarán nombres de atacantes, direcciones IP, credenciales ni datos personales.

## 7. Método de trabajo pasivo

1. Leer el portal, LOTAIP, documentos públicos y normativa oficial.
2. Registrar URL, título, fecha de consulta y afirmación respaldada.
3. Comparar únicamente la información visible y descargable; no enumerar servicios, endpoints, tecnologías o versiones ocultas.
4. Construir un modelo funcional de activos y riesgos con etiquetas de evidencia pública, supuesto o pendiente.
5. Aplicar estándares como marcos de análisis documental, no como certificación.
6. Revisar lenguaje, privacidad y consistencia antes de preparar el entregable.

Quedan expresamente fuera: escaneo de puertos, crawling activo, fuzzing, OWASP ZAP contra el GADFO, intentos de autenticación, explotación, captura de tráfico del municipio, ingeniería social y solicitudes de acceso a sistemas internos.

## 8. Organización del Entregable 1

### Documento Markdown e informe

Se redactará en formato UEA con esta secuencia:

1. Portada y datos de la práctica.
2. Introducción: contexto, antecedentes, justificación, alcance ético y fuentes.
3. Desarrollo: caracterización pública del GADFO, activos y clasificación C/I/D.
4. Fundamentos: conceptos, ISO/IEC 27001, ISO/IEC 27002, NIST CSF, LOTAIP y protección de datos.
5. Gestión de riesgos: amenazas, vulnerabilidades, matriz y priorización.
6. Resultados: hallazgos documentales y límites de la lectura pasiva.
7. Conclusiones y recomendaciones para la siguiente entrega.
8. Bibliografía APA 7 y anexos con capturas de páginas públicas y registro de fuentes.

El documento definitivo no comenzará hasta recibir observaciones sobre esta propuesta.

### Presentación

Se propone una presentación de 8–10 diapositivas: objetivo y límites; contexto del GADFO; fuentes LOTAIP; activos; CIA; estándares/normativa; amenazas y matriz de riesgos; controles priorizados; metodología pasiva; conclusiones y siguientes pasos. Cada diapositiva tendrá poco texto y una nota de fuente cuando la afirmación sea institucional.

### Guion del video

Duración objetivo: 8–10 minutos para este avance, sujeto a la tutoría. El orden será: saludo y alcance; entidad y fuentes; diferencia entre datos reales y supuestos; activos; estándares; riesgos; matriz; límites éticos; conclusiones. No se mostrará ninguna herramienta atacando el portal ni información no pública.

### PDF previo

El PDF previo será una versión de revisión del mismo documento Markdown, con portada “Borrador — Entregable 1”, fecha, control de cambios y una nota visible: “Propuesta pendiente de validación del estudiante/tutor”. No se presentará como entrega oficial ni se anexarán capturas no verificadas. Tras la revisión, se corregirán contenido, referencias, diagramas y formato UEA antes de generar el PDF definitivo.

## 9. Criterios para aprobar la propuesta antes de redactar

- El alcance cubre solo secciones 1, 2 y 3.
- Cada dato del GADFO tiene fuente pública o está marcado como no confirmado.
- Los estándares se explican y se aplican como referencia, sin atribuir certificaciones.
- La matriz de riesgos no contiene datos internos inventados.
- El trabajo mantiene lectura pasiva y no prueba sistemas reales.
- La presentación, el guion y el PDF previo reflejan el mismo contenido.

## 10. Fuentes base

- [Portal institucional del GADFO](https://orellana.gob.ec/)
- [Misión municipal](https://orellana.gob.ec/alcaldia/)
- [Direcciones institucionales](https://orellana.gob.ec/direcciones/)
- [LOTAIP del GADFO](https://orellana.gob.ec/lotaip/)
- [Histórico LOTAIP](https://orellana.gob.ec/lotaip_years/)
- [Organigrama LOTAIP, literal a1](https://orellana.gob.ec/media/archivos/LOTAIP-Y/2023/Abril/Conjunto-de-datos/Literal_a1-_Organigrama_de_la_Institucion.pdf)
- [Servicios LOTAIP, literal d](https://orellana.gob.ec/media/archivos/LOTAIP-Y/2023/Agosto/Conjunto-de-datos/Literal_d-_Servicios_que_ofrece_y_la_for_H8gPqp0.pdf)
- [Ley LOTAIP 2023, Asamblea Nacional](https://www.asambleanacional.gob.ec/es/system/files/ro-245-2do-supl-07-02-2023.pdf)
- [Ley Orgánica de Protección de Datos Personales](https://www.registroficial.gob.ec/quinto-suplemento-al-registro-oficial-no-459/)
- [NIST CSF 2.0](https://doi.org/10.6028/NIST.CSWP.29)
