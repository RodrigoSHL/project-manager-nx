# Atom-Dev — Objetivo de extracción bajo demanda

**Estado:** Objetivo declarado; contrato y realización pendientes.

## Objetivo

Incorporar al sistema oficial de gestión de proyectos de Atom-Dev una capacidad de extracción de información **bajo demanda**, dirigida a consumidores externos autorizados, con controles de frecuencia, volumen y consumo de recursos acordes al costo de cada operación.

La capacidad se orienta a la continuidad de Atom-Dev a largo plazo; no corresponde exclusivamente a un cliente, proyecto ni consumidor particular.

## Propósito de la integración en el trabajo de desarrollo

El interés principal no es descargar tickets ni generar resúmenes aislados. Es hacer posible un **pipeline de comprensión y preparación progresiva del desarrollo** que consuma información original de Project Manager NX, la organice y la procese mediante skills y otros procedimientos reutilizables.

Caso inicial de validación: comprender **el sprint vigente de Serviu** de manera conjunta, con profundidad selectiva por historia y consideración de tickets relacionados fuera del sprint. El análisis debe poder reunir los requisitos, los comentarios y aclaraciones de personas, las relaciones entre historias, las realizaciones existentes y las fuentes normativas pertinentes (por ejemplo, decretos y resoluciones aplicables al Serviu). El trabajo anterior sobre SP2-72 constituye un antecedente metodológico para ampliar a escala de sprint; **no** se asume que el MCP de Project Manager NX consulte o interprete por sí mismo la normativa.

Se persiguen dos horizontes:

- **Operativo:** preparar y realizar las historias del sprint actual con mayor comprensión, organización y capacidad de verificación.
- **Evolutivo:** examinar tickets relacionados, incluidos los futuros, para anticipar dependencias y posibles tensiones sin asumir compromisos prematuros de implementación.

## Pipeline consumidor previsto (orientación, no alcance del MCP)

1. **Adquisición:** recuperar evidencia original mediante MCP conservando identificadores, origen, tiempos, versiones o referencias disponibles.
2. **Organización:** clasificar historias, conversaciones y relaciones; detectar conceptos compartidos, dependencias, contradicciones y preguntas abiertas.
3. **Procesamiento:** aplicar de manera selectiva skills de exploración, investigación, documentación y profundización, incluidas capacidades de VSlices Docs Standard y Semantic Pressure cuando correspondan.
4. **Conocimiento reconstruible:** preservar fuentes, interpretaciones, decisiones, restricciones, evidencia y asuntos no resueltos, distinguiendo sus autoridades.
5. **Planificación y realización:** contrastar con el código y las pruebas existentes, ordenar el sprint y fundamentar alternativas de desarrollo.
6. **Revisión incremental:** ante cambios en tickets o comentarios, identificar conocimiento potencialmente afectado y reprocesar lo necesario sin exigir reconstrucciones completas por defecto.

Estas etapas describen una orientación para los consumidores; no significan que Project Manager NX deba implementar orquestación de skills, investigación jurídica, almacenamiento de conocimiento derivado ni planificación de desarrollo.

### Procedencia y límites de autoridad

Un comentario no es automáticamente un criterio de aceptación; un ticket no sustituye una norma jurídica; una interpretación generada no constituye una decisión aprobada; y un documento derivado no reemplaza las fuentes que lo sustentan. Preservar vínculos a evidencia original y distinguir lo solicitado, expresado, normativo, interpretado, decidido y realizado.

## Condiciones iniciales

- La extracción ocurre cuando la solicita un consumidor autorizado; **no** existe una frecuencia fija ni un proceso diario obligatorio.
- Deben existir controles contra consumo excesivo y abuso, considerando frecuencia, volumen y costo de las consultas. Una petición cada 30 minutos es un ejemplo de política posible, **no** un umbral acordado.
- Cuando se exceda un límite aplicable, la API debería responder mediante `429 Too Many Requests`, con información de reintento como `Retry-After` cuando corresponda.
- La aplicación web está publicada en Internet en `https://jira.atomdev.cl/`. Su accesibilidad pública no autoriza a exponer datos ni endpoints de extracción sin controles de acceso apropiados.
- La protección debe definirse antes de habilitar cualquier consulta sobre datos operacionales.

## Orientación de realización acordada

La primera realización será un **servidor MCP integrado en Project Manager NX**, dentro del proceso del BFF NestJS existente, sin desplegar inicialmente un servicio MCP independiente.

- MCP será una superficie de acceso a capacidades del sistema existente, no un reemplazo de la API HTTP ni un nuevo dueño de las reglas de negocio.
- Se prioriza tener pronto una integración utilizable por consumidores autorizados, inicialmente de lectura. Su primer uso significativo es reconstruir el contexto de un sprint, no limitarse a recuperar un ticket aislado.
- El transporte remoto candidato es MCP Streamable HTTP, reutilizando infraestructura de publicación y autorización de manera segura.
- Las herramientas MCP no deben eludir la verificación de permisos por usuario, workspace o proyecto.
- La implementación concreta de autenticación, cuota, contratos y herramientas sigue pendiente de diseño y prueba; la elección de MCP **no** implica exponer todos los datos o acciones.
- El acoplamiento en el BFF es una decisión pragmática vigente, revisable si aparecen otros servicios consumidores o productores.

## Evolución hacia Alive ERP

Alive ERP podría asumir en el futuro capacidades, procesos e información actualmente presentes en Project Manager NX. Esa posibilidad no exige anticipar una migración ni mantener dos sistemas equivalentes desde ahora.

La interfaz MCP no constituye por sí sola el modelo de dominio ni el contrato de migración de datos. Cuando exista evidencia de necesidades de coexistencia, traspaso o sustitución, se diseñará esa evolución explícitamente.

## Instrucción de desarrollo para la siguiente realización

Cuando se retome esta iniciativa, proceder sobre este repositorio y su BFF NestJS, con el siguiente criterio:

1. Examinar la implementación actual y sus políticas de acceso antes de modificarla.
2. Incorporar el servidor MCP **dentro del propio Project Manager NX**, sin crear por ahora una aplicación ni despliegue MCP separado.
3. Reutilizar las capacidades existentes de lectura y las comprobaciones de autorización del sistema; no duplicar reglas de negocio ni acceder directamente a la base de datos desde las herramientas MCP.
4. Construir la integración por incrementos verificables, priorizando que un cliente MCP remoto y autorizado pueda realizar una consulta real mediante una herramienta de lectura.
5. No exponer datos operacionales antes de contar con autenticación, autorización y pruebas de aislamiento entre proyectos y usuarios. Proteger el acceso público con controles de abuso y presupuestos de consulta apropiados.
6. Conservar las API y los flujos actuales de la aplicación web. Documentar los contratos concretos cuando existan necesidades comprobadas.
7. Validar el protocolo, el acceso autorizado, los errores de acceso, el comportamiento ante exceso de solicitudes y la compatibilidad con el despliegue vigente.
8. Mantener la posibilidad de extraer esta interfaz en el futuro, pero no introducir esa separación hasta que exista presión real de otros servicios.

**Criterio técnico inicial de aceptación:** un cliente MCP compatible puede conectarse a un Project Manager NX desplegado, autenticarse y consultar información a la que su identidad tiene derecho, sin poder consultar información ajena ni modificarla.

**Criterio de utilidad posterior:** a partir de las capacidades de lectura disponibles, un consumidor puede reconstruir el contexto de un sprint autorizado, incluyendo las historias y las conversaciones y relaciones necesarias para investigarlas, sin copias manuales. La cobertura exacta se determinará examinando la estructura real de los datos y las necesidades de análisis.

La decisión sobre qué información concreta se expone sigue abierta; el criterio anterior no autoriza exponer datos indiscriminadamente.

## Decisiones deliberadamente abiertas

Todavía **no** se determina:

- qué información debe extraerse;
- el esquema, formato, granularidad o paginación de la respuesta;
- la ruta, método HTTP o contrato del endpoint;
- cómo se autenticarán y autorizarán los consumidores;
- los límites específicos ni las unidades de cuota;
- si la extracción será completa, incremental u otra modalidad;
- si existirá un consumidor que programe consultas o almacene resultados;
- qué mecanismos de detección de cambios y recuperación de evidencia requerirá el pipeline posterior.

## Restricciones de continuidad

- No confundir acceso al código fuente con autorización a consultar datos operacionales.
- No confundir el sitio web público con una API de datos pública.
- No introducir por anticipado una estructura de datos que condicione el análisis posterior.
- No implementar todavía exportaciones, credenciales, programadores ni rutas de consulta sin diseñar sus garantías.

## Evidencia de despliegue y limitaciones de conectividad

El 4 de diciembre de 2026, Hernán comprobó desde su equipo Windows que `https://jira.atomdev.cl/` responde `HTTP/1.1 200 OK` mediante `curl --resolve jira.atomdev.cl:443:104.21.10.2`. La respuesta incluyó encabezados de Cloudflare, Caddy y Next.js. Esta comprobación acredita la página principal, no los endpoints internos ni la autenticación.

En un entorno de ejecución distinto las consultas directas fallaron por conectividad. No se debe interpretar ese fallo como una caída confirmada del sitio; sigue pendiente verificar el acceso remoto desde el cliente MCP efectivo.

## Criterio para continuar

Examinar qué capacidades de lectura del BFF permiten reconstruir un sprint y sus relaciones y comentarios, determinar información y demanda real, caracterizar costos, definir contrato y autorización, establecer cuotas apropiadas e implementar y verificar el servidor MCP contra un entorno autorizado. La implementación del pipeline consumidor queda fuera del alcance inmediato de este PR.

**Esta etapa documenta una intención; no constituye un endpoint funcional.**
