# AI Secure Campus — ISACA 2026

Material de la ponencia **AI Secure Campus**, presentada en la jornada «Prepárate para trabajar en ciberseguridad» de ISACA Valencia, el 4 de diciembre de 2026.

Proyecto del IES Dr. Lluís Simarro (Xàtiva), Centro de Excelencia en Inteligencia Artificial y Big Data. El proyecto integra observabilidad de red, contexto de infraestructura y telemetría de endpoints mediante API-SOC, API-NET y API-Endpoint para asistir al analista SOC.

## Material disponible

| Archivo | Descripción |
| --- | --- |
| [AI_Secure_Campus_ISACA_2026_presentacion_v3(1).html](AI_Secure_Campus_ISACA_2026_presentacion_v3%281%29.html) | Presentación técnica interactiva de 19 diapositivas: arquitectura, Security Onion, APIs, inferencia local, tool calling, apoyo a los niveles N1/N2/N3 y evolución hacia AI Secure Campus 2.0. |
| [AI_Secure_Campus_SIMULADOR_offline_Full(2).html](AI_Secure_Campus_SIMULADOR_offline_Full%282%29.html) | Simulador offline autocontenido (v1.2) que reproduce las cinco conversaciones archivadas, sus informes, tablas y gráficos SVG. No realiza consultas reales. |
| [Demos_ISACA.json](Demos_ISACA.json) | Biblioteca de las cinco demostraciones (15 turnos en total), en formato JSON compatible con la función de importación del simulador. |

## Demostraciones

1. **Threat Hunting:** búsqueda proactiva, contextualización de alertas y revisión de hipótesis de actividad OSINT.
2. **Investigación de un activo:** análisis de procesos, RustDesk, actualizaciones y origen del volumen de telemetría de endpoint.
3. **Firewalling:** comparación de políticas de acceso y flujos observados en VLANs; no acredita bloqueos individuales.
4. **ClickFix:** investigación de tráfico procedente de un PCAP importado de forma controlada, correlación de evidencias y reconstrucción del posible canal C2 asociado a NetSupport. No representa una infección real del centro.
5. **Analista SOC:** visión global de seguridad, investigación de tres situaciones (actualización de paquetes, Telegram Bot API y consultas SNMP) y propuestas de actuación.

## Cómo utilizar el material

- Descarga el repositorio mediante **Code → Download ZIP** y extrae los archivos.
- Abre la presentación HTML en un navegador moderno (Chrome, Edge o Firefox). Utiliza las flechas para navegar por las diapositivas.
- Abre el simulador HTML directamente en el navegador. También puedes utilizar **Seleccionar HTML de demos** en la presentación y elegir el archivo del simulador descargado. El botón de apertura directa de la presentación apunta a otro nombre de archivo de una versión anterior.
- El simulador incluye las cinco conversaciones. Para recuperar la biblioteca desde el JSON: **Gestionar demostraciones → Sustituir biblioteca → Importar JSON**, selecciona `Demos_ISACA.json` y aplica los cambios. Puedes cargar cada prompt, enviarlo y reproducir la respuesta archivada o visualizar la conversación completa.

No es necesario instalar un servidor, disponer de acceso a la infraestructura ni utilizar credenciales. GitHub almacena los archivos para su descarga; no se ha configurado GitHub Pages.

## Notas de uso

Los informes reproducen investigaciones archivadas y pueden contener hipótesis iniciales, rectificaciones y limitaciones. No son un SOC en directo y no deben utilizarse como autorización para bloquear o aislar activos reales. Las decisiones operativas corresponden al analista responsable.

**Validación posterior del caso SNMP:** los registros específicos de Zeek mostraron respuestas de uno de los destinos. El análisis posterior de una captura de esa comunicación identificó OID de estado de impresión. Esta comprobación adicional no fue realizada autónomamente por el simulador y no debe confundirse con las conclusiones de los informes archivados.

Se han sustituido identificadores personales concretos, UID de usuarios y sufijos de direcciones MAC en las copias públicas del simulador y del JSON; se conserva el contexto técnico y los identificadores de red necesarios para seguir las demostraciones. Esta revisión no equivale a una auditoría integral de anonimización.

## Más información

- [Proyecto AI Secure Campus](https://github.com/alapvi/ai-secure-campus)
- [Documentación del proyecto](https://alapvi.github.io/ai-secure-campus/)
