# Spec: Acciones en Territorio — sincronización desde el tablero provincial (Vercel)

**Estado**: approved
**Versión**: 1.0.3
**Responsable de spec**: Pedro Bonafe
**Última actualización**: 2026-11-30
**Servicio**: `svc-datos-externos` (módulo nuevo `acciones_territorio`)
**Toca además**: `svc-vivienda` (una opción del resolvedor de localidades, §4.4), `svc-gasifera` (un
endpoint IAM de solo lectura, §5.1), frontend (`tablero-gobierno`, `resumen-territorial`), gateway.
**Decisión de arquitectura**: ADR-037 (aceptado, `arquitectura.md`)
**Estado de implementación**: desplegado y **sincronizando** desde el 2026-11-30 (1.0.3), provisoriamente con el usuario personal `apastore` hasta que exista el usuario técnico (§11.1); falta la verificación visual.

## Changelog

- **1.0.3** (2026-11-30): sincronización prendida a pedido del usuario con las credenciales
  personales de `apastore` (las que se usaron para el relevamiento), **provisorias** hasta que el
  equipo del sitio cree el usuario técnico: secretos `acciones-territorio-usuario`/`-password`
  (solo `svc-datos-externos@` como accessor), `_EXTRA_SECRETS` y `_ACCIONES_TERRITORIO_SYNC_ENABLED=true`
  en el trigger, revisión `svc-datos-externos-00030`. Cambiar de usuario = nueva versión de los dos
  secretos (toma `latest` en el próximo deploy o revisión). Primera corrida diaria en prod: 16 min,
  566 pedidos, 0 reintentos por 429, estado `ok`; 22.313 acciones (= total del sitio) con
  relaciones nuevo 17.604 / complementa 2.672 / ya_lo_tenemos 1.853 / revisar 184, 1.703 sin
  localidad vinculada, 0 sin eje; 2.673 anuncios (1.347 nuevos, 1.326 ya los tenemos). Job semanal
  despausado y corrido una vez a mano. Acceso confirmado por el usuario: solo Admin y Autoridad.
- **1.0.2** (2026-11-30): deploy. (1) La migración pasa de `0012` a **`0014`** (`down_revision 0013`):
  Fondo Federal salió el 2026-11-26 como `0013` encadenada a `0011`. Aplicadas en prod antes del
  push: svc-vivienda `0048` (de los 22 alias entraron 5; los otros 17 ya existían de otras fuentes
  apuntando a la misma localidad, verificado uno por uno) y svc-datos-externos `0014` (25 reglas de
  eje, tablas vacías). (2) `cloudbuild.yaml`: la memoria pasa a `${_MEMORY}` (512Mi por defecto);
  el trigger `deploy-svc-datos-externos` pasa `_MEMORY=1Gi`. Cloud Run de svc-datos-externos con
  `--timeout=1800`. (3) `svc-datos-externos@` con `run.invoker` sobre svc-gasifera. (4) Gateway
  `ministerio-config-v20261130`. (5) Cloud Scheduler: `sync-acciones-territorio` (03:30
  Córdoba, deadline 1800 s, sin reintentos) **habilitado** aunque la sync esté apagada (responde
  503 sin tocar datos), porque `:run` sobre un job pausado falla con `FAILED_PRECONDITION` y el
  botón "Actualizar datos" lo marcaría como fallido; `sync-acciones-territorio-localidad`
  (domingos 04:00) **pausado** hasta prender la sync. (6) Secretos `acciones-territorio-usuario`/
  `-password` y `_EXTRA_SECRETS` del trigger: pendientes del usuario técnico; no se agregan antes
  porque `--set-secrets` con un secreto inexistente rompe el deploy. Backend `8f25174`, gateway
  `ddbc001` (panel.infra main).
- **1.0.1** (2026-11-24): correcciones técnicas al implementar (no cambian ninguna decisión del
  usuario). (1) `ext_gob_anuncio` se reemplaza completa en cada corrida de su planilla, así que
  eje/alcance/ámbito **no** van como columnas ahí (§3.5): todos los anuncios del sitio quedan en
  `ext_at_anuncio` y los de Gobierno con `relacion = ya_lo_tenemos` vinculados por `ascasu`. (2)
  Por la misma razón el vínculo guarda una **clave natural** (`vinculo_clave`: `id_obra|indec`,
  `id_focom|ocurrencia`, `indec|fecha|monto`, id de Gasífera, `ascasu`), no el `id` de la otra
  tabla, y se recalcula para **todas** las filas en cada corrida (§3.1, §5.1). (3) El filtro
  territorial sigue la convención del Tablero: `codigo_indec` (puente `ext_gob_localidades`) y
  `departamento` normalizado (`RIO CUARTO`); una sola ruta `.../acciones-territorio/{seccion}`
  (§7). (4) Operación: Cloud Run de svc-datos-externos hoy corta a 300 s → `--timeout=1800`; pico
  de memoria medido 306 MiB → se recomienda 1 GiB (§4.1). (5) La federación de conteos al snapshot
  de `resumen_territorial` (§7, último párrafo) queda para una etapa siguiente: la Ficha de
  Localidad lee directo del endpoint del Tablero. Implementado: backend `956203d`/`2d6b360`/
  `1913970`/`767429e` (rama `acciones-territorio` de panel.backend), gateway `ddbc001` (panel.infra),
  frontend `7ae7b67` (panel.front). Verificado contra Postgres 15 descartable con las 22.313 filas
  reales: primera corrida 22.313 altas; segunda sin altas, bajas ni cambios; un estado cambiado =
  1 actualización + 1 historial; 100 % de las acciones con eje.
- **1.0.0** (2026-11-24): aprobada por el usuario sin cambios, con autorización para implementar.
  Las siete reglas de eje marcadas `propuesta` (§6.2) se aceptan como están (`validada = true`,
  `fundamento` sigue diciendo `propuesta` para que el área pueda revisarlas).
- **0.1.0** (2026-11-24): primera versión. Relevamiento de solo lectura del sitio con un usuario
  de rol `consulta` y cruce fila por fila contra las tablas de producción (`db_datos_externos`,
  `db_gasifera`, lectura autorizada por el usuario). Decisiones del usuario ya incorporadas:
  no repetir lo que ya tenemos (§5), detalle y comentarios expandibles al clic (§8), montos
  visibles con su moneda (§8), acciones y anuncios en esta misma etapa, clasificados (§6).

## 0. Alcance

`https://acciones-territorio.vercel.app/` ("Acciones en Territorio — Provincia de Córdoba") es el
tablero de gestión provincial donde los ministerios cargan lo que hacen en cada localidad. Trae
información que nos falta (Educación, Bioagroindustria, Salud, Desarrollo Social, Producción,
Boleto Educativo, entregas fechadas del Fondo Permanente, etc.).

Esta spec define cómo:

1. Sincronizar **todas** las acciones y anuncios, una vez por día, en solo lectura.
2. **No repetir** lo que ya tenemos de otras fuentes (obras, FOCOM, préstamos del Fondo
   Permanente, acciones de gas, anuncios de Gobierno): esas filas se vinculan al registro que ya
   existe, no se muestran ni se suman dos veces (§5).
3. Actualizar en el lugar lo que cambia (estado, avance, comentarios) y dar de baja lo que
   desaparece, sin duplicar (§4.3).
4. Clasificar cada fila por **relación con lo que tenemos** y por **eje de gobierno** (§6).
5. Mostrarlo localidad por localidad en la Ficha de Localidad y en el Tablero de Gobierno (§8).

**Fuera de alcance**:
- Escribir en el sitio de Vercel (solo lectura, siempre).
- Exportaciones del sitio (`/api/exportar/xlsx|pdf-datos`): el usuario de consulta solo puede
  exportar hasta 3 localidades y no hace falta.
- Corregir datos del origen. Los errores que encontremos se reportan al equipo del sitio (§11).
- Pantalla de edición de las reglas de eje: en esta versión las reglas se siembran por migración
  (§6.2); una pantalla de administración queda para una versión posterior.

## 1. Fuente relevada (2026-11-24)

### 1.1 Acceso

- App Next.js en Vercel. Login propio: `POST /api/auth/login` con JSON `{usuario, password}`;
  responde `{ok, siguiente}` y deja la cookie de sesión `__Host-sesion`.
- **Exige `Origin` y `Referer` del propio sitio** (sin ellos responde 403 "Origen no permitido").
- **Limita la velocidad**: responde 429 "Demasiados pedidos" si se pide rápido. A una página cada
  1,5 s la descarga completa anduvo sin cortes (≈ 500 pedidos, ≈ 15 min).
- `GET /api/sesion` informa rol, área y alcance. El usuario usado es rol `consulta`, área
  "Secretaría de Gobierno", sin restricción de departamentos (ve toda la provincia).
- El login dice "Usá tu usuario personal" (§10, §11).

### 1.2 Endpoints de datos (todos `POST` con JSON salvo indicación)

| Endpoint | Cuerpo | Respuesta |
|---|---|---|
| `GET /api/opciones` | — | catálogos: 26 departamentos, 1.565 localidades (`"NOMBRE, DEPARTAMENTO"`), 21 ministerios, 4 estados, 103 tipos, con cantidades |
| `/api/acciones/consulta` | `{filtros}` | KPIs, agrupación por ministerio, mapa por departamento (conteos y montos), facetas |
| `/api/acciones/filas` | `{filtros, orden?, pagina, porPagina: 50}` | `{filas, total, pagina, porPagina}` |
| `/api/anuncios/consulta` | `{territorio, filtros}` | KPIs, por estado, mapa, facetas, `actualizado` |
| `/api/anuncios/filas` | `{territorio, filtros, orden?, pagina, porPagina: 50}` | `{filas, total, pagina, porPagina}` |

`filtros` de acciones: `{departamentos: [], localidades: [], ministerios: [], estados: [], tipos: [],
texto: "", incluirDepartamentales: true}`. `territorio` de anuncios:
`{departamentos: [], localidades: []}`.

### 1.3 Acciones — 22.313 filas

Una fila por acción y localidad. Totales del propio sitio (para la verificación, §9): 22.114
acciones, 21 áreas, $ 8.651.330.478.705 ARS, conteos y montos por departamento.

| Campo origen | Con valor | Notas |
|---|---|---|
| `Fecha` | 15.557 | tres formatos: `AAAA-MM-DD HH:MM:SS`, `DD/MM/AAAA`, año solo |
| `Departamento` | 22.313 | mayúsculas, sin tildes, 26 valores (coinciden con el padrón) |
| `Localidad` | 22.313 | 1.307 valores; 446 filas `TODO EL DEPARTAMENTO` |
| `Localidad_Departamento` | 22.313 | `"NOMBRE, DEPARTAMENTO"` |
| `Ministerio` | 22.313 | 21 valores |
| `Tipo` | 21.730 | 104 valores |
| `Acción` | 22.257 | hasta 349 caracteres |
| `Detalle de la acción` | 18.865 | texto libre, hasta 1.394 caracteres |
| `Comentarios` | 14.288 | texto libre, hasta 5.752 caracteres |
| `Estado` | 22.313 | CUMPLIDO 19.052 · EN EJECUCIÓN 2.804 · PENDIENTE 243 · PLANIFICADO 214 |
| `Monto Inversión` | 13.136 | texto `"$2.062.082"` |
| `Moneda` | 22.313 | ARS 22.308 · USD 5 |
| `AVANCE`, `AUTORIZADA`, `TIPOLOGÍA`, `FECHA INICIO`, `FECHA FIN` | 747–1.131 | solo Infraestructura |

- **No hay identificador por acción.** Las columnas vacías no vienen en la fila (hay que tolerar
  claves ausentes).
- **1.037 filas son idénticas en todas las columnas** a otra fila (989 grupos). Aun con todos los
  campos menos estado y comentarios quedan 2.277 choques. Ver §4.2.

Ministerios: Gobierno 4.334 · Educación 4.033 · Bioagroindustria 3.410 · Economía y Finanzas
1.578 · Desarrollo Social 1.184 · Salud 1.173 · Infraestructura 1.131 · Producción 999 ·
Vinculación Comunitaria 846 · Sec. General de la Gobernación 828 · Cooperativas y Mutuales 670 ·
Agencia Córdoba Deportes 481 · Seguridad 345 · Agencia Córdoba Joven 289 · Hábitat 279 ·
ProCórdoba 234 · Ambiente 146 · Justicia y Trabajo 123 · Agencia Córdoba Turismo 107 · APROSS 73 ·
UPC 50. Cordón Cuneta, Córdoba Hogar y Mi Lugar **no** aparecen.

### 1.4 Anuncios — 2.666 filas

Recorridos, presentaciones, aperturas de sesiones legislativas, discursos. Campos: `id` (entero,
**estable y único**), `fecha`, `anio`, `ambito` (LOCAL 2.367 · PROVINCIAL 289 · DEPARTAMENTAL 10),
`anuncio` (hasta 600 caracteres), `detalle` (433 con valor), `estado` (CUMPLIDO · EN EJECUCIÓN ·
PENDIENTE), `estadoDesagregado` (24 valores: Pagado, Firmado, Espera de documentación, …),
`fuentesAnuncio` y `fuentesSeguimiento` (listas de URLs de prensa), `ministerio` (23), `eje` (5),
`alcance` (Local · Provincial · PIT).

**La fila no trae la localidad.** Se obtiene filtrando por territorio: probado el 2026-11-24 con
Villa María, el filtro por localidad devuelve 30 anuncios, entre ellos los 12 que ya tenemos de
esa localidad; el filtro por departamento también funciona (115 en General San Martín). Ver §4.5.

### 1.5 Localidades contra el padrón oficial

Cruce con las reglas de `app/geo/matching.py`, **sin** la tabla de alias (lectura de
`GET /internal/geo/padron`, 546 localidades, 539 activas):

| Resultado | Localidades origen | Acciones |
|---|---|---|
| Coincide exacto | 482 | 21.027 (85,2 %) |
| Sin coincidencia | 935 | 3.393 (13,7 %) |
| Mismo nombre, otro departamento | 147 | 247 (1,0 %) |
| Ambigua | 1 | 13 |

- Las faltantes con más acciones (General Levalle, Huanchilla, Nicolás Bruzzone, Las Peñas Sud,
  Colonia Barge, O'Higgins, La Carolina El Potosí, Villa Río Icho Cruz, Paso del Durazno) **ya
  tienen alias manual** en producción: con el resolvedor real el porcentaje sube.
- Otras son grafías: San Marcos Sierras, Cruz Caña, Corral de Bustos Ifflinger, Miramar de
  Ansenuza, Costasacate → alias nuevos (§4.4).
- 686 de las 935 tienen una o dos acciones: son parajes. Quedan a nivel departamento (§4.4).
- "Mismo nombre, otro departamento" son casi siempre **homónimas** (Santa Catalina de Totoral ≠
  Santa Catalina de Río Cuarto): nunca se vinculan automáticamente.
- 468 de las 539 localidades activas del padrón tienen al menos una acción.

## 2. Cruce con lo que ya tenemos (2026-11-24)

Cruce fila por fila contra copias de solo lectura de producción. Resultado sobre las 22.313
acciones:

| Relación | Filas | Regla de coincidencia | Contra |
|---|---|---|---|
| **Ya lo tenemos** | **1.934** | | |
| Obras | 816 | misma localidad y nombre igual, casi igual (similitud ≥ 0,85) o contenido uno en otro | `ext_gob_obra` |
| Préstamos del Fondo Permanente | 508 | misma localidad (vía código INDEC) y mismo monto | `ext_gob_fperm_prestamo` |
| FOCOM | 357 | misma localidad y mismo monto (11 entran solo por monto por grafía de localidad: confirmar) | `ext_gob_focom` |
| Acciones de gas | 253 | misma localidad y texto de acción con similitud ≥ 0,85 | `gas_pit_acciones_territorio` (db_gasifera) |
| **Complementa** | **2.596** | Fondo Permanente "entregas" con fecha y destino: nosotros solo tenemos el cupo por etapa (`ext_gob_fperm_etapa`), no cada entrega. Ej. Impira: etapa 55 $2.000.000 vs entregas del 01/04/2026 de $10M + $5M + $5M | `ext_gob_fperm_etapa` |
| **Nuevo** | **17.604** | sin equivalente en ninguna fuente nuestra | — |
| Otros ministerios | 16.178 | | |
| Gobierno "FONDOS" | 691 | | |
| Aportes no reembolsables a cooperativas | 371 | | |
| Infraestructura que no es obra (acciones, subsidios) | 184 | | |
| Guardias Locales | 180 | | |
| **A revisar** | **179** | | |
| Obras sin par | 131 | nombre de obra sin equivalente | |
| Acciones de gas sin par | 46 | casi todas con fecha 2026: probablemente el sitio está más al día que la planilla de Gasífera | |
| FOCOM sin par | 2 | | |

En la otra dirección: 740 de las 1.054 filas de `ext_gob_obra`, 346 de 433 FOCOM y 253 de 316
acciones de gas tienen par en el sitio.

**Anuncios**: los **1.324** anuncios del ministerio "Gobierno" son exactamente los de
`ext_gob_anuncio` (planilla "Gobierno" de la Privada, `spec-datos-externos-privada-gobernador.md`):
el `id` del sitio es nuestro `ascasu`, 1.324 de 1.324. El estado no difiere de verdad: nuestro
`estado` es el `estadoDesagregado` del sitio, que además lo agrupa (`Pagado` → CUMPLIDO). Solo
≈ 13 tienen un estado distinto. El sitio aporta tres campos que no tenemos: `eje`, `alcance`,
`ambito`. Los otros **1.342** anuncios (otros ministerios) son nuevos.

## 3. Modelo de datos (`db_datos_externos`, migración `0014`)

Prefijo `ext_at_*`. Universal: `created_at`, `updated_at`, `deleted_at` (soft delete).

### 3.1 `ext_at_accion`

| Columna | Tipo | Notas |
|---|---|---|
| `id` | bigserial PK | |
| `clave_identidad` | char(64) | SHA-256 de los campos de identidad normalizados (§4.2) |
| `ocurrencia` | smallint | 1, 2, … entre filas con la misma clave; único `(clave_identidad, ocurrencia)` |
| `hash_contenido` | char(64) | SHA-256 de los campos que pueden cambiar (§4.2) |
| `fecha` | date null | normalizada de los tres formatos |
| `fecha_texto` | varchar(30) null | valor crudo, para auditar |
| `anio` | smallint null | de `fecha` o del año suelto |
| `departamento_origen`, `localidad_origen` | varchar | texto tal cual |
| `nivel_territorial` | varchar(15) | `localidad` · `departamento` · `provincia` · `sin_vincular` |
| `id_geo` | varchar(20) null | padrón oficial (svc-vivienda) |
| `codigo_indec` | varchar(10) null | para cruzar con el resto de `ext_gob_*` |
| `departamento` | varchar(100) null | oficial |
| `ministerio` | varchar(60) | |
| `tipo` | varchar(120) null | |
| `accion` | varchar(400) null | |
| `detalle` | text null | completo |
| `comentarios` | text null | completo |
| `estado` | varchar(20) | |
| `monto` | numeric(18,2) null | |
| `moneda` | char(3) | `ARS` · `USD` |
| `avance` | numeric(5,4) null | solo Infraestructura |
| `autorizada`, `tipologia` | varchar null | solo Infraestructura |
| `fecha_inicio`, `fecha_fin` | date null | solo Infraestructura |
| `relacion` | varchar(15) | `ya_lo_tenemos` · `complementa` · `nuevo` · `revisar` (§6.1) |
| `vinculo_tabla`, `vinculo_id` | varchar(60), varchar(40) null | registro nuestro equivalente |
| `eje` | varchar(40) null | uno de los 5 ejes (§6.2) |
| `eje_regla_id` | int null FK `ext_at_eje_regla` | qué regla lo asignó |
| `primera_vez`, `ultima_vez` | timestamptz | primera y última corrida en que se vio |

Índices: `(id_geo)`, `(codigo_indec)`, `(departamento)`, `(ministerio)`, `(relacion)`, `(eje)`.

### 3.2 `ext_at_accion_estado_hist`

`id`, `accion_id` FK, `estado_anterior`, `estado_nuevo`, `avance_anterior`, `avance_nuevo`,
`detectado_en` (corrida). Se escribe solo cuando cambia `estado` o `avance`.

### 3.3 `ext_at_anuncio` (todos los anuncios del sitio; los de Gobierno, `ya_lo_tenemos` — ver 1.0.1)

`id` PK, `id_origen` int **único** (el `id` del sitio), `fecha` date, `anio`, `ambito`, `alcance`,
`eje`, `ministerio`, `anuncio` text, `detalle` text, `estado`, `estado_desagregado`,
`fuentes_anuncio` jsonb, `fuentes_seguimiento` jsonb, `hash_contenido`, `primera_vez`,
`ultima_vez`, `deleted_at`.

### 3.4 `ext_at_anuncio_territorio`

`(id_origen, nivel_territorial, id_geo, codigo_indec, departamento)`: un anuncio puede alcanzar
varias localidades. Vale tanto para los anuncios de `ext_at_anuncio` como para los de Gobierno
(`ext_gob_anuncio.ascasu`).

### 3.5 ~~Columnas nuevas en `ext_gob_anuncio`~~ (descartado en 1.0.1: esa tabla se reemplaza en cada corrida)

`eje`, `alcance`, `ambito`, `estado_agrupado`, todas null. Las completa esta sincronización por
`ascasu` = `id`; la sincronización de la planilla "Gobierno" no las toca. No se crea ningún
anuncio de Gobierno nuevo.

### 3.6 `ext_at_eje_regla`

`id`, `ministerio`, `tipo` null (null = vale para todo el ministerio), `eje`, `fundamento`
(`anuncios` con el porcentaje, o `propuesta`), `validada` bool. Sembrada por la misma migración
(§6.2).

### 3.7 `ext_at_sync_log`

`id`, `iniciado_en`, `terminado_en`, `estado` (`ok` · `parcial` · `error`), `acciones_leidas`,
`acciones_total_origen`, `anuncios_leidos`, `nuevas`, `actualizadas`, `sin_cambios`,
`dadas_de_baja`, `sin_vincular`, `pedidos`, `reintentos_429`, `error`, `disparado_por`. Se inserta
una fila por corrida (mismo patrón que los demás `*_sync_log`).

## 4. Sincronización

### 4.1 Disparo

- `POST /internal/datos-externos/acciones-territorio/sync`: IAM-only, sin prefijo `/api/v1`, no
  declarado en el gateway (patrón de `app/internal/router.py`).
- Cloud Scheduler `sync-acciones-territorio`, **diario a las 03:30** (hora Córdoba). Cada hora no:
  la descarga completa son ≈ 500 pedidos y el sitio limita la velocidad.
- Se suma a las fuentes del botón "Actualizar datos" del Tablero de Gobierno
  (`spec-tablero-gobierno-actualizar.md`).
- Cloud Run con timeout de 60 min. Una sola corrida a la vez (si hay una en curso, la nueva
  responde 409).

### 4.2 Cómo no repetir acciones (no traen id)

- **Campos de identidad** (definen *qué* acción es): `Localidad_Departamento`, `Ministerio`, `Tipo`,
  `Acción`, `Detalle de la acción`, `Fecha`, `Monto Inversión`, `Moneda`, normalizados (mayúsculas,
  sin tildes, espacios colapsados, fecha y monto ya convertidos). `clave_identidad` = SHA-256.
- **Ocurrencia**: dentro de una corrida, las filas con la misma clave se numeran 1, 2, 3 en el
  orden en que llegan. Así las 1.037 filas idénticas del origen se conservan como tales (el origen
  las cuenta) sin pisarse.
- **Campos que pueden cambiar**: `Estado`, `Comentarios`, `AVANCE`, `AUTORIZADA`, `FECHA FIN`,
  `TIPOLOGÍA`. `hash_contenido` = SHA-256.
- Por cada fila:
  - `(clave, ocurrencia)` no existe → **alta**.
  - existe y `hash_contenido` igual → solo `ultima_vez`.
  - existe y `hash_contenido` distinto → **actualización en el lugar** + historial si cambió
    estado o avance.
- Las filas de la base que no aparecen en una corrida **completa** → `deleted_at` (baja lógica).
  Si reaparecen, se reactivan.
- Si el origen corrige un campo de identidad (por ejemplo el monto), la fila vieja queda dada de
  baja y entra una nueva. Se cuenta en el log; si pasa mucho, es señal para pedir un id al sitio
  (§11).

### 4.3 Protecciones

- **Corrida completa o nada**: las bajas solo se aplican si se leyeron todas las páginas y la
  cantidad leída coincide con el `total` que informa el sitio. Si no, la corrida queda `parcial`:
  altas y actualizaciones sí, bajas no.
- **Freno ante caídas bruscas**: si una corrida completa trae menos del 90 % de las filas activas
  de la anterior, no se aplican bajas y queda `parcial` con aviso.
- Cada fila se escribe en su propio `SAVEPOINT` (patrón de `checklist_sync.py`): una fila mala no
  arruina el lote.
- Cliente HTTP: sesión con `Origin`/`Referer`, 1,5 s entre pedidos, ante 429 espera `Retry-After`
  o un backoff creciente (20 s → 300 s), ante 401 vuelve a entrar una vez. Un cliente nuevo por
  corrida y reintentos acotados (lección de auditoría #30).

### 4.4 Localidades

- Resolución con el resolvedor oficial de svc-vivienda (`POST /internal/geo/resolver-localidades`,
  ADR-024), en lote, una vez por corrida.
- **Cambio necesario en svc-vivienda**: hoy el resolvedor registra cada localidad sin resolver
  como pendiente y **manda notificaciones** (`_registrar_pendientes`, `_notificar_sin_match`). Con
  ≈ 900 parajes llenaría la bandeja de pendientes. Se agrega el parámetro opcional
  `registrar_pendientes: bool = true`; esta sincronización lo manda en `false` y lleva su propio
  conteo de sin vincular en `ext_at_sync_log`. El valor por defecto no cambia nada para los demás
  servicios.
- Alias nuevos para las grafías de §1.5 (San Marcos Sierras, Cruz Caña, Corral de Bustos
  Ifflinger, Miramar de Ansenuza, Costasacate y las que salgan de la primera corrida): **por
  migración de svc-vivienda** en `viv_geo_alias_manual`, con origen `acciones_territorio`, nunca
  inventando un `id_geo`.
- `TODO EL DEPARTAMENTO` → `nivel_territorial = departamento`.
- Sin coincidencia (parajes) → `nivel_territorial = departamento`, con la localidad original
  guardada. Se muestran en la ficha del departamento, no en una localidad.
- Mismo nombre en otro departamento → **nunca** se vincula: queda en su departamento.

### 4.5 Anuncios y su territorio

1. Se descargan todos los anuncios (≈ 54 páginas).
2. Los de "Gobierno" (id presente en `ext_gob_anuncio.ascasu`): solo se completan `eje`, `alcance`,
   `ambito` y `estado_agrupado` (§3.5). El resto → `ext_at_anuncio`, alta o actualización por
   `id_origen`; los que desaparecen, baja lógica.
3. Territorio:
   - **Diario**: una pasada por departamento (26 departamentos, ≈ 60 pedidos) →
     `nivel_territorial = departamento`.
   - **Semanal (domingo)**: una pasada por localidad, solo para las localidades del origen que
     resuelven al padrón (≈ 500 pedidos, ≈ 15 min) → `nivel_territorial = localidad`.
   - Ámbito PROVINCIAL → `nivel_territorial = provincia`.
   - Si el equipo del sitio agrega la localidad a la fila (§11), las pasadas por territorio se
     eliminan.

## 5. Vínculo con lo que ya tenemos

### 5.1 Reglas

Se recalculan en cada corrida para las filas nuevas o cambiadas, contra tablas de la misma base
salvo Gasífera:

| Ministerio / acción | Contra | Regla |
|---|---|---|
| INFRAESTRUCTURA con `TIPOLOGÍA = OBRA` | `ext_gob_obra` | misma localidad (`codigo_indec`) y nombre con similitud ≥ 0,85 o contenido uno en otro; si no, nombre contenido en una obra de otra localidad (obras compartidas) |
| GOBIERNO / `FOCOM` | `ext_gob_focom` | misma localidad y mismo monto (± 1) |
| GOBIERNO / `FONDO PERMANENTE` | `ext_gob_fperm_prestamo` | misma localidad y mismo monto (± 1), preferencia por misma fecha |
| COOPERATIVAS Y MUTUALES, no ANR | acciones de gas | misma localidad y texto con similitud ≥ 0,85 |

- **Gasífera está en otra base** (ADR-001). Se agrega a svc-gasifera un endpoint IAM-only de solo
  lectura, `GET /internal/gasifera/acciones-territorio`, que devuelve las acciones (id, localidad,
  departamento, id_geo, acción, estado, fecha). `svc-datos-externos@` necesita `run.invoker` sobre
  svc-gasifera. Si falla, las filas de Cooperativas y Mutuales quedan en `revisar` hasta la
  corrida siguiente (no se marcan como nuevas: fail-closed para no duplicar).
- Cada coincidencia guarda `vinculo_tabla` y `vinculo_id`. Un registro nuestro solo puede quedar
  vinculado a una fila del sitio.

### 5.2 Qué pasa con cada relación

| Relación | Se guarda | Se muestra | Se suma en totales |
|---|---|---|---|
| `ya_lo_tenemos` | sí | no (se muestra el registro nuestro) | no |
| `complementa` | sí | sí, junto al dato nuestro que complementa | sí |
| `nuevo` | sí | sí | sí |
| `revisar` | sí | sí, con la marca "posible duplicado" | **no**, hasta que se resuelva |

- Si una fila `ya_lo_tenemos` difiere de nuestro registro en estado, se cuenta en el log como
  "diferencia con la fuente propia". No se corrige nada automáticamente.
- Resolver los `revisar` a mano (marcar como `nuevo` o vincular) queda para la versión 0.2 de esta
  spec. Mientras tanto, se listan en el log de la sincronización.

## 6. Clasificación

### 6.1 Relación con lo que tenemos

`ya_lo_tenemos` · `complementa` · `nuevo` · `revisar`, según §5.

### 6.2 Eje de gobierno

Los anuncios traen uno de los cinco ejes: Córdoba **Productiva y Desarrollista**, **Inclusiva y
Sostenible**, **Accesible e Integrada**, **Segura y Protegida**, **Federal e Innovadora**. Las
acciones no traen eje. Se asigna con `ext_at_eje_regla`: primero una regla por (ministerio, tipo)
si existe, si no la del ministerio.

Base de la propuesta: el eje que más usa cada ministerio en sus propios anuncios (2.666
anuncios). Donde el ministerio no tiene anuncios o el dato no cierra, la regla queda como
`propuesta` y **la tiene que validar el usuario o el área** (`validada = false`).

| Ministerio (acciones) | Tipo | Eje propuesto | Fundamento |
|---|---|---|---|
| GOBIERNO | — | Productiva y Desarrollista | anuncios Gobierno 89 % |
| EDUCACION | — | Accesible e Integrada | anuncios Educación 94 % |
| BIOAGROINDUSTRIA | — | Productiva y Desarrollista | anuncios Bio Agroindustria 92 % |
| ECONOMIA Y FINANZAS | — | Productiva y Desarrollista | anuncios Economía 62 % |
| ECONOMIA Y FINANZAS | INTENERNET - CONEXIÓN SATELITAL | Federal e Innovadora | propuesta (conectividad) |
| ECONOMIA Y FINANZAS | CIDI | Federal e Innovadora | propuesta (gobierno digital) |
| DESARROLLO SOCIAL | — | Inclusiva y Sostenible | anuncios Desarrollo Social 74 % |
| SALUD | — | Accesible e Integrada | anuncios Salud 98 % |
| INFRAESTRUCTURA | — | Productiva y Desarrollista | anuncios Infraestructura 92 % |
| INFRAESTRUCTURA | ENERGÍA | Inclusiva y Sostenible | propuesta (energías renovables) |
| PRODUCCION | — | Productiva y Desarrollista | anuncios Producción 95 % |
| VINCULACION COMUNITARIA | — | Inclusiva y Sostenible | anuncios Vinculación 80 % |
| SECRETARIA GENERAL DE LA GOBERNACION | BOLETO EDUCATIVO CORDOBES | Accesible e Integrada | propuesta (sin anuncios) |
| SECRETARIA GENERAL DE LA GOBERNACION | PAICOR | Inclusiva y Sostenible | propuesta (sin anuncios) |
| COOPERATIVAS Y MUTUALES | — | Productiva y Desarrollista | anuncios Cooperativas 94 % |
| AGENCIA CORDOBA DEPORTES | — | Inclusiva y Sostenible | anuncios Deportes 91 % |
| SEGURIDAD | — | Segura y Protegida | anuncios Seguridad 98 % |
| AGENCIA CORDOBA JOVEN | — | Inclusiva y Sostenible | propuesta (sin anuncios) |
| HABITAT Y DES. EMPRENDEDOR | — | Inclusiva y Sostenible | anuncios Hábitat 94 % |
| PROCORDOBA | — | Productiva y Desarrollista | anuncios ProCórdoba 100 % |
| AMBIENTE | — | Inclusiva y Sostenible | anuncios Ambiente 100 % |
| JUSTICIA Y TRABAJO | — | Segura y Protegida | anuncios Justicia 100 % |
| AGENCIA CORDOBA TURISMO | — | Productiva y Desarrollista | anuncios Turismo 67 % |
| APROSS | — | Accesible e Integrada | propuesta (sin anuncios; salud) |
| UPC | — | Accesible e Integrada | anuncios UPC 88 % |

Un ministerio o tipo nuevo sin regla queda con `eje = null` y se cuenta en el log; se le agrega
regla por migración.

## 7. Qué expone

Prefijo `/api/v1/datos-externos/tablero/acciones-territorio`, mismos roles que el resto del Tablero
de Gobierno: **solo `Admin` y `Autoridad`**, fail-closed (`spec-tablero-gobierno-panel.md`).
Paginados (`limit`/`offset`). Cada uno con su `options:` sin seguridad en el gateway (nueva
configuración `ministerio-config-v{AAAAMMDD}`).

| Endpoint | Para | Devuelve |
|---|---|---|
| `GET .../resumen?departamento=&id_geo=&anio=` | KPIs | cantidad de acciones y anuncios, por estado, por ministerio, por eje, **montos por moneda** (ARS y USD separados, nunca sumados), fecha de la última sincronización |
| `GET .../acciones?departamento=&id_geo=&ministerio=&eje=&estado=&relacion=&anio=&q=&limit=&offset=` | Lista | filas con `relacion` ≠ `ya_lo_tenemos`, con `detalle` y `comentarios` completos, `monto` + `moneda` |
| `GET .../anuncios?…` | Lista | anuncios propios (`ext_at_anuncio`) y de Gobierno (`ext_gob_anuncio` con sus columnas nuevas), unificados, con su territorio |

Federación al Resumen Territorial: el rollup IAM `GET /internal/datos-externos/rollup-territorial`
suma, por localidad, cantidad de acciones y anuncios (relación `nuevo` + `complementa`) y monto
ARS. Solo conteos: el detalle se pide al endpoint de lista.

## 8. Pantallas

### 8.1 Ficha de Localidad (`resumen-territorial`)

Sección nueva **"Acciones del Gobierno"**:
- Encabezado: cantidad de acciones y anuncios, monto en ARS (y en USD si hay), fecha de
  actualización.
- Barras por eje y por ministerio; chips por estado.
- Tabla: fecha, ministerio, tipo, acción, estado, monto con su moneda (`$ 2.062.082` /
  `US$ 15.000`). **Detalle y comentarios se ven al hacer clic en la fila**: un panel que se
  expande debajo, con el texto completo. Contraídos por defecto.
- Las filas `complementa` del Fondo Permanente se muestran como "Entregas del Fondo Permanente"
  junto al bloque de fondos que ya existe.
- Las filas `revisar` llevan la marca "posible duplicado" y no suman.
- Anuncios en una pestaña aparte, con eje, alcance, estado y links a la fuente de prensa.
- Ficha del departamento: lo mismo, más las acciones departamentales y las de parajes sin
  vincular.

### 8.2 Tablero de Gobierno

Sección nueva **"Acciones en territorio"** con dos pestañas, Acciones y Anuncios: KPIs, mapa por
departamento, filtros (departamento, localidad, ministerio, eje, estado, año, texto) y la misma
tabla con detalle expandible.

### 8.3 Exportaciones

El PDF y el Excel de la Ficha de Localidad suman la sección (detalle y comentarios completos en
el Excel; en el PDF, recortados a 300 caracteres).

## 9. Tests y verificación

- Tests unitarios (SQLite): normalización de fechas (tres formatos) y montos; clave e ocurrencia
  con filas idénticas; alta / sin cambios / actualización / baja / reactivación; corrida parcial
  sin bajas; freno del 90 %; reglas de vínculo de §5.1 con casos reales anonimizados; asignación
  de eje con regla de tipo y de ministerio; anuncio de Gobierno que solo completa columnas.
- Cliente HTTP con respuestas simuladas: 403 sin `Origin`, 429 con y sin `Retry-After`, 401 a
  mitad de corrida.
- Verificación contra Postgres 15 descartable con la descarga real del 2026-11-24.
- **Verificación contra el propio sitio** después de la primera corrida de producción: total de
  filas (22.313), conteos y montos por departamento de `/api/acciones/consulta`, total de anuncios
  (2.666). Toda diferencia tiene que estar explicada por las filas `ya_lo_tenemos`.
- Verificación visual por el usuario de la Ficha de Localidad y del Tablero.

## 10. Seguridad y credenciales

- Producción: usuario y contraseña en Secret Manager (`acciones-territorio-credenciales`), con
  acceso solo para `svc-datos-externos@`. Nunca en `cloudbuild.yaml`, variables de entorno sueltas
  ni logs.
- Local: `C:\Users\pbonafe\.secrets\acciones-territorio.env`, fuera de OneDrive y de los repos.
- Hoy el único usuario disponible es **personal** (rol `consulta`). La sincronización automática
  no debe depender de él: queda registrada a su nombre y se corta si cambia la contraseña.
  Bloqueante para la puesta en producción (§11, pregunta 1); el desarrollo puede avanzar con el
  usuario personal en local.
- `detalle` y `comentarios` son texto libre y pueden traer nombres de personas: se muestran solo a
  `Admin` y `Autoridad`, como el resto del Tablero. No se envían a servicios externos ni al agente
  de consultas sin una decisión aparte.

## 11. Preguntas al equipo del sitio

1. **Usuario técnico** o token de solo lectura para la sincronización (bloqueante para producción).
2. **Identificador estable por acción** (ya existe para los anuncios). Eliminaría la clave armada
   de §4.2.
3. **Localidad en la fila de los anuncios**. Eliminaría las pasadas por territorio de §4.5.
4. Avisarles el volumen (≈ 500 pedidos diarios a las 03:30 + ≈ 500 los domingos) y confirmar que
   está bien para su límite de velocidad.
5. Las 1.037 filas idénticas: ¿son cargas repetidas o acciones distintas?
6. ¿De dónde salen Infraestructura, FOCOM, Fondo Permanente y Gas? Si son las mismas planillas que
   ya leemos, el vínculo de §5 se puede hacer por id de origen en vez de por parecido.

## 12. Criterios de aceptación

- [ ] Una corrida completa deja en la base todas las filas del sitio, y una segunda corrida sin
      cambios en el origen no da altas ni bajas (solo `ultima_vez`).
- [ ] Un cambio de estado en el origen actualiza la misma fila y deja una entrada en el historial.
- [ ] Una corrida cortada no da de baja nada.
- [ ] Ningún registro de obras, FOCOM, préstamos FP, gas ni anuncios de Gobierno aparece dos veces
      en pantallas ni totales.
- [ ] Los montos se muestran con su moneda y los totales ARS y USD están separados.
- [ ] Detalle y comentarios se ven completos al hacer clic y contraídos por defecto.
- [ ] Toda acción tiene relación y, salvo ministerio o tipo nuevo, eje.
- [ ] El resolvedor no registra pendientes ni notifica por esta sincronización.
- [ ] Totales conciliados contra `/api/acciones/consulta` (§9).
- [ ] La credencial está solo en Secret Manager y no aparece en logs.

## 13. Plan de implementación

| Etapa | Qué | Depende de |
|---|---|---|
| 0 | Preguntas de §11 al equipo del sitio | — (en paralelo) |
| 1 | Aprobación de esta spec y de ADR-037; validación de las reglas de eje `propuesta` | usuario |
| 2 | svc-vivienda: parámetro `registrar_pendientes` del resolvedor + migración de alias | 1 |
| 3 | svc-gasifera: `GET /internal/gasifera/acciones-territorio` + `run.invoker` | 1 |
| 4 | svc-datos-externos: migración `0014`, cliente HTTP, normalización, clave/ocurrencia, vínculo, ejes, sync interno, tests; corrida contra Postgres descartable | 2, 3 |
| 5 | Infra: secreto, Cloud Scheduler diario y semanal, botón "Actualizar datos" | 4 y usuario técnico (§11.1) |
| 6 | Endpoints de §7 + gateway nuevo + rollup al Resumen Territorial | 4 |
| 7 | Frontend: Ficha de Localidad, Tablero de Gobierno, exportaciones | 6 |
| 8 | Primera corrida en producción, conciliación de §9, verificación visual | 5, 7 |
