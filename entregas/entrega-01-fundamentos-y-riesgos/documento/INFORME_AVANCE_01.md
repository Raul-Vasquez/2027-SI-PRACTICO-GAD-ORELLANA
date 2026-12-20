# Fundamentos, activos y gestión de riesgos de seguridad informática
## Guía de Prácticas 01 · Entrega 01

### Datos informativos

| Campo | Información |
|---|---|
| Institución | Universidad Estatal Amazónica |
| Asignatura | Seguridad Informática · UEA-L-UFPTI-015 |
| Organización de estudio | Gobierno Autónomo Descentralizado Municipal Francisco de Orellana (GADMFO) |
| Estudiante(s) | • Raul Salomon Vasquez Lascano<br>• JOHANNA LIZETH VILLEGAS TOAPANTA |
| Docente | Ing. Edwin Gustavo Fernández Sánchez, Mgs. |
| Modalidad | Investigación documental pública y pasiva |
| Periodo | 2026 |
| Fecha de elaboración | 16 de diciembre de 2026 |
| Fecha de consulta de fuentes | 13 de diciembre de 2026 |

---

## Resumen

Este informe presenta una caracterización documental del entorno funcional del Gobierno Autónomo Descentralizado Municipal Francisco de Orellana (GADMFO) y una evaluación académica inicial de sus activos y riesgos de seguridad de la información. El análisis utiliza páginas institucionales, publicaciones de transparencia y documentos oficiales disponibles públicamente. A partir de esas fuentes se construyó un inventario de trece activos, una clasificación de confidencialidad, integridad y disponibilidad, un mapeo de estándares y una matriz cualitativa de catorce riesgos.

Los resultados priorizan la protección de identidades y la capacidad de recuperación ante ransomware. Nueve activos se clasificaron como críticos y cuatro como altos; dos riesgos alcanzaron nivel crítico en la escala P × I. Estas cifras son estimaciones académicas, no resultados de auditoría. La información sobre infraestructura, configuraciones y controles internos no publicada se identifica como supuesto o pendiente de validación. No se realizaron escaneos, autenticaciones ni pruebas sobre sistemas institucionales. Se concluye que la línea base puede orientar las siguientes entregas, siempre que cualquier validación técnica se limite a laboratorios propios o entornos expresamente autorizados.

**Palabras clave:** seguridad de la información, gestión de riesgos, activos, GADMFO, protección de datos.

## 1. Introducción

### 1.1 Antecedentes

Los gobiernos municipales gestionan información necesaria para la prestación de servicios, la atención ciudadana, la rendición de cuentas y la administración pública. Entre los contenidos que pueden observarse públicamente se encuentran páginas institucionales, formularios, resoluciones, publicaciones de transparencia y canales para realizar trámites. La operación también puede involucrar información personal, credenciales, expedientes y registros que requieren protección.

El portal del GADMFO publica información institucional, normativa, servicios, trámites, documentos y contenidos de transparencia. La sección LOTAIP organiza publicaciones por periodos y categorías, mientras que las páginas institucionales describen funciones y servicios (Gobierno Autónomo Descentralizado Municipal Francisco de Orellana [GADMFO], s. f.-a, s. f.-b). Estas fuentes permiten describir el contexto funcional, pero no demuestran cómo están implementadas las aplicaciones, redes o bases de datos.

La transparencia y la protección de datos deben analizarse conjuntamente. La Ley Orgánica de Transparencia y Acceso a la Información Pública regula el acceso a información pública, mientras que la Ley Orgánica de Protección de Datos Personales establece obligaciones para el tratamiento de datos personales (Asamblea Nacional del Ecuador, 2021, 2023). En consecuencia, que un trámite o servicio esté descrito públicamente no permite inferir que sus expedientes o datos asociados sean de acceso abierto.

### 1.2 Justificación

La disponibilidad, integridad y trazabilidad de la información municipal inciden en la continuidad de los servicios y en la confianza de la ciudadanía. Una línea base documental permite relacionar los servicios públicos observables con principios de seguridad, identificar supuestos que requieren validación y proponer controles proporcionales. El trabajo establece un punto de partida para las siguientes entregas sobre seguridad web, bases de datos, redes LAN/Wi-Fi y una propuesta integral.

### 1.3 Objetivos

**Objetivo general.** Caracterizar, mediante fuentes públicas y una metodología pasiva, los activos de información y los riesgos asociados al entorno funcional del GADMFO, relacionándolos con estándares y normativa aplicables.

**Objetivos específicos**

1. Describir el contexto institucional y los servicios que el GADMFO presenta públicamente.
2. Elaborar un inventario funcional de activos y clasificarlos según confidencialidad, integridad y disponibilidad.
3. Relacionar ISO/IEC 27001, ISO/IEC 27002, NIST CSF 2.0, CIS Controls, EGSI y la normativa ecuatoriana pertinente con el caso.
4. Identificar amenazas, vulnerabilidades y perfiles de riesgo sin atribuir incidentes o controles internos no publicados.
5. Priorizar riesgos mediante una matriz cualitativa y proponer tratamientos preventivos para las siguientes etapas.

## 2. Alcance y metodología

### 2.1 Alcance del análisis

El objeto de estudio es el entorno funcional que puede caracterizarse a partir de fuentes abiertas del GADMFO. Se examinaron páginas institucionales, contenidos LOTAIP y documentos públicos de organización y servicios. No se buscó identificar sistemas no publicados ni verificar configuraciones técnicas.

### 2.2 Procedimiento y procedencia

El procedimiento comprendió la revisión de fuentes oficiales, el registro de su título y dirección electrónica, la extracción de funciones y servicios publicados, el modelado de activos, la clasificación CID y la valoración cualitativa de riesgos. Para que el lector diferencie evidencia y análisis, se emplean cuatro categorías de procedencia:

**Tabla 1**  
*Convención para identificar la procedencia de la información*

| Marca | Categoría | Criterio de uso |
|---|---|---|
| 🟢 | Público verificado | Información visible en una página o documento oficial citado. |
| 🟣 | Generado | Supuesto académico conservador, no confirmado por la institución. |
| 🟢🟣 | Mixto | Existencia o función pública con configuración o detalle modelado. |
| ⚪ | Juicio del analista | Valoración de criticidad, probabilidad, impacto o prioridad. |

*Nota.* La marca de procedencia califica las afirmaciones del estudio; no constituye una certificación institucional.

La consulta fue documental y pasiva. No se ejecutaron escaneos, autenticaciones, análisis de puertos, pruebas de carga, explotación, ingeniería social, captura de tráfico ni acceso a sistemas internos. Los resultados no constituyen una auditoría ni una evaluación oficial del GADMFO.

### 2.3 Límites y salvaguardas

Las fuentes revisadas no permiten confirmar la cantidad de usuarios, equipos, servidores, proveedores, sistemas operativos, bases de datos, direcciones IP, VLAN, reglas de firewall, soluciones EDR/SIEM, respaldos, RPO/RTO, incidentes o resultados de auditorías técnicas. Estos elementos se presentan como supuestos o pendientes de validación. No se incluyen credenciales, datos personales, configuraciones reales ni diagramas de redes internas.

## 3. Sección 1: caracterización y activos

### 3.1 Contexto organizacional

El GADMFO es una entidad municipal ecuatoriana. Su portal institucional presenta información de gobierno local, normativa, trámites, documentos, transparencia, participación y rendición de cuentas (GADMFO, s. f.-a). El organigrama publicado en el conjunto LOTAIP describe niveles y unidades organizacionales, incluido un departamento relacionado con tecnología y servicios informáticos (GADMFO, 2023a). La fecha del documento corresponde a la publicación consultada y no se extrapola como confirmación de la estructura vigente de todas las áreas.

La plataforma LOTAIP organiza publicaciones por años, meses y literales. El documento del literal d describe servicios, requisitos, procedimientos, horarios, costos, tiempos estimados y dependencias (GADMFO, s. f.-b, 2023b). La presencia de esta información permite reconocer procesos de servicio, pero no confirma qué sistemas los soportan.

**Figura 1**  
*Modelo funcional del caso de estudio y límites de observación*

<!-- FIGURE: CONTEXTO -->

### 3.2 Inventario y clasificación de activos

El inventario integra activos observables y activos hipotéticos necesarios para representar funciones de una institución municipal. Las categorías internas —por ejemplo, equipos, identidades, servidores, redes y respaldos— son supuestos y no un inventario institucional. La clasificación CID utiliza una escala de 1 (baja), 2 (media) y 3 (alta); la suma determina la criticidad: 8–9, crítica; 6–7, alta; 4–5, media; y 3, baja.

**Tabla 2**  
*Inventario funcional y clasificación de confidencialidad, integridad y disponibilidad*

| ID | Categoría | Activo | Propietario funcional | C | I | D | Total | Criticidad | Justificación breve | Origen |
|---|---|---|---|---:|---:|---:|---:|---|---|---|
| ACT-01 | Aplicación web | Portal institucional | Por confirmar | 2 | 3 | 3 | 8 | Crítica | La alteración o indisponibilidad afecta información y acceso ciudadano. | 🟢🟣 |
| ACT-02 | Información | Publicaciones LOTAIP | Por confirmar | 2 | 3 | 3 | 8 | Crítica | Requieren autenticidad, integridad y publicación oportuna. | 🟢🟣 |
| ACT-03 | Información | Resoluciones y gaceta municipal | Por confirmar | 2 | 3 | 3 | 8 | Crítica | Una alteración puede afectar la confiabilidad documental. | 🟢🟣 |
| ACT-04 | Aplicación web | Formularios y trámites | Por confirmar | 3 | 3 | 3 | 9 | Crítica | Puede procesar solicitudes y datos personales. | 🟢🟣 |
| ACT-05 | Información sensible | Expedientes y datos de trámites | Por confirmar | 3 | 3 | 3 | 9 | Crítica | La divulgación o pérdida afecta privacidad y operación. | 🟢🟣 |
| ACT-06 | Autenticación | Cuentas institucionales | Por confirmar | 3 | 3 | 3 | 9 | Crítica | Su compromiso puede habilitar accesos o cambios no autorizados. | 🟣 |
| ACT-07 | Servidores y bases de datos | Aplicaciones y datos municipales | Por confirmar | 3 | 3 | 3 | 9 | Crítica | Soporte tecnológico hipotético de procesos municipales. | 🟣 |
| ACT-08 | LAN y Wi-Fi | Conectividad de oficinas | Por confirmar | 2 | 2 | 3 | 7 | Alta | Una falla o acceso indebido puede afectar la operación. | 🟣 |
| ACT-09 | Respaldo | Copias y registros de restauración | Por confirmar | 3 | 3 | 3 | 9 | Crítica | Permiten recuperar información ante pérdida o ransomware. | 🟣 |
| ACT-10 | Dispositivo móvil | Equipos móviles institucionales | Por confirmar | 2 | 2 | 2 | 6 | Alta | Podrían dar acceso a cuentas o datos institucionales. | 🟣 |
| ACT-11 | Nube | Servicios y almacenamiento externos | Por confirmar | 3 | 3 | 3 | 9 | Crítica | Requieren control de acceso, disponibilidad y terceros. | 🟣 |
| ACT-12 | Personas | Funcionarios, ciudadanía y terceros autorizados | Por confirmar | 2 | 2 | 2 | 6 | Alta | Las acciones humanas inciden en publicación y atención. | 🟢🟣 |
| ACT-13 | Equipos | Computadoras y periféricos de usuario | Por confirmar | 2 | 2 | 3 | 7 | Alta | Son puntos de acceso a cuentas y servicios. | 🟣 |

*Nota.* C = confidencialidad; I = integridad; D = disponibilidad. Las puntuaciones y propietarios son valoraciones académicas pendientes de validación. “Mixto” indica que la función es pública, mientras que su configuración técnica no está confirmada.

El inventario contiene trece activos: nueve críticos y cuatro altos. Las calificaciones no describen controles observados ni una clasificación oficial de la institución. La Figura 2 sintetiza el resultado de la valoración.

**Figura 2**  
*Distribución de activos por criticidad académica*

<!-- FIGURE: ACTIVOS -->

### 3.3 Clasificación CID

La confidencialidad se considera alta para credenciales, datos personales, expedientes y configuraciones; la integridad es alta para resoluciones, publicaciones LOTAIP y registros administrativos; y la disponibilidad es alta para los servicios públicos y los mecanismos de recuperación. Estas valoraciones expresan el impacto potencial de una afectación, no el estado real de los controles.

**Figura 3**  
*Arquitectura funcional inicial: modelo académico, no representa la red real*

<!-- FIGURE: ARQUITECTURA -->

## 4. Sección 2: fundamentos, estándares y controles

### 4.1 Principios de seguridad aplicados

Los principios se traducen en prácticas observables para el caso. La confidencialidad limita quién consulta expedientes; la integridad protege publicaciones y documentos frente a modificaciones no autorizadas; y la disponibilidad busca sostener o recuperar los servicios. La autenticación comprueba identidades, la autorización limita las acciones permitidas, la trazabilidad registra actividades relevantes, el no repudio conserva evidencia de acciones y la continuidad facilita la recuperación tras una interrupción.

**Tabla 3**  
*Aplicación de los principios de seguridad al entorno municipal*

| Principio | Aplicación propuesta |
|---|---|
| Confidencialidad | Restringir expedientes y datos personales a roles autorizados. |
| Integridad | Revisar, aprobar y versionar las publicaciones institucionales. |
| Disponibilidad | Definir recuperación para portal, trámites y servicios prioritarios. |
| Autenticación | Verificar identidades con mecanismos proporcionales al riesgo. |
| Autorización | Asignar permisos por función y aplicar mínimo privilegio. |
| Trazabilidad | Registrar quién realizó acciones relevantes y cuándo. |
| No repudio | Conservar evidencia verificable de aprobaciones y cambios. |
| Continuidad | Preparar y probar procedimientos de recuperación. |

*Nota.* Las medidas son recomendaciones para evaluación institucional; no se afirma que estén implementadas.

### 4.2 Estándares y normativa de referencia

ISO/IEC 27001 establece requisitos para un sistema de gestión de seguridad de la información, mientras que ISO/IEC 27002 ofrece una guía de controles. NIST CSF 2.0 organiza la gestión en las funciones Govern, Identify, Protect, Detect, Respond y Recover (International Organization for Standardization [ISO], 2022a, 2022b; Pascoe et al., 2024). CIS Controls prioriza salvaguardas de ciberseguridad (Center for Internet Security, 2024), y el EGSI constituye una referencia para el sector público ecuatoriano (Ministerio de Telecomunicaciones y de la Sociedad de la Información [MINTEL], 2024). La LOPDP, la LOTAIP y el COOTAD proporcionan marcos legales relevantes (Asamblea Nacional del Ecuador, 2010, 2021, 2023). La aplicabilidad de obligaciones específicas debe confirmarse con el régimen y la documentación institucional vigentes.

**Tabla 4**  
*Relación entre marcos de referencia y el análisis*

| Marco | Elemento pertinente | Aplicación académica | Límite |
|---|---|---|---|
| ISO/IEC 27001:2022 | Contexto, riesgos, operación, evaluación y mejora | Estructurar responsables, alcance, riesgos y revisión. | No se declara SGSI implementado ni certificación. |
| ISO/IEC 27002:2022 | Controles de acceso, activos, operación, respaldo y registros | Seleccionar medidas proporcionales y relacionarlas con riesgos. | Guía técnica; no equivale por sí sola a una obligación legal. |
| NIST CSF 2.0 | Govern, Identify, Protect, Detect, Respond, Recover | Ordenar actividades y comunicar resultados. | Marco de resultados; no prescribe un producto específico. |
| CIS Controls v8.1 | IG1; gestión de cuentas, logs, recuperación y capacitación | Priorizar salvaguardas fundamentales. | Referencia técnica voluntaria, salvo adopción institucional. |
| EGSI v3.0 | Gestión de seguridad para entidades del sector público | Considerar gobierno, activos, riesgos y controles. | Confirmar alcance y aplicabilidad al GADMFO. |
| LOPDP y LOTAIP | Protección de datos personales y acceso a información pública | Equilibrar publicación, privacidad, finalidad y acceso. | La publicación de información no elimina la protección de datos. |
| COOTAD | Organización y competencias de los GAD | Contextualizar las responsabilidades municipales. | No permite inferir la arquitectura tecnológica. |

*Nota.* CSF = Cybersecurity Framework; EGSI = Esquema Gubernamental de Seguridad de la Información; LOPDP = Ley Orgánica de Protección de Datos Personales; LOTAIP = Ley Orgánica de Transparencia y Acceso a la Información Pública; COOTAD = Código Orgánico de Organización Territorial, Autonomía y Descentralización.

### 4.3 Medidas preventivas recomendadas

Las medidas siguientes se proponen como una base de bajo costo relativo. Su selección definitiva dependería del análisis de activos autorizado, presupuesto, responsabilidades y evaluación de impacto.

**Tabla 5**  
*Medidas físicas, administrativas y técnicas recomendadas*

| N.º | Medida | Aplicación en el caso | Referencia orientativa |
|---:|---|---|---|
| 1 | Controlar el acceso físico a áreas de equipos. | Cerraduras, autorización y registro de visitas donde corresponda. | ISO/IEC 27002:2022, 7.2 |
| 2 | Proteger equipos frente a condiciones ambientales y eléctricas. | Revisar ubicación, ventilación, energía y protección física. | ISO/IEC 27002:2022, 7.5 y 7.11 |
| 3 | Aplicar política de escritorio y pantalla despejados. | Evitar exposición accidental de documentos y sesiones abiertas. | ISO/IEC 27002:2022, 7.7 |
| 4 | Gestionar cuentas y permisos por función. | Revisar altas, cambios, bajas y privilegios mínimos. | ISO/IEC 27002:2022, 5.15 y 5.18; CIS 5–6 |
| 5 | Reforzar autenticación de cuentas críticas. | MFA y recuperación controlada para roles privilegiados. | ISO/IEC 27002:2022, 5.17 y 8.5 |
| 6 | Mantener sistemas y aplicaciones actualizados. | Priorizar actualizaciones según exposición e impacto. | ISO/IEC 27002:2022, 8.8; CIS 7 |
| 7 | Proteger copias de seguridad y ensayar restauraciones. | Copias separadas, protegidas y pruebas documentadas. | ISO/IEC 27002:2022, 8.13; NIST CSF 2.0, PR.DS-11; CIS 11 |
| 8 | Registrar y revisar eventos relevantes. | Centralizar registros de acceso y cambios, con retención definida. | ISO/IEC 27002:2022, 8.15; CIS 8 |
| 9 | Segmentar y proteger las redes. | Separar redes de usuarios, administración e invitados según diseño autorizado. | ISO/IEC 27002:2022, 8.20 y 8.22; CIS 12 |
| 10 | Capacitar y establecer pautas para proveedores. | Formación periódica y requisitos mínimos en servicios contratados. | ISO/IEC 27002:2022, 6.3 y 5.19; CIS 14–15 |

*Nota.* Los códigos se presentan como referencias para análisis; su aplicabilidad debe contrastarse con la versión normativa adoptada por la organización.

## 5. Sección 3: gestión de riesgos

### 5.1 Actores, amenazas y vulnerabilidades

Los perfiles se incluyen como categorías genéricas para el análisis y no como atribuciones a personas o incidentes del GADMFO.

**Tabla 6**  
*Perfiles genéricos de amenaza considerados*

| Perfil | Conducta hipotética | Ejemplo de exposición |
|---|---|---|
| Usuario interno negligente | Error no intencional o incumplimiento de procedimientos. | Publicación incorrecta o apertura de archivo malicioso. |
| Usuario interno malintencionado | Abuso deliberado de privilegios. | Modificación o extracción no autorizada. |
| Atacante externo | Busca acceso, alteración o interrupción. | Robo de credenciales o indisponibilidad. |
| Ciberdelincuente | Persigue beneficio económico. | Extorsión o monetización de acceso. |
| Bot automatizado | Ejecuta intentos repetitivos y oportunistas. | Prueba de credenciales o rutas comunes. |
| Competidor desleal | Busca obtener ventaja mediante medios no autorizados. | Obtención o divulgación de información. |
| Actor oportunista | Aprovecha debilidades expuestas. | Uso de una configuración insegura. |
| Tercero comprometido | Accede por una relación de servicio o integración. | Abuso de cuenta de proveedor. |

**Tabla 7**  
*Amenazas y debilidades hipotéticas del escenario*

| Amenaza | Debilidad hipotética | Consecuencia potencial |
|---|---|---|
| Phishing o robo de credenciales | Autenticación reforzada o capacitación insuficientes. | Toma de cuenta y modificación de información. |
| Malware o ransomware | Equipos sin actualizar, segmentación o recuperación insuficientes. | Interrupción y pérdida de acceso a información. |
| Acceso no autorizado | Permisos excesivos o revisión irregular. | Lectura, modificación o divulgación. |
| Alteración de publicaciones | Flujo de aprobación no documentado. | Pérdida de autenticidad y confianza. |
| Pérdida o corrupción de información | Copias sin pruebas de restauración. | Recuperación incompleta. |
| Mala configuración | Valores por defecto o servicios innecesarios. | Exposición o interrupción. |
| Ingeniería social | Verificación débil de solicitudes. | Entrega indebida de información. |
| Indisponibilidad de servicios | Continuidad o monitoreo no definidos. | Interrupción de trámites y consulta. |
| Exposición de datos | Acceso y minimización insuficientes. | Afectación de privacidad. |
| Compromiso de proveedor | Requisitos y accesos no documentados. | Acceso indirecto o interrupción. |

*Nota.* Las debilidades son hipótesis para el ejercicio. No se observaron ni verificaron en sistemas institucionales.

### 5.2 Escala de valoración

La probabilidad y el impacto se califican de 1 a 5. El nivel inherente se estima mediante la multiplicación P × I. La clasificación se mantiene coherente con la guía de entrega: crítico, de 16 a 25; alto, de 10 a 15; moderado, de 5 a 9; y bajo, de 1 a 4.

Las puntuaciones distinguen plausibilidad de evidencia. Se asigna P = 4 a phishing, ransomware y error humano por su exposición potencial en procesos digitales, sin afirmar incidentes locales. Se asigna P = 3 a debilidades hipotéticas que requieren una condición adicional, como permisos amplios, respaldos no probados o redes sin segmentar. P = 2 se reserva para escenarios condicionados a terceros o pérdida de dispositivos. I = 5 se aplica a escenarios que podrían comprometer datos personales, autenticidad de publicaciones o recuperación de servicios; I = 4, a interrupciones o pérdida de trazabilidad con alcance acotado; e I = 3, a errores con consecuencia moderada. Estas valoraciones deben revisarse con evidencia autorizada.

**Tabla 8**  
*Criterios de probabilidad e impacto*

| Valor | Probabilidad | Impacto |
|---:|---|---|
| 1 | Rara | Menor |
| 2 | Poco probable | Bajo |
| 3 | Posible | Moderado |
| 4 | Probable | Alto |
| 5 | Muy probable | Crítico |

*Nota.* Los valores son estimaciones iniciales del analista; no se basan en estadísticas de incidentes internos.

**Figura 4**  
*Mapa de calor de riesgos según probabilidad e impacto*

<!-- FIGURE: RIESGOS -->

### 5.3 Matriz y tratamiento de riesgos

La matriz reúne catorce escenarios. La probabilidad asignada aumenta cuando la amenaza resulta plausible para servicios digitales y las debilidades consideradas son comunes, pero no verificadas. El impacto se eleva cuando podrían afectarse datos personales, autenticidad de publicaciones, continuidad de servicios o capacidad de recuperación. Estas justificaciones son cualitativas y deben revisarse cuando existan datos autorizados.

**Tabla 9**  
*Matriz cualitativa de riesgos y respuestas propuestas*

| ID | Activo | Amenaza | Debilidad hipotética | P | I | NR | Nivel | Tratamiento propuesto | Plazo | Origen |
|---|---|---|---|---:|---:|---:|---|---|---|---|
| R-01 | ACT-06 | Phishing | MFA ausente o débil. | 4 | 5 | 20 | Crítico | Mitigar: MFA, recuperación segura y capacitación. | 0–30 días | 🟣 |
| R-02 | ACT-04/07 | Ransomware | Copias insuficientes o no probadas. | 4 | 5 | 20 | Crítico | Mitigar: copias protegidas y restauración probada. | 0–30 días | 🟣 |
| R-03 | ACT-05 | Exposición de datos | Permisos amplios o minimización insuficiente. | 3 | 5 | 15 | Alto | Mitigar: RBAC, cifrado y minimización. | 0–30 días | 🟣 |
| R-04 | ACT-02 | Alteración de LOTAIP | Revisión previa no documentada. | 3 | 5 | 15 | Alto | Mitigar: doble aprobación y versionado. | 0–30 días | 🟢🟣 |
| R-05 | ACT-03 | Pérdida o corrupción | Respaldo no probado. | 3 | 5 | 15 | Alto | Mitigar: copias protegidas y pruebas. | 0–30 días | 🟣 |
| R-06 | ACT-08 | Acceso Wi-Fi no autorizado | Red plana o autenticación débil. | 3 | 4 | 12 | Alto | Mitigar: segmentación y acceso reforzado. | 1–3 meses | 🟣 |
| R-07 | ACT-07 | Configuración insegura | Valores por defecto o servicios innecesarios. | 3 | 4 | 12 | Alto | Evitar: línea base segura y deshabilitar lo innecesario. | 1–3 meses | 🟣 |
| R-08 | ACT-01 | Indisponibilidad web | Continuidad y monitoreo no confirmados. | 3 | 4 | 12 | Alto | Mitigar: alertas y recuperación planificada. | 1–3 meses | 🟢🟣 |
| R-09 | ACT-07 | Ataque a aplicación o base de datos | Validación o separación insuficientes. | 3 | 4 | 12 | Alto | Mitigar: diseño seguro y pruebas en laboratorio autorizado. | 1–3 meses | 🟣 |
| R-10 | ACT-11 | Compromiso de proveedor o nube | Accesos y requisitos no documentados. | 2 | 5 | 10 | Alto | Mitigar/transferir: evaluación y cláusulas de seguridad. | 1–3 meses | 🟣 |
| R-11 | ACT-12 | Error humano | Capacitación o doble control insuficientes. | 4 | 3 | 12 | Alto | Mitigar: formación y listas de verificación. | 0–30 días | 🟣 |
| R-12 | ACT-05 | Divulgación indebida | Confusión entre información pública y dato personal. | 3 | 5 | 15 | Alto | Evitar: revisión de publicación y anonimización. | 0–30 días | 🟢🟣 |
| R-13 | ACT-09 | Falta de trazabilidad | Registros incompletos o sin revisión. | 3 | 4 | 12 | Alto | Mitigar: centralización y revisión de registros. | 1–3 meses | 🟣 |
| R-14 | ACT-10 | Pérdida o robo de dispositivo | Bloqueo, cifrado o borrado no confirmados. | 2 | 4 | 8 | Moderado | Mitigar: bloqueo, cifrado y procedimiento de reporte. | 3–6 meses | 🟣 |
*Nota.* NR = P × I; RBAC = control de acceso basado en roles. La tabla describe riesgos inherentes del escenario modelado, no vulnerabilidades confirmadas. La decisión final de tratamiento compete a los responsables institucionales.

### 5.4 Priorización de riesgos críticos

R-01 y R-02 obtienen 20 puntos porque combinan probabilidad 4 e impacto 5. R-01 se prioriza para la exposición oral por el potencial de comprometer cuentas con capacidad de publicar o administrar información. R-02 se mantiene como riesgo crítico por su efecto posible sobre continuidad y recuperación. Los riesgos altos asociados con exposición de datos y alteración de publicaciones requieren controles coordinados, aunque su prioridad de implementación debe ajustarse a la evidencia y recursos disponibles.

**Tabla 10**  
*Justificación de controles seleccionados para los riesgos críticos*

| Riesgo | Control priorizado | Brecha que reduce | Razón de proporcionalidad |
|---|---|---|---|
| R-01: phishing y toma de cuenta | MFA, recuperación controlada y capacitación. | Reduce la dependencia exclusiva de una contraseña y mejora la respuesta ante compromiso. | Puede desplegarse primero en cuentas críticas y tiene menor costo inicial que sustituir plataformas. |
| R-02: ransomware | Copias protegidas y pruebas periódicas de restauración. | Reduce la probabilidad de pérdida irrecuperable y permite medir la capacidad de recuperación. | Se prioriza la recuperación verificable antes de inversiones extensas en redundancia. |

*Nota.* La selección se basa en costo relativo, esfuerzo y reducción esperada de la brecha; no en una evaluación económica institucional.

### 5.5 Hoja de ruta propuesta

**Figura 5**  
*Horizontes de tratamiento propuestos*

<!-- FIGURE: RUTA -->

Las actividades se presentan como una secuencia académica. Antes de su ejecución deben definirse responsables, autorización, presupuesto, evidencia de cumplimiento y criterios de aceptación. No representan un plan aprobado por el GADMFO.

## 6. Resultados

El análisis documental permitió describir servicios y publicaciones institucionales sin inferir su arquitectura de soporte. El inventario funcional reúne trece activos y resalta como críticos los relacionados con información de trámites, cuentas, aplicaciones y recuperación. La matriz valora catorce escenarios: dos críticos, once altos y uno moderado. Estas cifras dependen de supuestos explícitos y no sustituyen una evaluación realizada con responsables autorizados.

La relación entre estándares y recomendaciones aporta una estructura para organizar controles de acceso, respaldo, registros, redes, capacitación y continuidad. La prioridad inmediata de la propuesta es reducir la exposición de cuentas y verificar la capacidad de restauración, manteniendo la protección de datos personales y la integridad de las publicaciones.

## 7. Conclusiones

La práctica demuestra que es posible construir una línea base útil mediante fuentes abiertas y análisis pasivo. La evidencia pública permite caracterizar funciones, servicios y publicaciones, pero no comprobar configuraciones internas, controles desplegados ni incidentes.

La clasificación CID y la matriz de riesgos ofrecen una priorización inicial. Los valores más altos corresponden a phishing con toma de cuenta y ransomware, por su posible efecto sobre información y continuidad. Las medidas propuestas —autenticación reforzada, recuperación probada, revisión de publicaciones y mínimo privilegio— requieren validación institucional antes de implementarse.

La continuidad del trabajo debe conservar el límite ético definido: las pruebas técnicas de las siguientes entregas se realizarán únicamente en laboratorios propios o entornos expresamente autorizados. Asimismo, los datos generados deben permanecer identificados para no confundir hipótesis con hechos institucionales.

## 8. Referencias

Asamblea Nacional del Ecuador. (2010). *Código Orgánico de Organización Territorial, Autonomía y Descentralización*. Registro Oficial Suplemento 303. https://asambleanacional.gob.ec/sites/default/files/tomo_18.pdf

Asamblea Nacional del Ecuador. (2021). *Ley Orgánica de Protección de Datos Personales*. Registro Oficial Suplemento 459. https://www.asambleanacional.gob.ec/es/multimedios-legislativos/63464-ley-organica-de-proteccion-de-datos

Asamblea Nacional del Ecuador. (2023). *Ley Orgánica de Transparencia y Acceso a la Información Pública*. Registro Oficial Segundo Suplemento 245. https://www.asambleanacional.gob.ec/es/system/files/ro-245-2do-supl-07-02-2023.pdf

Center for Internet Security. (2024). *CIS Critical Security Controls version 8.1*. https://www.cisecurity.org/controls/v8

Gobierno Autónomo Descentralizado Municipal Francisco de Orellana. (s. f.-a). *Portal institucional*. https://orellana.gob.ec/

Gobierno Autónomo Descentralizado Municipal Francisco de Orellana. (s. f.-b). *Transparencia y LOTAIP*. https://orellana.gob.ec/lotaip/

Gobierno Autónomo Descentralizado Municipal Francisco de Orellana. (2023a). *Literal a1: Organigrama de la institución* [PDF]. https://orellana.gob.ec/media/archivos/LOTAIP-Y/2023/Abril/Conjunto-de-datos/Literal_a1-_Organigrama_de_la_Institucion.pdf

Gobierno Autónomo Descentralizado Municipal Francisco de Orellana. (2023b). *Literal d: Servicios que ofrece y las formas de acceder a ellos* [PDF]. https://orellana.gob.ec/media/archivos/LOTAIP-Y/2023/Agosto/Conjunto-de-datos/Literal_d-_Servicios_que_ofrece_y_la_for_H8gPqp0.pdf

International Organization for Standardization. (2022a). *Information security, cybersecurity and privacy protection—Information security management systems—Requirements* (ISO/IEC Standard No. 27001:2022). https://www.iso.org/standard/82875.html

International Organization for Standardization. (2022b). *Information security, cybersecurity and privacy protection—Information security controls* (ISO/IEC Standard No. 27002:2022). https://www.iso.org/standard/75652.html

Ministerio de Telecomunicaciones y de la Sociedad de la Información. (2024). *Acuerdo N.º MINTEL-MINTEL-2024-0003: Esquema Gubernamental de Seguridad de la Información*. Registro Oficial, Tercer Suplemento N.º 509. https://www.registroficial.gob.ec/tercer-suplemento-al-registro-oficial-no-509/

Pascoe, C., Quinn, S., & Scarfone, K. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST Cybersecurity White Paper 29). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.CSWP.29

## 9. Anexos y evidencias

- [Contexto y registro de fuentes](../evidencias/01_contexto_fuentes.md)
- [Inventario y clasificación CID](../evidencias/02_inventario_y_clasificacion_activos_cid.md)
- [Diagrama inicial en Mermaid](../evidencias/03_diagrama_general_entorno_inicial.md)
- [Diagrama editable](../evidencias/03_diagrama_general_entorno_inicial.drawio)
- [Controles y matriz de riesgos](../evidencias/04_tablas_controles_y_matriz_riesgos.md)
- [Registro de procedencia de datos](../evidencias/05_registro_procedencia_datos.md)
- [Presentación](../presentacion/DIAPOSITIVAS_AVANCE_01.md)
- [Guion de exposición](../guion-video/GUION_EXPOSICION_AVANCE_01.md)
- [Video 1: Reunión con VASQUEZ LASCANO RAUL SALOMON](https://ueaeduec-my.sharepoint.com/:v:/r/personal/rs_vasquezl_uea_edu_ec/_layouts/15/stream.aspx?id=%2Fpersonal%2Frs_vasquezl_uea_edu_ec%2FDocuments%2FGrabaciones%2FReuni%C3%B3n%20con%20VASQUEZ%20LASCANO%20RAUL%20SALOMON-20261219_162338-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4&share=cQpqgVMJKW04TK60BFTPr36SEgUDWcY5QKOOabfAwioYwqxDDQ&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)
- [Video 2: Reunión en General](https://ueaeduec.sharepoint.com/:v:/r/sites/exposicinSeguridadInformtica/_layouts/15/stream.aspx?id=%2Fsites%2FexposicinSeguridadInformtica%2FDocumentos%20compartidos%2FGeneral%2FRecordings%2FReuni%C3%B3n%20en%20General%2D20261220%5F101554%2DGrabaci%C3%B3n%20de%20la%20reuni%C3%B3n%2Emp4&share=cQoeSfr%2DGPQpRo0QBBRPNOCHEgUBi7pgRIVg%5FAmyw%5Fv%5FrnoY1A.)
