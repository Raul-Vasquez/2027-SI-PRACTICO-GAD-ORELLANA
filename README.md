# Proyecto de Seguridad Informática — GAD Municipal Francisco de Orellana

## Estado y alcance

Este repositorio desarrolla la Guía de Prácticas #01 de Seguridad Informática (UEA-L-UFPTI-015) para un entorno organizacional público: el Gobierno Autónomo Descentralizado Municipal Francisco de Orellana (GADMFO). El caso se construye con información institucional pública, el portal de transparencia y conjuntos de datos LOTAIP. No se afirma acceso a sistemas, configuraciones, inventarios internos, topologías, versiones, direcciones IP ni incidentes que no hayan sido publicados o confirmados por la entidad.

La propuesta técnica es académica, preventiva y controlada. Cualquier prueba práctica se limita a laboratorios propios como OWASP Juice Shop/DVWA, simuladores de red y capturas generadas en entornos autorizados; no se escaneará ni intervendrá el portal real del GADMFO.

## Ficha de la práctica

- Asignatura: Seguridad Informática.
- Código: UEA-L-UFPTI-015.
- Práctica: Guía de Prácticas #01.
- Modalidad: práctica experimental de escritorio.
- Organización de estudio: GAD Municipal Francisco de Orellana.
- Periodo de trabajo: semanas 1 a 16; cierre con informe y video.
- Productos: informe acumulativo, presentación, guion de video, matrices, diagramas, evidencias y PDF de revisión.

## Hoja de ruta por semanas

| Semanas | Trabajo | Producto |
|---|---|---|
| 1–2 | Delimitación del caso, fuentes públicas, contexto, servicios y activos | Ficha del entorno y registro de fuentes |
| 3–4 | CIA, autenticación, autorización, trazabilidad, ISO/IEC 27001/27002 y NIST CSF | Marco conceptual y controles base |
| 5–6 | Amenazas, vulnerabilidades, actores y matriz de riesgos | Matriz priorizada |
| 7–8 | Arquitectura web, superficie de ataque, OWASP y laboratorio local | Revisión web controlada |
| 9–10 | Activos de datos, roles, privilegios, respaldos y SQLi preventiva | Diseño de seguridad de base de datos |
| 11–12 | LAN, VLAN, firewall, Wi-Fi seguro y simulación | Topología y controles |
| 13 | Tráfico, logs, Wireshark/Wazuh o equivalentes en laboratorio | Evidencias técnicas |
| 14 | Integración de controles, continuidad y respuesta a incidentes | Propuesta integral |
| 15 | Redacción, diagramas, anexos, revisión de fuentes y ensayo | Informe y exposición final |
| 16 | Entrega académica | PDF final, Markdown y video de 10–15 min |

## Secciones de la guía

1. Caracterización del entorno y activos.
2. Fundamentos, modelos y estándares.
3. Gestión del riesgo, amenazas y vulnerabilidades.
4. Seguridad para sistemas web.
5. Seguridad en bases de datos.
6. Seguridad en redes LAN e inalámbricas.
7. Análisis de tráfico, monitoreo y evidencias.
8. Propuesta integral de seguridad informática.
9. Presentación final.

## Fuentes públicas consultadas

- Portal institucional: https://orellana.gob.ec/
- LOTAIP y transparencia activa: https://orellana.gob.ec/lotaip/
- Histórico y conjuntos LOTAIP: https://orellana.gob.ec/lotaip_years/
- Misión municipal: https://orellana.gob.ec/alcaldia/
- Direcciones y servicios institucionales: https://orellana.gob.ec/direcciones/
- Trámites municipales: https://orellana.gob.ec/tramites_m/
- Organigrama LOTAIP, literal a1: https://orellana.gob.ec/media/archivos/LOTAIP-Y/2023/Abril/Conjunto-de-datos/Literal_a1-_Organigrama_de_la_Institucion.pdf
- Servicios LOTAIP, literal d: https://orellana.gob.ec/media/archivos/LOTAIP-Y/2023/Agosto/Conjunto-de-datos/Literal_d-_Servicios_que_ofrece_y_la_for_H8gPqp0.pdf

## Estructura

La planificación incremental está en `entregas/`. La propuesta completa y sus fuentes están en `entregas/entrega-04-redes-y-propuesta-final/documento/`. La guía institucional y el PDF recibido están en `guia/`. La memoria local compatible con el instructivo se encuentra en `graphify-out/`.

## Restricciones éticas y legales

No se usarán credenciales reales, datos personales innecesarios, ingeniería social, explotación contra terceros, escaneo del portal municipal ni capturas de sistemas internos. Los ejemplos de configuración y scripts son demostrativos y deben ejecutarse únicamente sobre activos propios o expresamente autorizados.

## Criterio de lectura

Las frases “publicado”, “se observa” o “la entidad informa” se reservan para fuentes oficiales. Las capacidades tecnológicas propuestas se identifican como recomendación. Los valores aproximados del escenario académico se etiquetan como supuestos de diseño y no como datos institucionales.
