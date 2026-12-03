# DD-001 — Del reporte ciudadano al seguimiento municipal

| Metadato | Valor |
|---|---|
| Estado | Borrador para validación |
| Autoría | Propuesta para el equipo UrbanPulse |
| Fecha | 2026-12-03 |
| Iteración | Ampliación funcional, pendiente de planificación |
| Revisores previstos | Cliente municipal, representantes de operación, técnicos, auditoría y equipo de desarrollo |
| Referencias | [Requisitos e issues](requirements.md), [C4 vigente](architecture.md), [registro de ADR](adr/README.md) |

## 1. Resumen ejecutivo

Dos ciudadanos pueden avisar del mismo desperfecto. Proponemos conservar cada aviso y gestionar el trabajo municipal sobre una única incidencia, con una agrupación confirmada por un operador.
El mapa existente incorporaría indicadores que cuenten esa incidencia una sola vez. Cada ciudadano podría adjuntar fotografías y seguir el resultado de su aviso.
Dos servicios con bases propias aportarían contexto urbano y meteorológico, y un historial municipal consultable por auditores y administradores.
El principal riesgo es atribuir un reporte o un cambio al expediente equivocado. Por ello la propuesta conserva los identificadores originales y permite rectificar una asociación dejando constancia.

## 2. Contexto y problema

Inventario del código en la revisión `422c265` de main.

| Petición | Qué existe | Qué falta entregar |
|---|---|---|
| Panel municipal | Mapa, lista paginada, acceso municipal y filtros de estado, categoría y prioridad. El mapa abre con las 50 activas más recientes (ADR-017). | Indicadores sobre el conjunto filtrado y vista conjunta para operadores y técnicos. |
| Imágenes | Tabla Attachment vinculada a Incident. El equipo ha elegido Cloudinary (ADR-019). | Selección, subida, validación y consulta privada del archivo. |
| Unificación | Incident almacena creador, coordenadas y descripción. | Reportes individuales con vínculo trazable y revisión de posibles coincidencias. |
| Contexto | UrbanAssetSyncService sincroniza activos en el backend. Ya se sugieren activos cercanos y se puede confirmar la asociación. | Extraer el catálogo a un servicio independiente e incorporar observaciones de AEMET. |
| Auditoría | StatusChange conserva transiciones con actor, instante y motivo. El esquema define cinco roles. | Registrar también otras modificaciones, separar la base de auditoría y habilitar el panel y el rol AUDITOR. |

Fuentes de implementación: [API de incidencias](../backend/src/main/java/com/example/urbanpulse/controller/IncidentController.java), [esquema](../backend/src/main/resources/schema.sql), [integración municipal](../backend/src/main/java/com/example/urbanpulse/service/opendata), [cliente Expo](../frontend/src).

## 3. Objetivos, no objetivos y alcance

El cliente podrá comprobar el recorrido completo desde dos avisos con fotografía hasta un expediente con contexto, sus indicadores y la reconstrucción de quién lo cambió. Se incluyen móvil y web, migración de datos previos, controles por rol y operación de los dos servicios. Quedan fuera la clasificación automática, la predicción meteorológica y la correlación histórica de RF25.

**Escenario para la validación.** Ana fotografía un semáforo averiado. Luis comunica el mismo fallo sin foto. Un operador comprueba la ubicación y vincula los dos reportes. El técnico ve un único expediente en el mapa y la última observación meteorológica válida. Ana puede seguir el estado y ver su fotografía. Luis puede seguir ese mismo estado. Si el operador separa los reportes al descubrir que eran dos semáforos, el auditor puede reconstruir el vínculo original, la rectificación y sus motivos.

En este documento, *reporte* significa el aviso original de una persona, *incidencia* o *expediente* identifica el trabajo municipal que se contabiliza, y *evidencia* designa una imagen vinculada al reporte que la aportó.

## 4. Requisitos y drivers arquitectónicos

| ID | Tipo | Necesidad / escenario | Criterio de aceptación y evidencia | Prioridad |
|---|---|---|---|---|
| RF07/08/15 | Funcional | Mapa e indicadores | Aplicar un filtro actualiza mapa e indicadores. El total incluye todas las coincidencias, incluso las que exceden el límite de marcadores. | Must/Should/Should |
| RF05 | Funcional | Evidencias | Adjuntar una fotografía autorizada, recuperarla desde el detalle y rechazar un archivo de formato o tamaño indebido. | Should |
| RF16 y ampliación del cliente | Funcional | Agrupación | Registrar a pesar de una sugerencia. Tras confirmar dos avisos, ambos conservan su autor y comparten expediente. | Could para sugerencias |
| RF22/23/24/26 | Funcional | Contexto externo | Ver activo y observación fechada. Crear con ambas fuentes caídas y recuperar el contexto después. | Could/Could/Could/Must |
| RF02/12/18 y ampliación del cliente | Funcional | Auditoría | Reconstruir las transiciones y modificaciones con actor e instante. Solo ADMIN y AUDITOR acceden al análisis. | Must |
| RC-01 | Restricción | Bases independientes | Cada microservicio arranca con su propia base y credencial. Se puede restaurar una copia de cada base por separado. | Petición del cliente |
| RC-02 | Restricción | Trazabilidad entre servicios | Un mismo incidentUuid identifica el alta, el enriquecimiento y la auditoría. | Exigida en Fase 6 |
| RC-03 | Restricción | Lecturas masivas | Todas las colecciones REST públicas e internas permiten recorrer resultados por páginas. | Exigida en Fase 6 |
| RQ-01 | Calidad | Rendimiento bajo carga | Medir con k6 el objetivo vigente para consulta de incidencias (p95 < 500 ms y errores < 1 % bajo carga esperada). Ver sección 10. | Objetivo del C4 vigente |

RF07 también prevé fechas, distrito y departamento. Proponemos añadir fechas en esta entrega y validar con el cliente la disponibilidad de distrito y departamento antes de comprometer esos filtros. El indicador territorial de RF15 requiere una territorialización fiable.

## 5. Arquitectura actual y dependencias

Expo consulta mediante JWT la API modular Java 17, que persiste en PostgreSQL 15. La API programa las descargas municipales y mantiene una referencia local al activo. El detalle lee el historial desde la base operativa. El diseño conserva la máquina de estados y la interfaz de los clientes existentes. [C4 y flujo de estados](architecture.md)

## 6. Alternativas consideradas

| Alternativa | Descripción | Ventajas | Inconvenientes / riesgos | Evidencia disponible |
|---|---|---|---|---|
| Ampliar el mapa existente frente a Crear una segunda aplicación municipal | Integrar indicadores en Expo. | Compartir permisos y filtros | Explicar el límite de marcadores | ADR-017 |
| Cloudinary frente a S3 en nube y MinIO local | Delegar almacenamiento y entrega. | Proveedor elegido por el equipo | Cuota y pruebas con proveedor real | ADR-019 |
| Sugerencia y confirmación humana frente a Fusión automática por distancia | El operador valida las coincidencias. | Distinguir averías próximas | Tiempo de revisión | Escenario de los dos semáforos (§3) |
| Servicios independientes con entrega HTTP reintentable desde una tabla de eventos pendientes frente a Servicios con un intermediario de mensajería | Persistir y entregar eventos tras confirmar la operación. | Recuperar tras fallos sin operar un intermediario | Entrega eventual y reintentos | Prueba de caída propuesta (§10) |

## 7. Diseño propuesto

### 7.1. Visión y diagramas C4

**Nivel 1 · Contexto.** El [diagrama de contexto del proyecto](architecture.md#2-c4--nivel-1-diagrama-de-contexto) sitúa a los actores y proveedores. El auditor investiga qué cambió y quién lo hizo. El operador decide qué reportes corresponden al mismo expediente.

**Nivel 2 · Contenedores propuestos.** El recuadro delimita los procesos y almacenes bajo responsabilidad de UrbanPulse. Cada flecha identifica al iniciador de la interacción.

```mermaid
flowchart LR
  P["Ciudadanía y personal municipal"] -->|Usa las vistas de su rol| UI
  subgraph UP["UrbanPulse · diseño objetivo"]
    UI["Cliente Expo · móvil y web"] -->|HTTPS · reportes, imágenes y paneles| API["API municipal · Spring Boot"]
    API -->|SQL · expedientes y eventos pendientes| DB[(PostgreSQL operativo)]
    API -->|HTTPS · contexto por lugar y fecha| CTX["Servicio de contexto · Spring Boot"]
    CTX -->|SQL · catálogo y observaciones| CDB[(PostgreSQL de contexto)]
    API -->|HTTPS · entrega de eventos y consultas del panel| AUD["Servicio de auditoría · Spring Boot"]
    AUD -->|SQL · escritura y análisis de eventos| ADB[(PostgreSQL de auditoría)]
  end
  API -->|HTTPS firmado · guarda y recupera fotos| IMG["Cloudinary"]
  CTX -->|HTTPS · descarga programada de activos| MAL["Open Data Málaga"]
  CTX -->|HTTPS · obtiene observaciones de estaciones| MET["AEMET OpenData"]
```

**Lectura del flujo.** Al cambiar el estado, la API confirma el expediente, su transición y el evento pendiente en la BD operativa. Después entrega el evento a auditoría. El panel del auditor puede ir por detrás del detalle operativo mientras queden eventos por entregar. Para una foto, el cliente habla solo con la API municipal y el proveedor recibe únicamente el archivo validado y un identificador opaco.

### 7.2. Interfaces y contratos

Rutas propuestas bajo /api. Se mantiene POST /incidents y su respuesta actual. Al registrar se crean reporte y expediente en una transacción. La sugerencia devuelve una referencia opaca a una coincidencia cercana y reciente de categoría compatible. El operador ve las candidatas y confirma con PUT /reports/{id}/incident indicando expediente y versión esperada. Repetir el mismo vínculo devuelve el mismo resultado. Una edición concurrente obsoleta devuelve 409.

Cada incidencia recibe en el alta un UUID inmutable generado por la API municipal. El campo aditivo `incidentUuid` viaja en el detalle, las peticiones y respuestas de enriquecimiento y cada evento de auditoría asociado a la incidencia. Contexto y auditoría lo persisten e indexan en sus bases. El ID de evento permite deduplicar entregas y el ID de correlación identifica una ejecución concreta. Una agrupación registra los UUID de origen y destino, permitiendo reconstruir rectificaciones posteriores.

Toda lectura REST masiva, pública o entre servicios, aplica paginación en el servidor. Esto incluye incidencias, reportes por expediente, candidatos, adjuntos, históricos, activos, observaciones y eventos. Se sigue ADR-016 con `page` desde cero, `size` de 20 por defecto y máximo 100, orden explícito y desempate por identificador estable. Cada respuesta incluye contenido y metadatos de página. Los permisos y filtros se aplican antes del recuento. Los detalles individuales y los resúmenes de cardinalidad fija tienen respuesta única.

GET /incidents/summary aplica los mismos permisos y predicados que el mapa antes de paginar. Devuelve total, desglose por estado, categoría y territorio (incluido «sin determinar») y horas medias desde creación hasta primera resolución para expedientes resueltos alguna vez. Una media sin observaciones se muestra como «sin datos». La fecha filtra por creación. El panel muestra cuántos marcadores se ven sobre el total y permite abrir el detalle.

POST /reports/{id}/images recibe una imagen multipart y una clave de idempotencia. Tras validación, sube desde el servidor a Cloudinary con entrega de tipo authenticated y devuelve el identificador de evidencia. GET /images/{id} verifica el permiso sobre el reporte y transmite los bytes desde la API con caché privada desactivada. La API obtiene la imagen mediante una petición firmada al proveedor. Errores previstos: 413 por tamaño, 415 por formato y 503 reintentable por almacenamiento indisponible. El aviso ya registrado sigue disponible.

La API pide al servicio de contexto activos por posición y observaciones por posición y fecha. El detalle muestra fuente, distancia, hora y frescura. El servicio de auditoría recibe eventos internos versionados con identificador único, expediente, secuencia, acción, actor, fecha UTC, origen y diferencias de campos permitidos. GET /audit/events pagina la cronología y GET /audit/summary agrega por periodo, acción y rol, con filtros de expediente y actor. El panel permite pasar de un recuento al detalle que lo explica.

### 7.3. Modelo y gestión de datos

La BD operativa conserva Incident como expediente y añade Report con ID, autor, texto, posición, fecha y expediente vigente. La asociación registra origen, destino, operador, motivo e instante. Al agrupar el último reporte de un expediente, este conserva su ID e historial como referencia al expediente principal y sale del cómputo operativo. Impedir ciclos y bloquear expedientes en orden de ID. Una rectificación añade un movimiento compensatorio. El ciudadano consulta únicamente sus reportes, sus fotos y el estado común. La ficha de otro informante queda protegida.

Attachment añade reporte propietario, asset_id y public_id de Cloudinary, versión, tipo verificado, tamaño y estado de carga. Contexto conserva activos por fuente e ID externo y observaciones por estación, variable e instante. Las incidencias guardan una referencia estable y una instantánea del contexto utilizado. La extracción mantendrá el catálogo municipal existente. Para el contexto de Fase 6 se seleccionan los dos conjuntos de la tabla siguiente. Para AEMET proponemos temperatura y precipitación observadas en la estación disponible más próxima, anteriores al aviso, mostrando unidad, intervalo de medida, estación e instante. Si faltan valores o exceden la antigüedad acordada se indica «sin observación válida».

| Dataset de Open Data Málaga | Recurso GeoJSON del catálogo | Datos normalizados y uso |
|---|---|---|
| Hidrantes | `/recursos/urbanismoEInfraestructura/equipamientos/da_hidrantes-4326.geojson` | ID de origen, posición y tipo HIDRANTE. Proponer el activo próximo en avisos de infraestructura de agua. |
| Semáforos acústicos | `/recursos/transporte/trafico/da_semaforosAcusticos-4326.geojson` | ID de origen, posición y tipo SEMAFORO. Identificar candidatos en avisos de accesibilidad y movilidad. |

La fuente y el ID externo identifican el activo entre descargas. La proximidad sirve para proponer candidatos al operador. [Catálogo de recursos municipal usado por UrbanPulse](../backend/src/main/java/com/example/urbanpulse/service/opendata/OpenDataCatalog.java)

Auditoría guarda eventos de creación, transición, edición, prioridad, asociación de activo o reporte, adjuntos, comentarios y acciones administrativas, con origen humano o de sistema. StatusChange continúa siendo el historial operativo inmutable. La auditoría importada identifica su procedencia y solo atribuye hechos que puedan acreditarse.

### 7.4. Fallos, concurrencia y resiliencia

Cada mutación operativa escribe su evento pendiente en la misma transacción. Un trabajador lo entrega con espera creciente, confirma recepción tras persistencia y reanuda pendientes después de reiniciar. Auditoría deduplica por ID, ordena por secuencia de expediente y alerta de huecos. La caída del auditor retrasa el panel sin perder la operación. La cola pendiente se supervisa por antigüedad y volumen.

Propuesta inicial de extracción: activos diariamente y AEMET cada hora, con frecuencia configurable según cuota y disponibilidad. Un único trabajo por fuente adquiere un bloqueo en BD, valida unidades y coordenadas, y publica por transacción. Una respuesta vacía o inválida conserva la última versión válida. El alta encola el enriquecimiento sin esperar a la red. Los adjuntos pendientes se reconcilian con el almacén tras una interrupción para retirar objetos huérfanos.

### 7.5. Seguridad

Crear AUDITOR por administración y revisar todas las reglas que hoy conceden acceso por ser distinto de CITIZEN. Proponer permisos explícitos: operador confirma agrupaciones, técnico consulta el panel municipal, auditor solo lee auditoría y administrador también la consulta. Denegar acceso directo a la ingestión externa de eventos. Autenticar las llamadas entre servicios. El escritor de auditoría solo puede insertar. Excluir credenciales, fotos, correos y texto libre de los índices analíticos. Validar firma de archivo y dimensiones, eliminar metadatos de ubicación de las imágenes y aplicar límites acordados antes de publicarlas.

### 7.6. Operación y despliegue

Dos procesos desplegables y dos BD PostgreSQL independientes además de la operativa. Separar usuarios, copias, restauración y migraciones. Usar imágenes versionadas, configuración y secretos por entorno, logs a stdout con ID de correlación y comprobaciones de disponibilidad. Medir frescura por fuente, fallos de subida y demora de auditoría. Los costes que debe aprobar el cliente son almacenamiento y transferencia de fotos, ejecución de los servicios y bases, copias y retención del historial.

Para la Fase 6 se extenderá a los tres servicios el entorno de [pruebas de carga](../perf/README.md). k6 ejecutará los escenarios de lectura y escritura. Micrometer instrumentará en cada servicio la latencia HTTP, errores y uso de conexiones. Prometheus recogerá las métricas de Actuator y recibirá las series de k6 mediante remote write. Grafana mostrará en el mismo intervalo el rendimiento percibido por el cliente, la saturación del servicio y la demora de ingesta o auditoría. Cada proceso emitirá logs estructurados JSON a stdout con instante UTC, servicio, operación, resultado, duración, identificador de correlación y, cuando proceda, incidentUuid. Los identificadores individuales se excluyen de las etiquetas métricas para limitar su cardinalidad.

Para estimar el coste de Cloudinary, medir imágenes por reporte, bytes por imagen y descargas por imagen con una muestra municipal. Contrastar la proyección mensual con el plan contratado antes de habilitar fotos. Explotación debe revisar también el retraso del evento pendiente más antiguo y el tiempo desde la última ingesta correcta de cada fuente. Los umbrales de aviso se acordarán con datos de la prueba piloto.

## 8. Decisiones y trade-offs

| Decisión propuesta | Beneficio | Coste / consecuencia | ¿Requiere ADR? |
|---|---|---|---|
| Extraer contexto y auditoría | Aislamiento de datos | Consistencia eventual y dos despliegues | Sí. Revisar ADR-001 y ADR-015. |
| Reportes vinculados y permisos explícitos | Trazabilidad por reporte | Migrar referencias y revisar permisos | Sí. Registrar modelo y revisar ADR-014. |
| Cloudinary y mapa compartido | Entrega gestionada y filtros compartidos | Dependencia de Cloudinary | Cubierto por [ADR-019](adr/019-cloudinary-evidencias.md) y ADR-017. |

El equipo deberá resolver los ADR propuestos que condicionen la entrega (011, 012, 015 y, para observabilidad, 018) antes de implementar las decisiones correspondientes.

## 9. Plan de implementación y migración

1. Validar alcance, permisos y cuestiones abiertas. Actualizar issues, ADR y C4 al aprobar las decisiones.
2. Ensayar migraciones aditivas en una copia. Añadir la columna UUID, asignar una vez un valor a cada fila existente, verificar unicidad y exigir valor obligatorio. Conservar la clave numérica para las rutas y relaciones existentes. Crear un reporte por incidencia histórica con su creador, fecha y adjuntos. Verificar recuentos, referencias e historial. Evitar el script de inicialización destructiva en bases pobladas.
3. Activar registro transaccional de eventos. Importar StatusChange con clave estable, reconciliar con la captura nueva y habilitar el panel auditor tras comprobar cobertura.
4. Copiar activos conservando correspondencia de IDs, comparar resultados de proximidad y cambiar de lector. Retirar el planificador previo tras activar el nuevo. Incorporar AEMET y probar una caída.
5. Habilitar fotos, revisión de duplicados y panel operativo por fases. Mantener rutas e IDs antiguos. Ante un fallo, desactivar la función afectada y conservar reportes, asociaciones y eventos para reanudar. Retirar estructuras anteriores solo después del periodo de verificación acordado.

## 10. Estrategia de verificación y evaluación

| Requisito | Prueba/experimento | Entorno y datos | Métrica / umbral | Evidencia esperada |
|---|---|---|---|---|
| RF07/08/15 | Sembrar 60 expedientes activos de una categoría y otros de otra. Filtrar en móvil y web. | CI y Expo con datos sembrados | 60 coincidencias y 50 marcadores | 60 coincidencias y 50 marcadores con el límite inicial. Contrastar agregados y media con SQL. |
| RF05 | Subir imagen válida, archivo adulterado y archivo sobre el límite. Intentar leer desde otra cuenta. | CI y cuenta Cloudinary de prueba | Cero lecturas indebidas | Solo la válida queda disponible para el titular y personal autorizado. Simular el proveedor en CI. En el entorno de pruebas de Cloudinary, intentar leer el original y una variante sin autorización y verificar que ambos quedan protegidos. |
| RF16 | Dos ciudadanos reportan un activo. Dos operadores intentan reagrupar a la vez. Rectificar después. | Dos cuentas y dos sesiones municipales | Un expediente activo tras agrupar | Dos reportes, un expediente activo tras agrupar, un conflicto para destinos incompatibles y trazabilidad tras rectificar. |
| RF22–24/26 | Simular datos repetidos, ausentes y fuente caída. Reiniciar y restaurar el proveedor. | Proveedores simulados y muestra real | Cero altas perdidas | Alta correcta, última lectura válida identificable, recuperación sin duplicados. Confirmar cobertura, unidades y cuotas con AEMET real. |
| RF02/12/18 | Cambiar estado y prioridad con auditoría caída. Restaurar y repetir una entrega. Probar todos los roles. | Servicios locales y cinco roles existentes más AUDITOR | Un evento por cambio confirmado | Un evento por cambio confirmado, secuencia completa, actor correcto y acceso al panel solo de auditor y administrador. |
| Migración | Restaurar copias en un entorno aislado y repetir la importación. | Copias aisladas de las tres bases | Cero referencias perdidas | Cada reporte anterior localizable por su ID y cada transición original reconciliada. Registrar diferencias y tiempos. |
| RC-02 | Crear, enriquecer, agrupar y reconstruir historial | Dos incidencias con UUID distintos | Mismo UUID por expediente en los tres servicios | Comparación de respuestas y eventos, incluidos UUID de origen y destino |
| RC-03 | Recorrer cada colección REST con filtros y permisos | CI con 205 elementos visibles estables por colección y size=100 | Páginas de 100, 100 y 5 sin omisiones ni repetidos | Prueba de contrato parametrizada y límite máximo verificado |
| RQ-01 | Repetir tres veces el perfil de carga documentado en perf/ | Entorno de carga con volumen, concurrencia y versión registrados | p95 y tasa de errores frente al objetivo de §4 | Informe k6, panel de Grafana y logs JSON del mismo intervalo |

En local y CI se comprobarán los contratos, permisos, migraciones y reintentos mediante datos controlados y fallos simulados. Solo el entorno cloud real permite validar el acceso efectivo a fotografías y variantes con la configuración de Cloudinary, las cuotas efectivas de AEMET y la latencia extremo a extremo con las redes y tamaños de instancia del despliegue. Se adjuntarán resultados por entorno al revisar la implementación.

## 11. Riesgos, hipótesis y cuestiones abiertas

| ID | Tipo | Descripción | Impacto | Acción y responsable |
|---|---|---|---|---|
| Q-1 | Pregunta | ¿Qué radio y ventana temporal sugieren duplicados por categoría? ¿Quién puede separar reportes y qué ocurre si ambos expedientes ya tienen trabajos en curso? | Falsas coincidencias y conservación del trabajo técnico. Ensayar con ejemplos municipales antes de activar la agrupación. | Ensayar agrupaciones · Operación |
| Q-2 | Pregunta | ¿Qué división territorial usar y se aprueba la definición de primera resolución? | Comparabilidad de indicadores, especialmente tras reaperturas. | Validar definiciones · Cliente municipal |
| Q-3 | Pregunta | ¿Qué cobertura meteorológica, distancia y antigüedad son admisibles? | Una estación distante puede describir mal las condiciones locales. Contrastar una muestra con fechas y barrios. | Revisar cobertura · Técnicos |
| Q-4 | Pregunta | ¿Qué formatos, tamaños, plazos de conservación, presupuesto y demora de auditoría se admiten? | Coste, privacidad, cuota y objetivos de servicio. Dimensionar después de medir una muestra. | Acordar límites y conservación · Cliente y responsables de explotación y privacidad |

## 12. Revisión y resultado

**Cuestión resuelta.** El equipo confirmó el cambio de Amazon S3 a Cloudinary para las fotografías. La visibilidad se comprobará con una cuenta de prueba siguiendo la [documentación de control de acceso de Cloudinary](https://cloudinary.com/documentation/control_access_to_media).

Pendiente de revisión del cliente y del equipo técnico. Registrar aquí fecha, revisores, objeciones, resolución por cuestión y enlaces a los ADR resultantes. La implementación y sus resultados corresponden a una entrega posterior.

## Checklist de aprobación

- [ ] Problema y alcance delimitados.
- [ ] Drivers y restricciones documentados, sin atribuir al enunciado requisitos inexistentes.
- [ ] Al menos dos alternativas comparadas o justificación de por qué no hay alternativas viables.
- [ ] Diagramas, datos y contratos coherentes.
- [ ] Fallos, seguridad, operación y costes considerados en proporción al cambio.
- [ ] Criterios de aceptación verificables y plan de pruebas reproducible.
- [ ] Riesgos y cuestiones abiertas explícitos.
- [ ] Revisión técnica realizada; ADR enlazados cuando corresponde.
