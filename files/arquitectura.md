# Arquitectura técnica — Decisiones y patrones

## Visión general

Sistema de microservicios desplegado en Google Cloud Platform. Cada secretaría tiene su propio servicio FastAPI independiente con su propia base de datos PostgreSQL. Un portal React unificado consume todos los servicios via un único API Gateway.

## Diagrama de capas

```
[Usuarios: funcionarios / ministro / ciudadanos]
          ↓ HTTPS
[Firebase Hosting — React SPA — CDN global]
          ↓ fetch() / axios
[GCP API Gateway — validación JWT, rate limiting, ruteo]
          ↓ HTTP interno
[Cloud Run — microservicios FastAPI]
    ├── svc-vivienda       → Cloud SQL db_vivienda
    ├── svc-infraestructura → Cloud SQL db_infraestructura
    ├── svc-territorial    → Cloud SQL db_territorial
    ├── svc-desarrollo     → Cloud SQL db_desarrollo + UTN API
    ├── svc-gasifera       → Cloud SQL db_gasifera
    └── svc-[transversales] → Firestore / Cloud Storage
          ↓ eventos
[Cloud Pub/Sub → BigQuery — dashboard ejecutivo]
```

## Decisiones de arquitectura registradas

### ADR-001: Database per service
**Decisión**: Cada microservicio tiene su propia instancia de Cloud SQL PostgreSQL.
**Razón**: Aislamiento de datos, deploys independientes, equipos pueden evolucionar sus schemas sin coordinar con otros.
**Consecuencia**: Los reportes ejecutivos se alimentan via eventos a BigQuery, no por joins entre bases.

### ADR-002: API Gateway como único punto de entrada
**Decisión**: GCP API Gateway delante de todos los microservicios.
**Razón**: Centraliza auth, logging, rate limiting. Los Cloud Run services no son públicos.
**Consecuencia**: Todo cambio de API pública requiere actualizar el spec OpenAPI del gateway y crear una nueva versión de config (las configs son inmutables).

### ADR-003: Permisos DB-first (revisado 2026-07-02)
**Decisión original**: JWT con custom claims `{role, secretaria}` — el backend leería el rol del token sin consultar la BD.
**Decisión implementada**: BD-first — tras validar el JWT (Firebase), se consulta `portal_usuarios` en Cloud SQL para obtener rol + secretarías asignadas al usuario. Los custom claims de Firebase no se usan para permisos.
**Razón del cambio**: El usuario requirió un panel de administración en React con Cloud SQL como fuente de verdad. A la escala del sistema (decenas de usuarios), el overhead de un SELECT por PK por request es despreciable (~5ms). La revocación de acceso es inmediata (no hay espera de expiración del JWT). El gateway no necesita conocer roles para enrutar.
**Consecuencia**: Los cambios de rol tienen efecto inmediato en el próximo request. Cada request autenticado hace un SELECT en `portal_usuarios`. Tabla `portal_usuarios` + `portal_usuario_secretarias` en `svc-vivienda` es el único lugar donde se gestionan permisos del nuevo portal. Los cambios de roles NO requieren renovación de token.
**Implementación**: `app/portal/` en svc-vivienda, tablas migración 0004. El `app/auth.py` hace la consulta DB después de validar el JWT; el lookup tiene try/except — si falla, el usuario recibe `role="invitado"` (sin acceso) en lugar de 500.

### ADR-004: Integración UTN via adapter service
**Decisión**: `svc-desarrollo` envuelve el sistema UTN con una capa adaptadora.
**Razón**: El sistema UTN es externo, su API puede cambiar. El adaptador aísla ese riesgo.
**Consecuencia**: Los datos de gestión de cooperativas (UTN) se sincronizan a BigQuery via Pub/Sub para el dashboard ejecutivo.

### ADR-005: Soft delete universal
**Decisión**: Todas las entidades tienen `deleted_at TIMESTAMP NULL`. Nunca se borra físicamente.
**Razón**: Trazabilidad y auditoría requerida en sistemas de gobierno.
**Consecuencia**: Todos los queries deben filtrar `WHERE deleted_at IS NULL` por defecto.

### ADR-006: svc-privada coexiste en proyecto GCP separado con BigQuery
> ⚠️ **SUPERSEDIDO por ADR-008 (2026-08-31).** Se decidió migrar `svc-privada` al monorepo sobre
> PostgreSQL (`db_privada`) y desmantelar `essential-haiku-482815-u4`. Este ADR se conserva como
> registro histórico; su razonamiento ("migrar implica riesgo sin beneficio inmediato") dejó de
> aplicar cuando el sistema pasó a requerir unificación de auth/CI-CD/operación, salir del proyecto
> GCP personal y habilitar la federación server-side de `resumen_territorial`.

**Decisión**: El sistema de gestión de demandas de la Secretaría Privada del Ministro (`svc-privada`) queda en su proyecto GCP original (`essential-haiku-482815-u4`) con BigQuery como BD. Se expone al nuevo API Gateway como backend externo.
**Razón**: El sistema tiene ~523 registros activos en producción. Migrar implica riesgo operativo sin beneficio inmediato. El API Gateway puede rutear cross-project sin necesidad de migración.
**Consecuencia**: `svc-privada` usa BigQuery (no PostgreSQL). El API Gateway necesita configuración IAM cross-project (Service Account del Gateway con `roles/run.invoker` sobre el Cloud Run externo).

### ADR-007: Módulo portal centralizado en svc-vivienda
**Decisión**: La gestión de usuarios del portal (roles, secretarías asignadas) vive en `svc-vivienda` como módulo `app/portal/`, no como un servicio separado.
**Razón**: Es el único servicio con Cloud SQL activo en producción al momento de implementar esta funcionalidad. Crear un servicio dedicado agrega complejidad operativa sin beneficio a la escala actual.
**Consecuencia**: `svc-vivienda` expone `/api/v1/portal/me` y `/api/v1/portal/admin/usuarios/*` además de sus rutas propias. Si en el futuro se decide separar, es un movimiento de módulo dentro del mismo patrón de código.

### ADR-008: Migrar svc-privada al monorepo (supersede ADR-006)
**Decisión**: Se construye `services/svc-privada/` como microservicio propio del monorepo, FastAPI + Cloud SQL PostgreSQL (base `db_privada` en la instancia compartida `ministerio-postgres`), y se migran las 12 tablas del dataset BigQuery `infra_gestion`. Al terminar el período de estabilización se desmantela el proyecto GCP personal `essential-haiku-482815-u4` (Cloud Run, BigQuery, OAuth client, frontend GitHub Pages, dashboard Looker). El contrato HTTP `/api/v1/privada/**` se mantiene byte-compatible; sólo se repunta el backend del API Gateway al nuevo Cloud Run.
**Razón**: Revierte ADR-006. El sistema pasó a requerir: unificación de autenticación/permisos con el portal (ADR-003/007), CI/CD y operación comunes, salir de un proyecto GCP de titularidad personal, y habilitar la federación server-side de `resumen_territorial` (ADR-016). El riesgo operativo de la migración se acota con un plan por fases, ETL verificable y cutover con rollback (ver `spec-migracion-svc-privada.md`).
**Consecuencia**: Un microservicio más con su base propia (ADR-001). Se elimina la configuración IAM cross-project del gateway. Detalle de fasado, ETL, cutover y decommission en `spec-migracion-svc-privada.md`. Las mejoras funcionales pedidas junto con la migración (categorías/programas/áreas editables, DAG de flujo, ficha de localidad, campos Ok Gobernador/Ok Ministro, Tablero nativo) se implementan como specs hijos **posteriores al cutover** y no forman parte de la migración-paridad.

### ADR-009: svc-privada usa el patrón panel-module, no el generic-core
**Decisión**: El código interno de `svc-privada` sigue el patrón de `app/cordon_cuneta/` / `app/informes/` de svc-vivienda: queries inline en `service.py` (sin `repository.py`), sin Pub/Sub, `log_audit` en toda escritura, y máquina de estados **laxa** (columna `estado VARCHAR` + `CHECK`, sin tabla de transiciones válidas ni validación de transición). Explícitamente **no** se porta el patrón generic-core de `app/expedientes/` (máquina de estados formal `TRANSICIONES_VALIDAS` + `publish_event`).
**Razón**: El sistema de gestiones de Privada es un ABM con historial de eventos, no un flujo de expediente con transiciones controladas. El sistema viejo nunca validó transiciones. Copiar el generic-core agregaría complejidad (repositorio, eventos Pub/Sub, máquina formal) sin requerimiento que lo justifique. El "Repository pattern obligatorio" de `CLAUDE.md` ya tiene esta excepción sancionada en `cordon_cuneta`/`informes`/`resumen_territorial`.
**Consecuencia**: `svc-privada` no publica eventos Pub/Sub. Correcciones al portar el sistema viejo: el lock optimista frágil (`WHERE fecha_ingreso = @old`) pasa a `updated_at` + `409`; `estado = FINALIZADA` sí setea `fecha_finalizacion` (bug del sistema viejo, se corrige y se backfillea en el ETL).

### ADR-010: Categoría, Programa y Área en svc-privada son tres catálogos editables independientes
**Decisión**: `priv_categorias`, `priv_programas` y `priv_areas` son tablas-catálogo con CRUD en runtime desde un panel de administración (mismo patrón que `viv_cc_estados`: PK bigint client-generada, `label`, `orden`, `activo`; `bg`/`text_color` sólo donde aporte). En el alta/edición de una gestión el usuario elige libremente de cada desplegable (con opción "+ nueva" inline); `priv_gestiones` gana FKs nullable `categoria_id`, `programa_id`, `area_id`. **No** hay tabla de mapeo obligatoria Categoría→Programa→Área (opcional/diferido: una "sugerencia" por categoría). El `DELETE` de un catálogo tiene guard de integridad → `409 {"code":"...EN_USO"}` contando referencias en `priv_gestiones`, en el historial y en el mapa de clasificación del informe.
**Razón**: El área pidió explícitamente que Programa y Área sean desplegables ampliables desde administración, no un mapa cargado. La clasificación actual del informe (`v_informe_cooperativas`) es por regex sobre `LOWER(detalle)` + `categoria_general_id` legacy — frágil; moverla a `categoria_id` estructurado es una decisión de integridad de datos con consecuencias de migración/backfill (ver RE-1 en el spec hijo).
**Consecuencia**: Migración `0002+` en `db_privada` agrega las 3 tablas + columnas + backfill desde `categoria_general_id`. La columna legacy `categoria_general_id` (y `tipo_gestion`/`canal_origen`) se conservan verbatim durante la migración-paridad; el spec hijo las supersede. Spec: `spec-privada-categorias-programas.md`.

### ADR-011: svc-privada tiene su propio priv_programas editable (no reusa viv_programas)
**Decisión**: El catálogo de programas de Privada es `priv_programas` en `db_privada`, con CRUD desde el panel de administración. No se importa ni se comparte `viv_programas` de svc-vivienda. La correlación con los programas de Vivienda (Córdoba Hogar, Mi Lugar, Cordón Cuneta) es string-keyed por `codigo`/`label`, sólo para agregación — nunca una FK entre servicios.
**Razón**: ADR-001 (database-per-service). `viv_programas` no tiene endpoint `POST` (sólo se siembra) ni concepto de `area`; reusarlo forzaría un camino de escritura cross-service. Fija la regla general "correlacionar programas entre servicios por string, nunca por FK".
**Consecuencia**: Puede haber `codigo` de programa que colisione o se solape con los de Vivienda — se documentan los códigos reservados y se normaliza `codigo` con unicidad. `POST /api/v1/privada/programas` restringido a `ROLES_TRANSICION` (no Operador) para acotar el sprawl de catálogo.

### ADR-012: Los datos de referencia territorial son propiedad de svc-privada, expuestos read-only vía gateway
> Superado parcialmente: `priv_geo_localidades` por ADR-026; la autoridad sobre intendente/partido por ADR-027.
**Decisión**: El padrón demográfico/electoral (`priv_localidades_info` ~551, `priv_departamentos_info` 26, `priv_geo_localidades` ~551) vive en `db_privada` y lo mantiene el UPSERT existente de Privada (sólo 4 campos editables: `habitantes`, `electores`, `intendente_jefe_comunal`, `partido_politico`; `tipo_localidad` y `color_semaforo` son read-only, cargados por un proceso Excel one-off). Otros servicios (p. ej. `resumen_territorial` en svc-vivienda) lo consumen **read-only** vía `GET /api/v1/privada/localidades-info` y `GET /api/v1/privada/departamentos-info`. No se crea un `svc-referencia` compartido ahora, ni se duplica la demografía en `db_vivienda`.
**Razón**: La demografía la usa hoy sólo Privada y mañana la ficha de localidad del panel transversal. Crear un servicio de referencia o duplicar la tabla es sobre-ingeniería a la escala actual. Dejar explícito que es fuente única de verdad evita que cada secretaría futura se arme su copia.
**Consecuencia**: `resumen_territorial` hace una llamada HTTP read-only a `svc-privada` para la ficha (no un join cross-DB). Riesgo de staleness de `color_semaforo`/`tipo_localidad` (nadie los refresca) — se documenta el procedimiento de recarga. Spec: `spec-resumen-territorial-ficha-localidad.md`.

### ADR-013: El flujo/DAG de una gestión se apoya en una tabla de derivaciones estructurada
**Decisión**: `priv_gestion_derivaciones` (append-only: `gestion_id`, `area_desde_id`, `area_hacia_id` → `priv_areas`, `estado`, `fecha`, `usuario`, `evento_id`, `origen` ∈ {`backfill`, `runtime`}, `confianza`) es la fuente del diagrama de flujo. `priv_gestiones_eventos` se conserva 1:1 como log de auditoría append-only. El histórico de derivaciones que hoy vive dentro de `gestiones_eventos.metadata_json` (`derivado_a` texto libre) se backfillea best-effort a la tabla estructurada, normalizando contra `priv_areas` + una tabla de alias, con `confianza` por fila y un nodo centinela "área desconocida". Los nodos del DAG son `priv_areas` (sembrada híbrido: valores distintos observados en `derivado_a`/`organismo_id` + curado a mano, editable en runtime).
**Razón**: No existe hoy ninguna entidad de flujo ni taxonomía de áreas; `derivado_a` es texto libre. Un DAG legible necesita un set de nodos estable. Parsear `metadata_json` en cada request no da nodos consistentes.
**Consecuencia**: `cambiar-estado`/`derivar` escriben una fila de derivación en la misma transacción. La UI muestra un badge "reconstruido" en los tramos de baja confianza. Spec: `spec-privada-flujo-derivaciones.md`.

### ADR-014: El Tablero de Privada se reconstruye nativo en React (se retira el iframe Looker Studio)
**Decisión**: `TableroPage.tsx` reemplaza el iframe embebido de Looker Studio (que lee BigQuery directo) por un dashboard React nativo sobre los endpoints `/api/v1/privada/informe/**`. No se mantiene ningún mirror de BigQuery.
**Razón**: El iframe Looker es la única dependencia del frontend con BigQuery; apagar BQ (ADR-008) lo rompe. Un mirror BQ (opción B) o retirar el tab (opción C) fueron descartados: el mirror arrastra un pipeline nuevo permanente, y el tab es funcionalidad activa que el área usa.
**Consecuencia**: El Tablero nativo es prerequisito del apagado de BigQuery (gate del decommission, no del cutover). Spec: `spec-privada-tablero.md`.

### ADR-015: La autenticación de svc-privada se unifica en portal_usuarios; la lectura cross-service va por endpoint interno IAM
**Decisión**: Los usuarios de Privada pasan a `portal_usuarios` (en `db_vivienda`) con la secretaría `"privada"` asignada. Se descartan las tablas propias `usuarios_roles`, `usuarios_eventos`, `usuario_modulos`, `cat_modulos` y el camino de autenticación Google-OAuth2 directo (queda sólo el flujo estándar del gateway con `X-Forwarded-Authorization`). Los roles del sistema viejo (`Admin`/`Supervisor`/`Operador`/`Consulta`) mapean 1:1 al portal, así que `svc-privada` **sí** reutiliza las tuplas compartidas `ROLES_LECTURA`/`ROLES_ESCRITURA`/`ROLES_ELIMINACION` de `app/auth.py` (a diferencia de `TecnicoDGV`/`Autoridad`). `svc-privada` lee `portal_usuarios` llamando `GET /internal/portal/usuarios/{email}` en `svc-vivienda` (endpoint IAM-only, sin prefijo `/api/v1`, SA de `svc-privada` con `roles/run.invoker`), **nunca** conectándose directo a `db_vivienda`.
**Razón**: Extiende ADR-003/ADR-007 a un segundo servicio. Un endpoint interno IAM evita acoplar `svc-privada` al esquema de `db_vivienda` y respeta database-per-service. Fija la regla "para leer datos de otro servicio, endpoint interno IAM, no conexión cross-DB".
**Consecuencia**: Se retiran del gateway los paths `/api/v1/privada/usuarios/**` y `/api/v1/privada/catalogos/modulos`; la gestión de usuarios de Privada pasa a `AdminUsuariosPage` del portal. **Condición**: si el relevamiento con el área revela usuarios con acceso a *sólo una parte* del sistema (uso real de `usuario_modulos`), se agrega un rol acotado estilo `TecnicoDGV` en vez del 1:1 puro — se registra como enmienda a este ADR.

### ADR-016: resumen_territorial pasa a federación server-side de Privada (supersede la decisión "plan B" de spec-resumen-territorial.md §3.3)
**Decisión**: Con `svc-privada` en el mismo proyecto GCP, `resumen_territorial` calcula las líneas de Privada en el servidor: `settings.privada_fetch_enabled = True`, llamando `GET /api/v1/privada/gestiones/rollup-territorial` (endpoint nuevo, rollup global por `(departamento, localidad)` sin `departamento` obligatorio) con el ID token de la SA de `svc-vivienda`. Se elimina la federación en el browser (`frontend/src/modules/resumen-territorial/api/privadaGestiones.ts`).
**Razón**: `spec-resumen-territorial.md §3.3` había resuelto federar en el frontend ("plan B") porque el `svc-privada` externo rechazaba el token de la SA y su endpoint exigía `departamento`. Ambos bloqueos desaparecen con el nuevo backend en el mismo proyecto + el endpoint de rollup. La federación server-side elimina la paginación N+1 en el navegador y la regla de visibilidad duplicada client-side.
**Consecuencia**: Cambia el modo de falla: una caída de Privada produce un snapshot parcial para todos hasta el próximo recálculo (antes era un aviso por-usuario). Se conserva la semántica de `generado_para_areas` y se deja el path browser detrás de un flag un release. Spec: `spec-resumen-territorial-ficha-localidad.md` (o enmienda v0.3.0 a `spec-resumen-territorial.md`).

### ADR-017: Corrección de `detalle` en gestiones de Privada — endpoint separado, evento auditado pero oculto del timeline de usuario
**Decisión**: `PATCH /api/v1/privada/gestiones/{id}/detalle` (nuevo, separado de `PATCH /gestiones/{id}`) permite corregir el campo `detalle` de una gestión directamente desde el panel general (`GestionesListPage.tsx`) para errores manuales de carga. A diferencia de `patch_gestion` (que emite `ACTUALIZA_DATO` por cada campo cambiado), esta corrección genera un evento de tipo `CORRECCION_DETALLE` — se persiste igual en `priv_gestiones_eventos` + `audit_log` (trazabilidad interna intacta), pero `listar_eventos` lo excluye explícitamente de la respuesta que alimenta el timeline de "Movimientos" del `GestionDetalleDrawer`. No dispara lógica de cambio de estado ni de negocio.
**Razón**: El área pidió que la corrección de errores de carga en `detalle` no "cuente" como una modificación de la gestión de cara al usuario — round-trip explícito con el usuario del sistema (2026-09-04) descartó la opción de no auditar nada en absoluto, precisamente porque este es un sistema de gestión de demandas de un ministerio y perder toda traza de una edición sería un riesgo de integridad/accountability mayor que el beneficio de UX. Se optó por la vía intermedia: auditado igual, invisible sólo en la vista pensada para el historial de negocio.
**Consecuencia**: `tipo_evento` en `priv_gestiones_eventos` no tiene `CHECK` (es `VARCHAR(60)` libre), así que agregar `CORRECCION_DETALLE` no requiere migración. El listado (`GET /gestiones`) ahora incluye `updated_at` en cada item (antes sólo estaba en el detalle) para poder pasar el lock optimista (`updated_at` + 409, mismo patrón que `cambiar_estado`/`patch_gestion`) desde una edición inline en la tabla, sin tener que pedir el detalle completo primero. Desplegado 2026-09-04: `svc-privada` revisión `svc-privada-00005-cfh` + gateway `ministerio-config-v20260904` + frontend en producción.
**Consecuencia (integridad histórica)**: la fila `CORRECCION_DETALLE` sigue siendo consultable a nivel de base de datos (o de una futura vista de auditoría admin) — nunca se pierde el valor anterior, sólo se filtra de la UI de negocio.

### ADR-018: Rebrand — "Ministerio de Cooperativas y Mutuales" pasa a ser "Secretaría General de Gobierno"
**Decisión**: El sistema deja de identificarse como "Ministerio de Cooperativas y Mutuales de la Provincia de Córdoba" y pasa a ser un servicio de la **Secretaría General de Gobierno**. Cambia el nombre visible en `LoginPage.tsx`, el header de `Layout.tsx`, y los metadatos de `index.html` (`<title>`, descripción, Open Graph/Twitter). Se actualiza también la documentación viva: root `CLAUDE.md`, `docs/files/CLAUDE.md`, `docs/files/README.md`, `docs/files/spec-infraestructura-gcp.md`, `docs/context/organigrama.md` (nodo raíz del árbol), `services/svc-vivienda/pyproject.toml` y el `info.title`/`description` de `infra/gateway/openapi.yaml`.
**Razón**: Decisión organizacional — el ministerio como entidad dueña del sistema deja de existir con ese nombre; la Secretaría General de Gobierno pasa a ser la titular. Es consistente con que el sistema ya era transversal a varias secretarías (Vivienda, Privada, y las `activa:false` de infraestructura/territorial/desarrollo/gasífera) — "Ministerio de Cooperativas y Mutuales" era, en rigor, el nombre de un área más, no del portal completo.
**Consecuencia**: Los identificadores técnicos (`ministerio-gateway`, `ministerio-api`, `ministerio-config-v*`, `ministerio-postgres`, prefijos `viv_*`/`priv_*`/`portal_*`, el subdominio `ministerio-gateway-3j5k00ma.uc.gateway.dev`, la URL `gestorcooperativo.web.app`) **no se renombran** — son recursos GCP/DNS ya provisionados y renombrarlos es un proyecto de migración aparte, no parte de este ADR. Documentos históricos/archivales (`presentaciones/*.html`, `docs/context/01_plan_de_trabajo.md`, `docs/context/idea_gral.md`, `docs/context/areas/**`, la copia guardada de la web del ministerio en `docs/context/estetica gobierno/`, y los dumps generados `estructura*.txt`) **tampoco se tocan** — son registro de lo que existía/se propuso en su momento bajo el nombre viejo, no documentación viva. Si en el futuro se decide renombrar los recursos GCP, requiere spec propio (migración de dominio/DNS + gateway host + posible downtime).

### ADR-019: Panel de notificaciones internas — módulo transversal en svc-vivienda
**Decisión**: Las alertas internas del sistema (fallos de sincronización, avisos operativos, novedades) se centralizan en un módulo transversal `app/notificaciones/` dentro de `svc-vivienda`, montado en `/api/v1/notificaciones` (sin prefijo `/vivienda`), con su frontend en `src/modules/notificaciones/` y una entrada de navegación top-level + una campana con contador en la barra superior. Modelo de datos: **feed global** (`portal_notificaciones`, una fila por evento) + **estado de lectura por usuario** (`portal_notificacion_lecturas`, sin fila = no leída); no hay bandeja por-destinatario. Cada notificación puede ser `global` / dirigida a un `rol` / dirigida a una `secretaria`; el filtro por visibilidad se aplica en la lectura (`Admin`/`Autoridad` ven todo), igual que `resumen_territorial`. La emisión se hace por `POST /internal/notificaciones` (IAM-only, no expuesto por el Gateway — mismo patrón que ADR-015) para jobs (Cloud Scheduler) u otros servicios; a futuro puede pasar a consumir eventos Pub/Sub. No hay alta desde la UI en v1.
**Razón**: Extiende ADR-007 a una tercera funcionalidad transversal — `svc-vivienda` es el único servicio con Cloud SQL activo, y crear `svc-notificaciones` (el sketch descartado de `docs/context/organigrama.md`) es sobre-ingeniería a esta escala. El feed global evita el fan-out por usuario del emisor; el estado de lectura por usuario es la única parte que sí es por-persona. Mantener la emisión detrás de un endpoint interno IAM desacopla "quién genera la alerta" de "quién la lee" y no requiere tocar el Gateway cada vez que un job nuevo quiera notificar.
**Consecuencia**: Dos tablas nuevas con prefijo `portal_*` (precedente: la funcionalidad transversal que además es adyacente a la identidad de usuario usa su propio prefijo, como `portal_usuarios`). Migración `0028`. El guard de borrado/baja lógica de notificaciones **no** existe en v1 (no hay UI de administración); si se agrega, debe considerar que un `destino_tipo` mal elegido sólo afecta visibilidad, no integridad. Email/push, dropdown de la campana y alta manual desde la UI quedan fuera de v1. Spec: `docs/files/spec-notificaciones.md`. Primer consumidor real, además de Cloud Scheduler: la vinculación Vivienda → Privada (ADR-020), que llama a `notificaciones_service.crear(...)` **en proceso** (no por HTTP — vive en el mismo servicio) para las alertas de "campos corregidos" / "pendiente de revisión".

### ADR-020: Primera escritura cross-servicio (Vivienda → Privada) vía endpoint interno IAM-only idempotente
**Decisión**: Al crear o editar un caso en los paneles DGV de `svc-vivienda` (Cordón Cuneta, Córdoba Hogar, Mi Lugar), el servicio llama de forma síncrona e inline (dentro de `crear_*`/`actualizar_*`, misma transacción) a un endpoint interno IAM-only nuevo de `svc-privada` — `POST /internal/privada/gestiones/sync` — que crea o vincula/sincroniza una gestión correspondiente. Es la primera vez que un servicio **escribe** en el otro por `/internal/**` (hasta ahora sólo había lecturas: `GET /internal/portal/usuarios/{email}` de ADR-015, `GET /internal/privada/rollup-territorial` de ADR-016). Tres restricciones de diseño hacen esto seguro sin transacción distribuida entre bases separadas (ADR-001):
1. **Best-effort desde el llamador**: la llamada nunca bloquea ni hace fallar el alta/edición del caso de origen — cualquier fallo se loguea y se registra en `viv_privada_sync_log` (tabla nueva en `svc-vivienda`), igual criterio tolerante que `resumen_territorial.fetch_privada_lineas` (ADR-016) pero en sentido push.
2. **Idempotencia por construcción**: `svc-vivienda` calcula `id_legacy = f"vivienda:{caso_tipo}:{caso_id}"` de forma determinística (sin ronda previa); `svc-privada` resuelve "¿ya sincronicé este caso?" con un único `SELECT` sobre `priv_gestiones.id_legacy` (`UNIQUE` desde la migración `0001`) — un reintento nunca duplica. El matching cuando no hay vínculo previo sigue el orden `nro_expediente` → `localidad+departamento` (sólo gestiones abiertas, sin `id_legacy` de otro caso); con 2+ candidatos ambiguos no se auto-vincula ni se crea nada (`PENDING_REVIEW`) — mismo riesgo de colisión ya documentado en ADR-016/`spec-resumen-territorial-ficha-localidad.md`.
3. **Escritura acotada (whitelist)**: el sync sólo puede tocar 7 campos "derivados" de la gestión (`categoria_id`/`programa_id`/`area_id`/`ministerio_agencia_id`/`ok_gobernador`/`ok_ministro`/`nro_expediente`, este último sólo si el caso lo tiene) — nunca `detalle`, `observaciones`, `urgencia`, `estado` ni nada que un operador de Privada haya cargado a mano.
**Razón**: Con svc-privada en el mismo proyecto GCP (post-migración, ADR-008), extender el patrón de endpoint interno IAM-only (en vez de Pub/Sub o un job batch) mantiene la propagación simple y sin infraestructura nueva, igual que ADR-016 lo hizo para la lectura. El volumen es bajo (altas manuales de operador, pocas por semana) — no justifica un bus de mensajería, y `svc-privada` deliberadamente no emite/consume Pub/Sub (ADR-009).
**Consecuencia**: El estado del vínculo vive enteramente del lado del llamador — `viv_privada_vinculos` (snapshot, 1 fila por caso, `(caso_tipo, caso_id)` sin FK real, mismo patrón polimórfico que `ChecklistTecnico.programa`/`entidad_id`) + `viv_privada_sync_log` (append-only, 1 fila por intento) en `svc-vivienda`, migración `0029`. `svc-privada` no modela "caso de Vivienda vinculado" — sólo guarda el `id_legacy` recibido. Un `ERROR` transitorio nunca degrada un vínculo que ya estaba `LINKED` (evita que un timeout puntual dispare una alerta de "revisión pendiente" sobre un caso que en realidad está bien vinculado). Las alertas al panel de notificaciones (ADR-019) sólo se emiten en dos casos: se corrigieron campos de una gestión ya vinculada (`destino_tipo=secretaria`, `destino_valor=privada`), o el caso queda `PENDING_REVIEW` — nunca por un `ERROR` transitorio. `ministerio_agencia_id="MIN_GOBIERNO"` confirmado 2026-09-14 contra el catálogo real (`docs/data/cat_ministerio_agencia.json`, volcado de `priv_cat_ministerio_agencia`). `services/cloudbuild.yaml` enciende `PRIVADA_SYNC_GESTIONES_ENABLED=true` por default en cada deploy de CI (mismo criterio que `_PRIVADA_FETCH_ENABLED`, ADR-016); el default en `config.py` sigue en `False` para dev/local. Spec: `docs/files/spec-vinculacion-vivienda-privada.md`.

### ADR-021: resumen_territorial federa una tercera área, Gasífera (mismo patrón que ADR-016)
**Decisión**: `resumen_territorial` agrega `svc-gasifera` como tercera fuente federada, replicando ADR-016 al pie de la letra: `settings.gasifera_fetch_enabled = True` + `svc_gasifera_internal_url` seteada → `fetch_gasifera_lineas()` llama a `GET /internal/gasifera/rollup-territorial` (nuevo, IAM-only, rollup por `(departamento, localidad)` sobre `gas_pit_acciones_territorio` — no incluye `gas_pit_obras`, mismo alcance acotado que el rollup de Privada, que tampoco trae todas sus tablas) con un ID token de la SA de `svc-vivienda`. Requiere el grant inverso al de ADR-015: `svc-vivienda@` con `roles/run.invoker` sobre `svc-gasifera` (ADR-015 ya tenía el sentido opuesto, `svc-gasifera@` invoker sobre `svc-vivienda`, para que Gasífera resuelva `portal_usuarios`).
**Razón**: El usuario pidió explícitamente que las obras/acciones de gas "matcheen" en Resumen Territorial. El matching territorial en todo el sistema (Vivienda y Privada) es por **texto normalizado** `(departamento, localidad)`, nunca por un id de catálogo geográfico (`viv_geo_localidades.id_geo`/`priv_geo_localidades.id_geo` existen pero no se usan como llave de join en ningún lado del pipeline actual) — replicar "el mismo patrón" significa seguir ese criterio, no introducir uno nuevo. `svc-gralgob` había dejado esta misma federación explícitamente fuera de alcance en su propio spec (`spec-sync-atp-compromiso-gobernador.md §12.8` y su sección "Fuera de alcance"), señalando que "requiere un ADR y spec propios" — este ADR es ese paso, para Gasífera.
**Consecuencia**: Mismo modo de falla que Privada (ADR-016): una caída de `svc-gasifera` produce un snapshot parcial (sin la línea de gas) hasta el próximo recálculo, nunca tumba el cómputo de Vivienda/Privada. `aggregations.py` gana `resumen_gasifera_estado`/`detalle_gasifera` (cerradas = `CUMPLIDO`, activas = `PENDIENTE`/`EN EJECUCIÓN`) y suma `"gasifera"` a `_AREA_ORDER`/`_PROGRAMA_ORDER`/`PROGRAMA_LABEL` — no requiere cambios en `filtrar_por_visibilidad` (ya filtra genéricamente por `area in secretarias_del_usuario`, y `"gasifera"` ya estaba en `SECRETARIAS_VALIDAS`). `services/cloudbuild.yaml` necesita `_GASIFERA_FETCH_ENABLED`/`_SVC_GASIFERA_INTERNAL_URL` nuevas (mismo criterio que las de Privada). Spec: `docs/files/spec-sync-gasifera-pit.md §15` (endpoint nuevo del lado Gasífera) + nota en `docs/files/spec-resumen-territorial.md` (tercera área federada).

### ADR-022: resumen_territorial federa una cuarta área, ATP/Gralgob (mismo patrón que ADR-016/ADR-021)
**Decisión**: `resumen_territorial` agrega `svc-gralgob` (módulo `atp`) como cuarta fuente federada, replicando ADR-021 al pie de la letra: `settings.atp_fetch_enabled = True` + `svc_gralgob_internal_url` seteada → `fetch_atp_lineas()` llama a `GET /internal/atp/rollup-territorial` (nuevo, IAM-only, rollup por `(departamento, localidad)` sobre `atp_compromisos` + `atp_cronograma_pagos`) con un ID token de la SA de `svc-vivienda`. Requiere el grant inverso al de ADR-015: `svc-vivienda@` con `roles/run.invoker` sobre `svc-gralgob` (ADR-015 ya tenía el sentido opuesto, `svc-gralgob@` invoker sobre `svc-vivienda`, para que Gralgob resuelva `portal_usuarios`).
**Razón**: El usuario pidió explícitamente que ATP "matchee" en Resumen Territorial, mismo pedido que ya había hecho para Gasífera (ADR-021). `svc-gralgob` había dejado esta federación fuera de alcance en su propio spec (`spec-sync-atp-compromiso-gobernador.md §12.9`, nota de "para más adelante") — este ADR es ese paso. A diferencia de Privada/Gasífera (badge derivado de un conteo por estado), ATP no tiene estados de catálogo: el badge (`resumen_atp_estado`) se deriva de cuánto del monto anunciado ya fue entregado según el cronograma de pagos (`Pendiente`/`Parcial`/`Pagado`), mismo espíritu (activo/mixto/cerrado) con una métrica distinta porque el dominio es distinto.
**Consecuencia**: Mismo modo de falla que Privada/Gasífera: una caída de `svc-gralgob` produce un snapshot parcial (sin la línea de ATP) hasta el próximo recálculo, nunca tumba el cómputo de las otras áreas. `aggregations.py` gana `resumen_atp_estado`/`detalle_atp` y suma `"gralgob"`/`"atp"` a `_AREA_ORDER`/`_PROGRAMA_ORDER`/`PROGRAMA_LABEL` — no requiere cambios en `filtrar_por_visibilidad` (ya filtra genéricamente por `area in secretarias_del_usuario`, y `"gralgob"` ya estaba en `SECRETARIAS_VALIDAS`). `services/cloudbuild.yaml` necesita `_ATP_FETCH_ENABLED`/`_SVC_GRALGOB_INTERNAL_URL` nuevas (mismo criterio que Privada/Gasífera). Spec: `docs/files/spec-sync-atp-compromiso-gobernador.md §13` (endpoint nuevo del lado Gralgob) + nota en `docs/files/spec-resumen-territorial.md` (cuarta área federada).

### ADR-023: Notificación cross-servicio en sentido inverso — gralgob/gasifera avisan a svc-vivienda cuando el sync detecta una fila nueva
**Decisión**: `svc-gralgob` (módulo `atp`) y `svc-gasifera` (módulo `gas_pit`) llaman, al final de `sync_from_sheet` (después de loguear la corrida, fuera del `SAVEPOINT` por fila), a `POST /internal/notificaciones` de `svc-vivienda` por cada fila que el `is_new` que ya calculaba cada `_upsert_*` marcó como nueva — nunca por una fila actualizada. Módulo nuevo `app/integrations/notificaciones_vivienda.py` en cada servicio, mismo patrón de ID token que `app/auth.py::_fetch_portal_user` (ADR-015) pero en sentido inverso: acá gralgob/gasifera son quienes llaman, no quienes son llamados. Reusa `settings.svc_vivienda_internal_url` (ya existe en ambos, sembrada para el lookup de `portal_usuarios`) — no hace falta una URL nueva, sólo un flag de activación propio, `notificar_fila_nueva_enabled` (mismo criterio que `privada_sync_gestiones_enabled`, ADR-020), para poder prender/apagar esto sin tocar la config de auth. Mensajes con `destino_tipo="secretaria"`, `destino_valor="gralgob"`/`"gasifera"` respectivamente, siempre citando localidad y departamento de la fila.
**Razón**: Es la primera vez que una notificación se origina en un servicio que no es `svc-vivienda` — hasta ahora `POST /internal/notificaciones` sólo lo llamaba Cloud Scheduler y, en proceso, la propia vinculación Privada (ADR-020). El punto de "fila nueva" ya estaba resuelto en el sync (`is_new`, ver ADR-021/ADR-022 y sus specs) — no hace falta inferirlo de nuevo ni agregar un flag al Sheet. Se dispara después del loop (no dentro del `SAVEPOINT` por fila) para no atarle latencia de red a cada fila del batch ni arriesgar que un fallo de notificación aborte el upsert de una fila válida.
**Consecuencia**: Ninguna migración nueva — todos los campos citados (`departamento`/`localidad`/`fecha_anuncio` en ATP; `departamento`/`localidad`/`accion` en gas_pit) ya existen como columnas. Gasífera sólo notifica desde la hoja "ACCIONES TERRITORIO" (`gas_pit_acciones_territorio`), nunca desde "MATRIZ" (`gas_pit_obras`) — el pedido original era específicamente sobre "obra de gas {acción}", que mapea al campo `accion` de esa tabla. Requiere el mismo grant IAM que ya usa ADR-015 (`svc-gralgob@`/`svc-gasifera@` con `roles/run.invoker` sobre `svc-vivienda`) — no es un permiso nuevo, es el mismo reusado para un endpoint distinto del mismo servicio destino. `services/cloudbuild.yaml` gana `_NOTIFICAR_FILA_NUEVA_ENABLED` (una sola substitución, misma env var en ambos servicios). De paso, los tres mensajes de notificación de la vinculación Privada (ADR-020) se reformularon para citar localidad y departamento explícitamente, por consistencia con estos dos nuevos. Specs: `docs/files/spec-sync-atp-compromiso-gobernador.md` y `docs/files/spec-sync-gasifera-pit.md` (sección nueva en cada uno).

### ADR-024: `viv_geo_localidades` se declara padrón territorial canónico transversal; `id_geo` pasa a ser la llave de join primaria en `resumen_territorial` (supersede parcialmente ADR-021/ADR-022)
**Decisión**: (1) `viv_geo_localidades` deja de tratarse como una tabla interna de `svc-vivienda` que otros servicios piden prestada y se declara el padrón territorial único de la plataforma — sigue viviendo físicamente en `db_vivienda` (sin costo de migración), pero su contrato de lectura/resolución se trata como API de plataforma. (2) Se agrega `viv_geo_alias_manual` (vinculación manual, centraliza lo que hoy vive hardcodeado en `AtpPage.tsx`) + `POST /internal/geo/resolver-localidades` (resolución batch IAM-only), que centralizan el matching hoy fragmentado en 4+ implementaciones. (3) `cordon_cuneta`/`cordoba_hogar` (además de `mi_lugar`, que ya tenía FK) pasan a resolver y persistir `localidad_id`/`match_tipo` en el momento de la escritura, in-process (misma base, sin llamada de red), en paralelo al texto libre existente — sin bloquear el alta si no hay match. `svc-gasifera`/`svc-gralgob` resuelven lo mismo en sync-time vía el endpoint interno (cross-DB, guardan `id_geo` como texto, no FK real). (4) `resumen_territorial.agrupar_por_localidad` agrupa primero por `id_geo` cuando ambos lados lo tienen resuelto, con fallback a texto normalizado (`candidatos_localidad`) para líneas sin `id_geo` — Privada queda en el fallback (padrón independiente, ADR-012) hasta que se resuelva la unificación de padrones (pendiente).
**Razón**: ADR-021 había registrado que "`id_geo` existe pero no se usa como llave de join en ningún lado del pipeline actual" porque en ese momento ningún módulo lo persistía de forma confiable. El usuario señaló que "localidad + departamento" es la unidad de análisis central de toda la plataforma — la razón de ser del sistema es centralizar información de distintas áreas a ese nivel — y pidió evaluar una solución robusta sin sobreingeniería. Con el mecanismo de resolución + alias ya necesario para Gasífera/Gralgob, extenderlo a CC/CH es casi gratis (mismo proceso, sin llamada de red) y cierra el problema de forma estructural en vez de solo detectarlo caso por caso.
**Consecuencia**: `resumen_territorial` se vuelve robusto a variantes de grafía nuevas en Vivienda/Gasífera/ATP automáticamente. Privada sigue matcheando solo por texto hasta que se decida si se unifica con `viv_geo_localidades` o se adopta como fuente única — esa decisión mayor (toca ADR-012) queda explícitamente fuera de este ADR. No se crea ningún servicio nuevo — si en el futuro se decide separar el padrón físicamente, el contrato HTTP ya existente amortigua el costo, siempre que el servicio futuro preserve los valores de `id_geo` actuales (si no, el costo es un remapeo puntual acotado, no un rediseño). Migraciones nuevas: `viv_geo_alias_manual` + `localidad_id`/`match_tipo` en `viv_cordon_cuneta`/`viv_cordoba_hogar` (con backfill best-effort de filas existentes) + `id_geo`/`match_tipo` en `gas_pit_acciones_territorio`/`gas_pit_obras_localidades`/`atp_compromisos`. Spec: `docs/files/spec-normalizacion-localidades.md`.

**Actualización 2026-09-29** (post-deploy): además de `normalize_departamento()` (colapsa abreviaturas como "General"/"Gral", desambigua homónimos por departamento) y de desactivar 7 filas de `viv_geo_localidades` confirmadas como duplicados internos del propio padrón, se cierra el último módulo sin resolución in-process — Mi Lugar pasa a resolver `localidad_id` server-side igual que CC/CH (antes aceptaba el valor del cliente sin validar) — y se agrega un mecanismo de notificación + log (`app/geo/service.py::resolver_lote`, feed de `app/notificaciones/` existente, sin frontend nuevo) para toda localidad que no resuelva, en cualquiera de las 5 fuentes. Un panel de asignación manual queda explícitamente pendiente para una entrega futura. Ver `spec-normalizacion-localidades.md` §4.10/§4.11/§9 (v0.4.0).

### ADR-025: `svc-datos-externos`, quinto microservicio — dueño de datos de referencia externos (censo/INDEC/transferencias fiscales), federa en `resumen_territorial` como quinta fuente
**Decisión**: se crea `svc-datos-externos`, microservicio nuevo con el mismo molde que `svc-gasifera`/`svc-gralgob` (FastAPI + Alembic + Cloud Run, base `db_datos_externos` en la instancia compartida `ministerio-postgres`, sin Cloud SQL propio). Alcance v1: carga única del Censo 2022 INDEC a nivel gobierno local (`ext_geo_censo`) y ETL mensual + disparo manual de transferencias automáticas a municipios/comunas desde `transparencia.cba.gov.ar` (`ext_transferencias` + `ext_transferencias_sync_log`), expuestos vía `GET /internal/datos-externos/rollup-territorial` (IAM-only). `resumen_territorial` lo federa como quinta fuente con `fetch_datos_externos_lineas()`, calcada de `fetch_gasifera_lineas` (mismo fail-open a `[]`, mismo par flag/URL). La resolución territorial reusa ADR-024 (`POST /internal/geo/resolver-localidades`) en vez de mantener una tabla de alias propia — primer servicio nuevo que nace ya apoyado en el padrón canónico en lugar de duplicar lógica de matching.
**Razón**: el usuario pidió rediseñar `resumen_territorial` como tablero de 3 niveles (Provincia → Departamento → Localidad) con KPIs demográficos/fiscales y focalización de ATP, lo que requiere datos (código INDEC, población censal, transferencias fiscales) que hoy no existen en ningún servicio. Se evaluaron y descartaron dos alternativas: sumar este dominio a `svc-vivienda` (ya es el módulo más grande del sistema; un scraper externo frágil compartiría blast radius de deploy con el panel de uso diario de DGV) y una capa analítica en BigQuery (el equipo ya se alejó de BigQuery dos veces — ADR-008, ADR-014 — y la escala de datos, cientos de localidades/miles de filas por año, no lo justifica). El costo de GCP se descartó explícitamente como factor: verificado contra el proyecto real que los 4 servicios existentes comparten una sola instancia `db-f1-micro`, el costo marginal de un quinto servicio se estima en ~$0.10–2/mes. La razón real para separarlo es operativa: aislar un scraper externo frágil (el sitio bloquea clientes automatizados) del resto de los servicios de negocio.
**Consecuencia**: mismo modo de falla que Privada/Gasífera/ATP — una caída de `svc-datos-externos` produce un snapshot parcial (sin población/transferencias) hasta el próximo recálculo, nunca tumba el cómputo de las otras áreas. Requiere los mismos grants cruzados que el resto (`svc-vivienda@` invoker sobre `svc-datos-externos`; `svc-datos-externos@` invoker sobre `svc-vivienda` para llamar a `resolver-localidades`, mismo sentido que ADR-015). `services/cloudbuild.yaml` gana `_DATOS_EXTERNOS_FETCH_ENABLED`/`_SVC_DATOS_EXTERNOS_INTERNAL_URL`. Tres huecos de datos quedan bloqueados sin gatear este ADR ni las Etapas 1-5 del rediseño: población 2010 (crecimiento intercensal), superficie/densidad, e indicadores de necesidad a nivel gobierno local (estos últimos sí gatean, específicamente, el panel secundario de Gini/necesidad-vs-programa de una etapa posterior). Spec: `docs/files/spec-resumen-territorial-tablero-v2.md` (approved v1.0.0).

### ADR-026: Una sola base oficial de localidades para toda la plataforma — Privada adopta el padrón de `svc-vivienda` como espejo de solo lectura
**Decisión**: Vivienda, Privada, Gral. de Gobierno, Gasífera y Resumen Territorial usan el mismo padrón oficial de localidades (`viv_geo_localidades`, ya declarado padrón único en ADR-024). `priv_geo_localidades` deja de ser un padrón independiente y pasa a ser un **espejo de solo lectura** sincronizado desde `svc-vivienda` (mismos `id_geo` y nombres); las gestiones de Privada persisten el `id_geo` oficial. Dos salvedades explícitas: (1) Gasífera y Gral. de Gobierno cargan desde planillas externas con grafías propias — se resuelven con el mapeo previo a la carga (`viv_geo_alias_manual`, ADR-024), el texto de la planilla se conserva; (2) los proyectos de Mi Lugar que son loteos nombrados por barrio de Córdoba Capital no matchean contra el padrón y quedan sin vínculo a propósito. Reemplaza la parte de ADR-012 que hacía a `priv_geo_localidades` fuente propia de Privada; `priv_localidades_info`/`priv_departamentos_info` (demografía) siguen siendo de Privada. Cierra la decisión que ADR-024 había dejado pendiente.
**Razón**: Decisión del usuario (2026-10-07): "localidad + departamento" es la unidad de análisis de la plataforma y todo por detrás tiene que apoyarse en el padrón oficial para que el dato sea consistente y no haya errores por mala escritura. Relevado ese día contra producción: Gasífera (193/195) y ATP (258/259) ya están vinculadas por `id_geo`; Privada (378/379) sólo se vincula por nombre al armar el rollup, sin persistirlo, y valida sus gestiones contra una copia que puede divergir. Se elige espejo y no consulta en línea a `svc-vivienda` para no atar la disponibilidad del formulario de gestiones a otro servicio, respetando database-per-service (ADR-001).
**Consecuencia**: `svc-vivienda` expone el padrón por un endpoint interno IAM-only; `svc-privada` suma un sync programado del espejo y una migración de datos de sus gestiones al `id_geo` y nombre oficiales (las que no matcheen quedan sin vínculo y se listan para revisión). El contrato `/api/v1/privada/**` no cambia de forma, sólo de valores (nombres e ids oficiales). Riesgo a medir antes de migrar: localidades del padrón de Privada sin equivalente en el oficial. **Implementado y en producción (2026-10-07)** — spec `docs/files/spec-privada-padron-oficial.md` (implemented, v1.3.0): espejo sincronizado a diario (Cloud Scheduler `sync-privada-padron-localidades`), 511 gestiones normalizadas en lote, y del lado de Vivienda el nombre guardado en Cordón Cuneta / Córdoba Hogar / Mi Lugar pasa a ser el oficial cuando hay vínculo (cambia `spec-normalizacion-localidades.md §2.6`). El padrón mismo quedó con grafía única en mayúsculas (migración `svc-vivienda` 0035). **Pendiente**: pantalla para vincular a mano las localidades nuevas que no resuelvan (`spec-privada-padron-oficial.md §7`).

### ADR-027: La autoridad del padrón político de localidades pasa a Gobierno (supersede parcialmente ADR-012)
**Decisión**: La fuente autoritativa de los datos políticos e institucionales por localidad (intendente o jefe comunal, partido, y los campos que hoy no tenemos: reelecto, contacto, legislador departamental y su partido) pasa a ser la planilla que mantiene el área de Gobierno y que alimenta el Looker "Tablero - Min. de Gobierno". El dato se incorpora por `svc-datos-externos`, vinculado por `id_geo` al padrón oficial (ADR-024/ADR-026). Reemplaza la parte de ADR-012 que hacía a `priv_localidades_info` fuente única de verdad de `intendente_jefe_comunal` y `partido_politico`. No cambia la propiedad de `priv_departamentos_info` ni de `tipo_localidad`/`color_semaforo`. Qué pasa con `habitantes` y `electores` (hoy editables en Privada; población ya viene del Censo en `ext_geo_censo`) queda a definir en el spec.
**Razón**: Decisión del usuario (2026-10-09), tras relevar el Looker de Gobierno: su padrón está más completo y más al día que el de Privada, que nadie refresca de forma sistemática (riesgo de staleness ya documentado en ADR-012). Tener dos padrones políticos editables en paralelo garantiza que diverjan.
**Consecuencia**: El contrato `/api/v1/privada/**` no cambia de forma (regla dura de ADR-008): los campos siguen existiendo, cambia de dónde sale su valor y deja de tener sentido editarlos desde Privada. El mecanismo concreto (espejo sincronizado como en ADR-026, o lectura federada) y el destino de la edición manual actual se definen en el spec. Datos sensibles: la planilla incluye teléfonos de contacto de intendentes — se restringe por rol y no se expone en rollups ni en exportaciones generales. **Nada se implementa hasta** tener acceso a la planilla y el spec aprobado. Spec: `docs/files/spec-datos-externos-tablero-gobierno.md` (draft).
**Actualización 2026-10-21 — primera parte implementada**: el padrón de Gobierno (pestaña `Intendentes` de "1. REGISTRO REUNIONES": intendente, reelecto, partido, continuidad, celular, foto, por `ID_LOC`) ya se sincroniza a `ext_gob_intendente` y se ve en el panel Político del Tablero de Gobierno, solo para `Admin` y `Autoridad` (`spec-datos-externos-fase6-politico.md`). Decisión del usuario: **por ahora conviven**; Privada no cambia. Paso siguiente pedido: cruzar los dos padrones y completar en cada uno lo que falte en el otro, en un spec propio que también decida espejo o federación. Legisladores siguen sin fuente.
**Actualización 2026-10-22 — mecanismo decidido e implementado (espejo)**: Gobierno es la autoridad; si le falta un dato, se usa el de Privada. `svc-datos-externos` arma el padrón combinado (`GET /internal/datos-externos/padron-politico`, IAM) y `svc-privada` lo adopta a diario (`POST /internal/privada/padron-politico/sync`, Cloud Scheduler `sync-privada-padron-politico`), guardando antes el valor original en `priv_localidades_info_respaldo`. La edición manual en Privada sigue disponible pero el sync la reemplaza donde Gobierno tiene dato. `habitantes`/`electores` no cambian. Spec: `spec-padron-politico-gobierno-privada.md` (implemented).

### ADR-028: `svc-datos-externos` pasa a tener paneles de negocio propios (amplía ADR-025)
**Decisión**: `svc-datos-externos` deja de ser un servicio sólo de ingesta + rollup interno y pasa a poder exponer paneles propios bajo `/api/v1/datos-externos/**`: primero de solo lectura sobre datos sincronizados desde las planillas de Gobierno, y como horizonte paneles **editables** que reemplacen esas planillas, empezando por las de información sensible. Modifica el alcance de ADR-025 y de `spec-resumen-territorial-tablero-v2.md §2.1`, que lo definían sin panel de negocio ni endpoints por gateway.
**Razón**: Decisión del usuario (2026-10-09). El objetivo es integrar en un solo sistema la información que hoy vive en el Looker "Tablero - Min. de Gobierno" y sus Google Sheets, y que las áreas carguen en el sistema en vez de mantener información sensible en planillas compartidas. Crear otro servicio para esto partiría un mismo dominio (datos de referencia y transferencias a municipios) en dos.
**Consecuencia**: El servicio necesita lo que hoy no tiene: autenticación de usuarios (mismo patrón que `svc-privada`/`svc-gralgob`: lookup IAM-only a `svc-vivienda`, ADR-015), paths en el gateway con su `options:` de CORS, roles y secretaría asignable en el portal, audit log en toda escritura y soft delete en las entidades editables. El scraper frágil de transferencias — la razón operativa por la que ADR-025 aisló el servicio — pasa a compartir deploy con paneles de uso diario; se mitiga si la coparticipación pasa a leerse de la planilla de Gobierno en vez del scraping. Cada panel requiere su spec aprobado; este ADR habilita el alcance, no implementa nada. Spec: `docs/files/spec-datos-externos-tablero-gobierno.md` (draft).

### ADR-029: ATP son dos planillas distintas, ambas en `svc-gralgob` — "ATP Compromisos Gobernador" y "ATP Interno Gobierno"
**Decisión**: Todo lo vinculado a ATP vive en `svc-gralgob`, porque ATP es responsabilidad de la Secretaría General de Gobierno. Se reconocen dos fuentes distintas que **no deben confundirse ni fusionarse**: (1) **ATP Compromisos Gobernador** — la planilla ya sincronizada (Sheet `1x3E73hlGwDPBiLc9fbQuWxWUxjaibs3glModHsxCMZM`, módulo `atp`, tablas `atp_compromisos`/`atp_cronograma_pagos`, `spec-sync-atp-compromiso-gobernador.md`); (2) **ATP Interno Gobierno** — una segunda planilla, de manejo discrecional/político de la Secretaría, que hoy no está en el sistema. La segunda entra como módulo y tablas propias dentro de `svc-gralgob`, con su propio panel, y es candidata prioritaria a dejar de cargarse en Google Sheets para cargarse sólo en el sistema.
**Razón**: Decisión del usuario (2026-10-09). Son dos procesos distintos del mismo dueño; mezclarlas en una tabla borraría la distinción entre lo anunciado por el Gobernador y lo que la Secretaría asigna por su cuenta. Según informó el área en reunión, los registros no se repiten entre una y otra.
**Consecuencia**: El "total ATP" de una localidad pasa a ser la suma de dos fuentes; la federación a `resumen_territorial` (ADR-022) deberá distinguirlas y el rollup sumar ambas sin doble conteo. **La no superposición es un dato informado por el área, no verificado**: el spec debe incluir un cruce de control (localidad + fecha + monto) al tener acceso a la segunda planilla, antes de sumar nada. ATP Interno es información sensible: visibilidad acotada por rol, fuera del carve-out de solo lectura vigente de `svc-gralgob` (requiere su propio spec aprobado). A confirmar con el área: si la página "ATP" del Looker (≈6.000 pagos) es exactamente esta segunda planilla. Spec: `docs/files/spec-datos-externos-tablero-gobierno.md` (approved) hasta que se abra un spec propio de ATP Interno.
**Actualización 2026-10-13 — la premisa de no superposición quedó refutada**: el encargado de datos del área informó que los compromisos del Gobernador se registran además en la base administrativa que alimenta ATP Interno, por lo que hay pagos repetidos entre las dos planillas y no tienen cómo identificarlos (elevó la consulta a la autoridad del área). La decisión se mantiene (dos fuentes, dos módulos, ambas en `svc-gralgob`), pero cambia la consecuencia: el "total ATP" de una localidad **no es la suma de las dos fuentes**. Hasta acordar una regla de identificación, se muestran por separado y sin total conjunto. Detalle en `spec-datos-externos-tablero-gobierno.md §3.3`.

### ADR-030: El tablero analítico de Vivienda lee en vivo de `db_vivienda`, no del snapshot de `resumen_territorial`
**Decisión**: El "Tablero analítico" de Vivienda (réplica del tablero que el área armó en base44 sobre el Excel exportado del Resumen Territorial) se sirve desde un endpoint propio en vivo, `GET /api/v1/vivienda/tablero-analitico`, en `svc-vivienda`. El armado de las líneas de Vivienda que hoy vive dentro de `resumen_territorial/service.compute_resumen_territorial` se factoriza en una función compartida (`resumen_territorial/lineas.lineas_vivienda`) que usan el snapshot y el endpoint nuevo. La única parte que usa los snapshots es la serie histórica (Tendencias), sobre una columna `kpis` precalculada en cada snapshot.
**Razón**: Decisión del usuario (2026-10-15), tras analizar si convenía consumir el snapshot. Las líneas de Vivienda del snapshot se calculan desde la misma `db_vivienda` (no hay salto entre servicios); pasar por el snapshot sólo agregaba hasta 30 min de atraso, áreas que el tablero descarta y acoplamiento entre dos pantallas. Factorizar mantiene una sola lógica.
**Consecuencia**: Un cambio en cómo se arma una línea de Vivienda impacta a los dos consumidores a la vez (deseado). El snapshot no cambia de forma. Spec: `spec-vivienda-tablero-analitico.md`.

### ADR-031: `svc-datos-externos` atiende consultas por entidad a IDECOR (Catastro) para Mi Lugar; el resultado se guarda en `svc-vivienda` (amplía ADR-025/ADR-028)
**Decisión**: La valuación fiscal y el valor de referencia de mercado de las parcelas de un proyecto de Mi Lugar se consultan a IDECOR (WFS público `idecor-ws.mapascordoba.gob.ar`) desde `svc-datos-externos`, mediante un endpoint IAM-only sin estado: `POST /internal/datos-externos/catastro/valuacion`, que recibe puntos y nomenclaturas. `svc-vivienda` lo llama y guarda el último resultado por proyecto en `viv_ml_valuacion_idecor`. Se actualiza en segundo plano al cambiar el proyecto, una vez por semana por Cloud Scheduler y con un botón manual. Esos valores son **solo referencia**: `valor_fiscal` sigue siendo de carga manual, y el valor de IDECOR solo llega a ese campo si el área lo copia y guarda.
**Razón**: Decisión del usuario (2026-10-19). Se validó contra datos reales que la suma de `Valuacion` de las parcelas coincide al centavo con el `valor_fiscal` que carga el área en 2 de 3 proyectos. La consulta va en `svc-datos-externos` por la misma razón de ADR-025: aislar las integraciones externas frágiles de `svc-vivienda`. El resultado se guarda en `svc-vivienda` porque el panel de Mi Lugar carga todo de una vez y filtra en el cliente, y no debe depender de otro servicio para listar. Es la primera consulta por entidad (no un sync por lotes) en `svc-datos-externos`.
**Consecuencia**: Una caída de IDECOR o de `svc-datos-externos` deja la sugerencia en "no disponible" o con su último valor bueno; nunca impide guardar un proyecto (fail-open). No hace falta un grant nuevo: `svc-vivienda@` ya es invoker de `svc-datos-externos`. Sí hace falta una config nueva del gateway, para el recálculo manual. Spec: `spec-mi-lugar-valor-fiscal-idecor.md`.

### ADR-032: Permisos del portal en tres niveles — rol, secretarías y áreas de acceso (reemplaza al rol `TecnicoDGV`)
**Decisión**: Los permisos del portal tienen tres niveles: **rol** (qué acciones: Admin, Supervisor, Operador, Consulta, Autoridad), **secretarías asignadas** (dónde) y **áreas de acceso** por secretaría, cada una con nivel **Ver** o **Editar** (qué pantallas). El permiso efectivo es el menor entre el rol y el nivel del área. Se controla en el backend (`require_area` / `require_edicion` en `app/auth.py`); el frontend lo replica para menús y botones (`src/shared/utils/permisos.ts`). El catálogo de áreas vive en código (`portal/schemas.AREAS_POR_SECRETARIA`); primera secretaría: Vivienda (CC, CH, ML, Checklist Técnico). El rol `TecnicoDGV` se elimina: sus usuarios pasan a Operador con el área Checklist en edición. Reemplaza la convención de tuplas locales con `TecnicoDGV` de `spec-checklist-tecnico-dgv.md §8`.
**Razón**: Decisión del usuario (2026-10-21). El área técnica necesita combinaciones —editar el Checklist y solo ver los paneles CC/CH/ML— que un rol por módulo no puede expresar sin multiplicar roles. El esquema sirve para las demás secretarías.
**Consecuencia**: Todo router nuevo de un panel declara su área. `svc-vivienda` pasa a controlar la secretaría en el backend (antes solo el rol; la secretaría se respetaba únicamente en el menú). Excepciones explícitas: Infraestructura y Supervisión siguen leyendo CC/CH/ML porque cargan comunicaciones ahí; `Autoridad` sigue viendo los tableros transversales de Vivienda sin tener la secretaría; Tablero de Gobierno y Resumen Territorial quedan fuera del esquema (Admin/Autoridad). `GET /internal/portal/usuarios/{email}` devuelve `areas` (aditivo); los demás servicios lo ignoran hasta que su secretaría tenga áreas. Spec: `docs/files/spec-portal-areas-de-acceso.md`.

### ADR-033: Agente conversacional en `svc-agente` con una capa analítica de solo lectura propia (`db_agente`) — excepción controlada a ADR-001
**Estado**: aceptado (2026-11-05, spec approved 1.0.0).
**Decisión**: El agente de consultas para funcionarios es un servicio nuevo, `svc-agente`, con su propia base `db_agente` en la instancia `ministerio-postgres`. Esa base tiene un schema `ag` de vistas materializadas curadas, todas con clave `id_geo` (ADR-024/026), que proyectan en solo lectura datos de las cinco bases operativas. La carga se hace con `postgres_fdw` (o, si no resulta viable, con un ETL horario) usando un usuario `agente_ro` por base con `SELECT` por columna. El agente consulta sólo esas vistas, con un rol `agente_llm` de solo lectura. El LLM es Claude vía Vertex AI. Etapa 1: chat web en el portal, solo `Admin`/`Autoridad`.
**Razón**: Decisión del usuario (2026-11-03). Las preguntas de los funcionarios cruzan programas de varios servicios por localidad o departamento, y un text-to-SQL no puede joinear entre bases separadas. Limitarse a llamar endpoints existentes reproduce la rigidez del prototipo `agente_gestiones_infraestructura`, descartado por eso. Una réplica en BigQuery suma costo e infraestructura que ADR-008 dejó de lado.
**Conflicto con ADR-001 (database-per-service), explícito**: `db_agente` lee de bases de otros servicios. Se acepta como excepción acotada: (1) es solo lectura y ningún servicio lee ni escribe a otro a través de ella; (2) los servicios dueños no dependen de ella y pueden cambiar su schema, y el costo de adaptar las vistas lo paga `svc-agente`; (3) los datos personales se excluyen por `GRANT`, no por instrucción al modelo; (4) no se habilita ningún otro consumidor de `db_agente` sin un ADR nuevo.
**Consecuencia**: Un cambio de schema en un servicio puede romper el refresco de las vistas: el refresco falla de forma visible (log + `ag_frescura`) y el agente sigue respondiendo con el último dato bueno, informando su fecha. El refresco agrega carga a la instancia compartida `db-f1-micro` (a medir en el spike). Los datos se envían a Vertex AI fuera de `southamerica-east1`, sólo agregados y sin datos personales. Spec: `docs/files/spec-agente-consultas.md`.

### ADR-034: Primera escritura del sistema en una planilla de Google — espejo de solo salida para Gobierno Abierto
**Estado**: aceptado (2026-11-16, spec approved 1.0.0).
**Decisión**: `svc-vivienda` escribe la pestaña **Vivienda** de la planilla de Gobierno Abierto con los pagos de los hitos de obra (anticipo financiero, avance físico 40/70/100) de CC, CH y ML, tomados del Checklist Técnico. La pestaña es un **espejo**: cada sincronización borra y reescribe el rango de datos desde `db_vivienda`, al instante después de cada `PATCH` de hito (best-effort, en segundo plano) y cada hora por Cloud Scheduler. El acceso es por ADC del service account de Cloud Run (`svc-vivienda@`), compartido como Editor en la planilla, con un cliente de scope `spreadsheets` separado del cliente de solo lectura.
**Razón**: Pedido de Gobierno Abierto (2026-11-16): el dato ya existe en el sistema y cargarlo a mano duplica trabajo. El espejo completo evita duplicados y refleja solas las correcciones de fechas.
**Consecuencia**: Hasta ahora el sistema solo leía planillas; esta es la excepción, acotada a planillas de salida que el sistema maneja. La pestaña no se edita a mano (los cambios manuales se pierden). Una falla de Google no afecta la carga de hitos; queda en `viv_gobabierto_sync_log` y la corrida horaria la corrige. Spec: `docs/files/spec-export-gobierno-abierto-vivienda.md`.

### ADR-035: Administración delegada por secretaría — usuarios y catálogos del Checklist (amplía ADR-032)
**Estado**: aceptado (2026-11-17, spec approved 1.0.0).
**Decisión**: La administración de usuarios puede delegarse por secretaría. Un `Supervisor` con el área `usuarios` de su secretaría en Editar da de alta, edita y desactiva usuarios **exclusivos de esa secretaría**, con roles hasta `Supervisor`. El backend limita el alcance en cada operación del portal; los usuarios con más de una secretaría, el borrado y la habilitación de nuevos administradores (otorgar el área `usuarios`) quedan para el `Admin`. Los catálogos del Checklist Técnico (estado del expediente, repartición, estado de ítem) pasan de solo `Admin` a `Supervisor` con el área `checklist` en Editar. Primera secretaría: Vivienda.
**Razón**: Pedido del usuario (2026-11-17). Vivienda necesita autonomía para sus altas sin poder afectar a otras secretarías, que comparten la tabla `portal_usuarios` (ADR-003/015).
**Consecuencia**: Amplía ADR-032 con un área de función (`usuarios`), excepción explícita a la decisión B5 de `spec-portal-areas-de-acceso.md`; `usuarios` no da acceso a ningún panel. Sin migración ni cambios del gateway (mismos paths `/portal/admin/usuarios` y `/checklist-tecnico/admin/...`). Spec: `docs/files/spec-portal-administracion-delegada.md`.

### ADR-036: La planificación de programas por localidad es dato de Privada (lectura IAM de los paneles de cada programa)
**Estado**: aceptado (2026-11-19, spec approved 1.0.0).
**Decisión**: La Secretaría Privada es dueña, en `db_privada`, de la planificación por (programa, localidad): prioridad, estado, OK del gobernador y valores de columnas configurables, con catálogos de prioridades, estados y columnas **por programa**, editables desde la propia pantalla (`priv_plan_*`). Los paneles de cada programa (CC, CH, ML en svc-vivienda; Gasífera; ATP) siguen siendo la fuente de verdad de lo que ya existe. svc-privada los lee server-side por IAM y nunca escribe en ellos. Para CC/CH/ML se agrega un único endpoint IAM-only de solo lectura en svc-vivienda (`/internal/planificacion/lineas`), sin tablas, migraciones ni escrituras. La prioridad por programa queda separada del semáforo político global (`priv_localidades_info.color_semaforo`), que sigue en solo lectura según ADR-012 hasta su propio spec. La "Visita del gobernador" pasa a tomarse de la planilla de visitas (`ext_gob_visita_gobernador`) y no de ATP, también en el Resumen Territorial (E5g).
**Razón**: Pedido del usuario (2026-11-19). Privada planifica hoy en planillas externas ("Cordón Cuneta OK", Córdoba Hogar), y el requisito es no impactar a svc-vivienda. El snapshot de `resumen_territorial` no sirve como fuente porque `filtrar_por_visibilidad` le saca a un usuario solo-Privada las líneas de Vivienda, y porque no trae la fecha de firma ni `ok_gob`.
**Consecuencia**: Primera lectura de svc-privada hacia svc-vivienda más allá del portal (ADR-015). `svc-privada@` necesita `run.invoker` sobre svc-vivienda, svc-gasifera y svc-gralgob. Acceso para Privada + Admin; Autoridad quedaba excluida a propósito, y desde 2026-11-24 (spec 1.5.0, a pedido del usuario) la ve en solo lectura, todos los programas. Spec: `docs/files/spec-privada-planificacion-programas.md`.

### ADR-037: Acciones en Territorio (tablero provincial en Vercel) como fuente externa de `svc-datos-externos`, vinculada a nuestras fuentes para no duplicar
**Estado**: aceptado (2026-11-24, spec approved 1.0.0).
**Decisión**: Las acciones y anuncios del tablero provincial "Acciones en Territorio" (`acciones-territorio.vercel.app`) se sincronizan a diario, en solo lectura, en un módulo nuevo `acciones_territorio` de `svc-datos-externos` (tablas `ext_at_*` en `db_datos_externos`), no en un servicio nuevo. Cada fila se guarda una vez (clave de identidad + ocurrencia, porque las acciones no traen id; `id` del origen para los anuncios), se actualiza en el lugar si cambia y se da de baja lógica si desaparece de una corrida completa. Las filas que ya tenemos de otra fuente (obras, FOCOM, préstamos del Fondo Permanente, acciones de gas, anuncios de Gobierno) se guardan **vinculadas** al registro existente y no se muestran ni se suman: la fuente propia sigue mandando. Cada acción se clasifica por relación (`ya_lo_tenemos`/`complementa`/`nuevo`/`revisar`) y por eje de gobierno (reglas por ministerio y tipo). Las credenciales del sitio viven en Secret Manager.
**Razón**: Pedido del usuario (2026-11-24). El sitio reúne lo que hacen todos los ministerios por localidad (≈ 20.000 filas que no tenemos). El cruce fila por fila mostró que 1.934 de 22.313 acciones y los 1.324 anuncios de Gobierno ya estaban en nuestras tablas: cargarlos de nuevo duplicaría totales. `svc-datos-externos` ya es el dueño de los datos externos de referencia (ADR-025/028) y ya alimenta el Tablero de Gobierno y el Resumen Territorial; un servicio nuevo sumaría otra base sobre una instancia con pocas conexiones.
**Consecuencia**: Primera fuente que se lee con usuario y contraseña de un sistema de terceros, no por ADC ni por IAM: depende de un usuario técnico que hay que pedir. Dos cambios chicos fuera del servicio: el resolvedor de localidades de svc-vivienda gana el parámetro `registrar_pendientes` (para no llenar la bandeja de pendientes con parajes) y svc-gasifera expone sus acciones por un endpoint IAM de solo lectura (`svc-datos-externos@` necesita `run.invoker`). La clave armada de las acciones es frágil ante correcciones del origen; se mitiga pidiendo un id estable. Spec: `docs/files/spec-datos-externos-acciones-territorio.md`.

## Sistema de roles del portal

| Rol | Descripción |
|-----|-------------|
| `Admin` | Acceso total — puede ver y editar todas las secretarías asignadas, eliminar registros, gestionar usuarios del portal |
| `Supervisor` | Puede ver, crear, editar y eliminar dentro de sus secretarías asignadas |
| `Operador` | Puede ver, crear y editar pero no eliminar |
| `Consulta` | Solo lectura |

**Roles fuera de la jerarquía** (no son un rango; son alcance acotado a un módulo). No se
agregan a las constantes compartidas de `app/auth.py` — cada router que los admite declara su
propia tupla local (patrón introducido en `spec-checklist-tecnico-dgv.md §8`):

| Rol | Alcance |
|-----|---------|
| `TecnicoDGV` | Sólo el módulo `checklist_tecnico` + el Tablero de `programas`, dentro de `vivienda` |
| `Autoridad` | Lectura consolidada cross-área en el módulo `resumen_territorial` (ve todas las áreas, igual que `Admin`). Puede además tener secretarías asignadas para los paneles operativos. Ver `spec-resumen-territorial.md §7` |

Los roles se almacenan en `portal_usuarios.rol` en Cloud SQL. Tras la migración de `svc-privada`
(ADR-008/ADR-015), los usuarios de Privada también viven en `portal_usuarios` con la secretaría
`"privada"` asignada y roles 1:1 con la jerarquía — Privada **no** es un rol acotado; reutiliza las
tuplas compartidas de `app/auth.py`.

Constantes en `app/auth.py`:
```python
ROLES_LECTURA    = ("Admin", "Supervisor", "Operador", "Consulta")
ROLES_ESCRITURA  = ("Admin", "Supervisor", "Operador")
ROLES_TRANSICION = ("Admin", "Supervisor")
ROLES_ELIMINACION = ("Admin",)
ROLES_ADMIN       = ("Admin",)
```

## Estructura de directorios por servicio backend

```
svc-{nombre}/
├── Dockerfile
├── pyproject.toml
├── alembic.ini
├── alembic/
│   └── versions/
├── app/
│   ├── main.py              # FastAPI app, middlewares, lifespan
│   ├── config.py            # Settings con pydantic-settings
│   ├── database.py          # Engine async, get_db()
│   ├── auth.py              # JWT validation + DB lookup de permisos
│   ├── audit.py             # Audit log middleware
│   └── {modulo}/
│       ├── __init__.py
│       ├── router.py        # APIRouter, endpoints
│       ├── models.py        # SQLAlchemy ORM models
│       ├── schemas.py       # Pydantic schemas (Request/Response)
│       ├── service.py       # Lógica de negocio
│       └── repository.py    # Queries a la base de datos
└── tests/
    ├── conftest.py
    └── test_{modulo}.py
```

## Estructura del frontend React

```
frontend/src/
├── App.tsx                  # Rutas y providers
├── pages/
│   ├── LoginPage.tsx
│   └── DashboardPage.tsx    # Panel central — filtra secretarías por permisos del usuario
├── shared/
│   ├── auth/                # Firebase auth (AuthContext, ProtectedRoute)
│   ├── api/                 # axios client con interceptores JWT
│   ├── components/
│   │   └── Layout.tsx       # Nav contextual por secretaría activa
│   └── hooks/
│       └── usePortalUser.ts # Hook react-query → GET /api/v1/portal/me
└── modules/
    ├── vivienda/            # Programas, Beneficiarios, Expedientes, Cordón Cuneta
    ├── privada/             # Gestiones (lista+drawer+modal), Tablero (Looker Studio)
    └── admin/
        └── AdminUsuariosPage.tsx  # CRUD de usuarios del portal (solo Admin)
```

## Convenciones de API REST

```
GET    /api/v1/{secretaria}/{recurso}           → listar (paginado)
POST   /api/v1/{secretaria}/{recurso}           → crear
GET    /api/v1/{secretaria}/{recurso}/{id}      → detalle
PUT    /api/v1/{secretaria}/{recurso}/{id}      → reemplazar
PATCH  /api/v1/{secretaria}/{recurso}/{id}      → actualizar parcial
DELETE /api/v1/{secretaria}/{recurso}/{id}      → soft delete

GET    /api/v1/{secretaria}/{recurso}/{id}/historial → audit log del recurso
GET    /api/v1/portal/me                        → perfil del usuario autenticado (rol + secretarías)
GET    /api/v1/portal/admin/usuarios            → admin: listar todos los usuarios
POST   /api/v1/portal/admin/usuarios            → admin: crear usuario
GET    /health                                  → health check (sin auth)
```

Parámetros de paginación estándar:
```
?limit=20&offset=0&order_by=created_at&order=desc
```

## Manejo de errores

```json
{
  "error": {
    "code": "RECURSO_NO_ENCONTRADO",
    "message": "El expediente solicitado no existe",
    "detail": "expediente_id=123 no encontrado en db_vivienda",
    "timestamp": "2025-01-15T10:30:00Z",
    "trace_id": "abc-123-def"
  }
}
```

Códigos de error propios (además de HTTP status):
- `AUTH_TOKEN_INVALIDO` — JWT inválido o expirado
- `PERMISO_INSUFICIENTE` — rol sin acceso al recurso
- `USUARIO_NO_REGISTRADO` — usuario Firebase válido pero sin entrada en `portal_usuarios`
- `RECURSO_NO_ENCONTRADO` — 404 tipado
- `VALIDACION_FALLIDA` — error de schema Pydantic
- `CONFLICTO_ESTADO` — operación inválida para el estado actual
- `EMAIL_DUPLICADO` — intento de crear usuario con email ya existente

## Eventos Pub/Sub

Todos los servicios publican eventos a tópicos de Pub/Sub para:
1. Alimentar BigQuery (dashboard ejecutivo)
2. Disparar notificaciones
3. Sincronización eventual entre servicios

Formato de evento:
```json
{
  "event_id": "uuid-v4",
  "event_type": "vivienda.expediente.creado",
  "service": "svc-vivienda",
  "timestamp": "2025-01-15T10:30:00Z",
  "actor": {
    "user_id": "uid-firebase",
    "role": "Operador"
  },
  "payload": { ... }
}
```

Naming de event types: `{secretaria}.{recurso}.{accion}`
