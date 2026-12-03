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

| Requisito | Prioridad del catálogo | Resultado verificable |
|---|---|---|
| RF07/08/15 | Must/Should/Should | Aplicar un filtro actualiza mapa e indicadores. El total incluye todas las coincidencias, incluso las que exceden el límite de marcadores. |
| RF05 | Should | Adjuntar una fotografía autorizada, recuperarla desde el detalle y rechazar un archivo de formato o tamaño indebido. |
| RF16 y ampliación del cliente | Could para sugerencias | Registrar a pesar de una sugerencia. Tras confirmar dos avisos, ambos conservan su autor y comparten expediente. |
| RF22/23/24/26 | Could/Could/Could/Must | Ver activo y observación fechada. Crear con ambas fuentes caídas y recuperar el contexto después. |
| RF02/12/18 y ampliación del cliente | Must | Reconstruir las transiciones y modificaciones con actor e instante. Solo ADMIN y AUDITOR acceden al análisis. |
| Restricción de aislamiento | Petición del cliente | Cada microservicio arranca con su propia base y credencial. Se puede restaurar una copia de cada base por separado. |

RF07 también prevé fechas, distrito y departamento. Proponemos añadir fechas en esta entrega y validar con el cliente la disponibilidad de distrito y departamento antes de comprometer esos filtros. El indicador territorial de RF15 requiere una territorialización fiable.

## 5. Arquitectura actual y dependencias

Expo consulta mediante JWT la API modular Java 17, que persiste en PostgreSQL 15. La API programa las descargas municipales y mantiene una referencia local al activo. El detalle lee el historial desde la base operativa. El diseño conserva la máquina de estados y la interfaz de los clientes existentes. [C4 y flujo de estados](architecture.md)

## 6. Alternativas consideradas

| Elección propuesta | Alternativa | Criterio y coste |
|---|---|---|
| Ampliar el mapa existente | Crear una segunda aplicación municipal | Reutiliza filtros, sesión y componentes móviles. Exige distinguir total filtrado y marcadores visibles. |
| Cloudinary | S3 en nube y MinIO local | El equipo ha elegido entrega de imágenes gestionada. Se pierde la posibilidad de validar el proveedor completo en local y habrá que medir consumo y transferencia. |
| Sugerencia y confirmación humana | Fusión automática por distancia | Dos averías contiguas pueden ser distintas. La confirmación reduce atribuciones erróneas y añade trabajo de revisión. |
| Servicios independientes con entrega HTTP reintentable desde una tabla de eventos pendientes | Servicios con un intermediario de mensajería | Ambos aíslan las bases. La primera opción evita operar un componente adicional y requiere controlar retrasos y reintentos. |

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

GET /incidents/summary aplica los mismos permisos y predicados que el mapa antes de paginar. Devuelve total, desglose por estado, categoría y territorio (incluido «sin determinar») y horas medias desde creación hasta primera resolución para expedientes resueltos alguna vez. Una media sin observaciones se muestra como «sin datos». La fecha filtra por creación. El panel muestra cuántos marcadores se ven sobre el total y permite abrir el detalle.

POST /reports/{id}/images recibe una imagen multipart y una clave de idempotencia. Tras validación, sube desde el servidor a Cloudinary con entrega de tipo authenticated y devuelve el identificador de evidencia. GET /images/{id} verifica el permiso sobre el reporte y transmite los bytes desde la API con caché privada desactivada. La API obtiene la imagen mediante una petición firmada al proveedor. Errores previstos: 413 por tamaño, 415 por formato y 503 reintentable por almacenamiento indisponible. El aviso ya registrado sigue disponible.

La API pide al servicio de contexto activos por posición y observaciones por posición y fecha. El detalle muestra fuente, distancia, hora y frescura. El servicio de auditoría recibe eventos internos versionados con identificador único, expediente, secuencia, acción, actor, fecha UTC, origen y diferencias de campos permitidos. GET /audit/events pagina la cronología y GET /audit/summary agrega por periodo, acción y rol, con filtros de expediente y actor. El panel permite pasar de un recuento al detalle que lo explica.

### 7.3. Modelo y gestión de datos

La BD operativa conserva Incident como expediente y añade Report con ID, autor, texto, posición, fecha y expediente vigente. La asociación registra origen, destino, operador, motivo e instante. Al agrupar el último reporte de un expediente, este conserva su ID e historial como referencia al expediente principal y sale del cómputo operativo. Impedir ciclos y bloquear expedientes en orden de ID. Una rectificación añade un movimiento compensatorio. El ciudadano consulta únicamente sus reportes, sus fotos y el estado común. La ficha de otro informante queda protegida.

Attachment añade reporte propietario, asset_id y public_id de Cloudinary, versión, tipo verificado, tamaño y estado de carga. Contexto conserva activos por fuente e ID externo y observaciones por estación, variable e instante. Las incidencias guardan una referencia estable y una instantánea del contexto utilizado. Proponemos mantener el catálogo municipal existente y destacar hidrantes para averías de agua y semáforos acústicos para movilidad. Para AEMET proponemos temperatura y precipitación observadas en la estación disponible más próxima, anteriores al aviso, mostrando unidad, intervalo de medida, estación e instante. Si faltan valores o exceden la antigüedad acordada se indica «sin observación válida».

Auditoría guarda eventos de creación, transición, edición, prioridad, asociación de activo o reporte, adjuntos, comentarios y acciones administrativas, con origen humano o de sistema. StatusChange continúa siendo el historial operativo inmutable. La auditoría importada identifica su procedencia y solo atribuye hechos que puedan acreditarse.

### 7.4. Fallos, concurrencia y resiliencia

Cada mutación operativa escribe su evento pendiente en la misma transacción. Un trabajador lo entrega con espera creciente, confirma recepción tras persistencia y reanuda pendientes después de reiniciar. Auditoría deduplica por ID, ordena por secuencia de expediente y alerta de huecos. La caída del auditor retrasa el panel sin perder la operación. La cola pendiente se supervisa por antigüedad y volumen.

Propuesta inicial de extracción: activos diariamente y AEMET cada hora, con frecuencia configurable según cuota y disponibilidad. Un único trabajo por fuente adquiere un bloqueo en BD, valida unidades y coordenadas, y publica por transacción. Una respuesta vacía o inválida conserva la última versión válida. El alta encola el enriquecimiento sin esperar a la red. Los adjuntos pendientes se reconcilian con el almacén tras una interrupción para retirar objetos huérfanos.

### 7.5. Seguridad

Crear AUDITOR por administración y revisar todas las reglas que hoy conceden acceso por ser distinto de CITIZEN. Proponer permisos explícitos: operador confirma agrupaciones, técnico consulta el panel municipal, auditor solo lee auditoría y administrador también la consulta. Denegar acceso directo a la ingestión externa de eventos. Autenticar las llamadas entre servicios. El escritor de auditoría solo puede insertar. Excluir credenciales, fotos, correos y texto libre de los índices analíticos. Validar firma de archivo y dimensiones, eliminar metadatos de ubicación de las imágenes y aplicar límites acordados antes de publicarlas.

### 7.6. Operación y despliegue

Dos procesos desplegables y dos BD PostgreSQL independientes además de la operativa. Separar usuarios, copias, restauración y migraciones. Usar imágenes versionadas, configuración y secretos por entorno, logs a stdout con ID de correlación y comprobaciones de disponibilidad. Medir frescura por fuente, fallos de subida y demora de auditoría. Los costes que debe aprobar el cliente son almacenamiento y transferencia de fotos, ejecución de los servicios y bases, copias y retención del historial.

Para estimar el coste de Cloudinary, medir imágenes por reporte, bytes por imagen y descargas por imagen con una muestra municipal. Contrastar la proyección mensual con el plan contratado antes de habilitar fotos. Explotación debe revisar también el retraso del evento pendiente más antiguo y el tiempo desde la última ingesta correcta de cada fuente. Los umbrales de aviso se acordarán con datos de la prueba piloto.

## 8. Decisiones y trade-offs

| Propuesta | Beneficio y compromiso | Tratamiento tras revisión |
|---|---|---|
| Extraer contexto y auditoría | Aislamiento exigido a cambio de consistencia eventual y nuevos despliegues | ADR que revise el alcance de ADR-001 y la propuesta ADR-015. Mantener ADR-004 y ADR-008. |
| Reportes vinculados y permisos explícitos | Trazabilidad y privacidad con migración de identidad y consultas | Registrar modelo y revisar ADR-014 para el rol auditor. |
| Cloudinary y mapa compartido | La integración de fotos añade una dependencia externa. El mapa reutiliza los filtros actuales. | [ADR-019](adr/019-cloudinary-evidencias.md) sustituye ADR-003. ADR-017 sigue vigente. |

El equipo deberá resolver los ADR propuestos que condicionen la entrega (011, 012, 015 y, para observabilidad, 018) antes de implementar las decisiones correspondientes.

## 9. Plan de implementación y migración

1. Validar alcance, permisos y cuestiones abiertas. Actualizar issues, ADR y C4 al aprobar las decisiones.
2. Ensayar migraciones aditivas en una copia. Crear un reporte por incidencia histórica con su creador, fecha y adjuntos. Verificar recuentos, referencias e historial. Evitar el script de inicialización destructiva en bases pobladas.
3. Activar registro transaccional de eventos. Importar StatusChange con clave estable, reconciliar con la captura nueva y habilitar el panel auditor tras comprobar cobertura.
4. Copiar activos conservando correspondencia de IDs, comparar resultados de proximidad y cambiar de lector. Retirar el planificador previo tras activar el nuevo. Incorporar AEMET y probar una caída.
5. Habilitar fotos, revisión de duplicados y panel operativo por fases. Mantener rutas e IDs antiguos. Ante un fallo, desactivar la función afectada y conservar reportes, asociaciones y eventos para reanudar. Retirar estructuras anteriores solo después del periodo de verificación acordado.

## 10. Estrategia de verificación y evaluación

| Requisito | Escenario reproducible | Criterio y evidencia |
|---|---|---|
| RF07/08/15 | Sembrar 60 expedientes activos de una categoría y otros de otra. Filtrar en móvil y web. | 60 coincidencias y 50 marcadores con el límite inicial. Contrastar agregados y media con SQL. |
| RF05 | Subir imagen válida, archivo adulterado y archivo sobre el límite. Intentar leer desde otra cuenta. | Solo la válida queda disponible para el titular y personal autorizado. Simular el proveedor en CI. En el entorno de pruebas de Cloudinary, intentar leer el original y una variante sin autorización y verificar que ambos quedan protegidos. |
| RF16 | Dos ciudadanos reportan un activo. Dos operadores intentan reagrupar a la vez. Rectificar después. | Dos reportes, un expediente activo tras agrupar, un conflicto para destinos incompatibles y trazabilidad tras rectificar. |
| RF22–24/26 | Simular datos repetidos, ausentes y fuente caída. Reiniciar y restaurar el proveedor. | Alta correcta, última lectura válida identificable, recuperación sin duplicados. Confirmar cobertura, unidades y cuotas con AEMET real. |
| RF02/12/18 | Cambiar estado y prioridad con auditoría caída. Restaurar y repetir una entrega. Probar todos los roles. | Un evento por cambio confirmado, secuencia completa, actor correcto y acceso al panel solo de auditor y administrador. |
| Migración | Restaurar copias en un entorno aislado y repetir la importación. | Cada reporte anterior localizable por su ID y cada transición original reconciliada. Registrar diferencias y tiempos. |

## 11. Riesgos, hipótesis y cuestiones abiertas

| Cuestión para validación | Impacto | Responsable propuesto |
|---|---|---|
| ¿Qué radio y ventana temporal sugieren duplicados por categoría? ¿Quién puede separar reportes y qué ocurre si ambos expedientes ya tienen trabajos en curso? | Falsas coincidencias y conservación del trabajo técnico. Ensayar con ejemplos municipales antes de activar la agrupación. | Operación |
| ¿Qué división territorial usar y se aprueba la definición de primera resolución? | Comparabilidad de indicadores, especialmente tras reaperturas. | Cliente municipal |
| ¿Qué cobertura meteorológica, distancia y antigüedad son admisibles? | Una estación distante puede describir mal las condiciones locales. Contrastar una muestra con fechas y barrios. | Técnicos |
| ¿Qué formatos, tamaños, plazos de conservación, presupuesto y demora de auditoría se admiten? | Coste, privacidad, cuota y objetivos de servicio. Dimensionar después de medir una muestra. | Cliente y responsables de explotación y privacidad |

## 12. Revisión y resultado

**Cuestión resuelta.** El equipo confirmó Cloudinary para las fotografías el 3 de diciembre de 2026. La visibilidad se comprobará con una cuenta de prueba siguiendo la [documentación de control de acceso de Cloudinary](https://cloudinary.com/documentation/control_access_to_media).

**Material de revisión.** Se ha conservado la plantilla del cliente y se han aplicado las guías docentes *Documentos de Diseño de Software* y *Del diseño de APIs REST a la arquitectura de sistemas cloud*, junto con el criterio de profundizar en las decisiones más costosas de revertir de [How to Write an Effective Software Design Document](https://refactoringenglish.com/excerpts/write-an-effective-design-doc/).

Pendiente de revisión del cliente y del equipo técnico. Registrar aquí fecha, revisores, objeciones, resolución por cuestión y enlaces a los ADR resultantes. La implementación y sus resultados corresponden a una entrega posterior.

## Checklist de aprobación

- [ ] Cliente valida inventario, alcance y prioridades.
- [ ] Operadores y técnicos validan agrupación, filtros, indicadores y contexto.
- [ ] Auditoría valida cobertura, acceso, retención y plazo de actualización.
- [ ] Equipo técnico revisa alternativas, contratos, migración, costes y pruebas.
- [ ] Se registran decisiones, responsables y resultado de la revisión.
