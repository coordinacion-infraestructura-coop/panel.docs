# Spec: Vivienda — varios expedientes por localidad (CC, CH, ML)

**Estado**: implemented
**Versión**: 1.0.2
**Servicio**: `svc-vivienda` (`cordon_cuneta`, `cordoba_hogar`, `mi_lugar`, `informes`, `informe_localidades`, `geo`, `resumen_territorial`, `programas/tablero`, `tablero_analitico`) + frontend `vivienda` y `resumen-territorial`
**Responsable de spec**: Pedro Bonafe
**Última actualización**: 2026-12-30

### Changelog
- **1.0.2 (2026-12-30)**: implemented. Migración `0049` aplicada en producción (0048 → 0049, índices verificados); `svc-vivienda` `0b619c2` desplegado por CI (revisión `svc-vivienda-00247-mwr`); frontend `2e43bc2` en Firebase Hosting (incluye también el checklist v1.10.0 que estaba en `main`). Falta la verificación visual.
- **1.0.1 (2026-12-30)**: precisiones que surgieron al implementar (rama `feat/varios-expedientes`,
  backend y frontend), sin cambiar ninguna decisión:
  - **D1 solo en CC y CH.** En Mi Lugar, varios loteos sin expediente en la misma localidad ya eran
    el uso normal (en producción, 33 de 49 proyectos activos no tienen número), así que ahí solo se
    bloquea el número repetido.
  - **En un PATCH, D1 se valida solo si cambian el expediente, la localidad o el departamento.** Así
    un dato heredado no bloquea la edición de otros campos. El número repetido se revisa antes de
    aplicar los cambios, para que el índice único no salte primero como un 500.
  - La consulta de solo lectura a producción de §4.1 no encontró expedientes repetidos. Activos: CC
    119 (11 sin número), CH 303 (83 sin número), ML 49 (33 sin número).
  - La Ficha de Localidad (`fichaMunicipio.ts`) tomaba **una sola** fila de CC y una de CH con
    `.find`. Ahora son listas, como ya era Mi Lugar, en pantalla, PDF y Excel.
  - El selector del Checklist Técnico ya agrupaba varios expedientes por localidad (venía de Mi
    Lugar). En CC/CH, el botón ahora muestra "Expte. X" en lugar del nombre repetido, y
    `EntidadListItem` suma el campo `expediente`.
  - Planificación (ADR-036) ya suma varias filas por localidad (`_agregar`, §14.3): no necesita
    cambios.
  - En los tres paneles, el mensaje de error de la edición ahora muestra el texto del backend. Antes,
    cualquier 409 aparecía como "Este registro está en uso y no puede eliminarse."
- **1.0.0 (2026-12-30)**: aprobada por el usuario, con las cuatro propuestas de §8 (D1 a D4) tal como están.
- **0.1.0 (2026-12-30)**: versión inicial, a pedido del área de Vivienda. Ya están decididos el modelo
  (§2) y la regla de duplicados (§3). Quedan abiertas las decisiones de §8.

---

## 1. Pedido

El área de Vivienda pide poder cargar **más de un expediente para una misma localidad** en los tres
programas. Ejemplo real de Córdoba Hogar:

> SERRANO, Dpto. Pte. Roque Sáenz Peña
> 1. Expte. 0135-047383/2026, por 6 viviendas: VISADO TC
> 2. Expte. 0135-048022/2026 (nuevo), por 4 viviendas

Cada expediente lleva su propia cantidad de viviendas, su propio monto y su propio estado. Al mirar
la localidad en las vistas agregadas (Resumen Territorial, Ficha de Localidad, informes) tienen que
**verse los dos expedientes asociados**.

## 2. Decisión de modelo: una fila por expediente

Decisión del usuario del 2026-12-30: elegimos la opción más simple.

- **CC y CH**: cada expediente es una fila propia de `viv_cordon_cuneta` / `viv_cordoba_hogar`. Si
  Serrano tiene dos expedientes, tiene dos filas, y cada una tiene sus propios `expediente`,
  `monto`, `cantidad_casas`, estados (`ejuridico`, `efinanciero`, `estado_general`), Checklist
  Técnico (el ancla `(programa, entidad_id)` ya es por fila), historial, comunicaciones (pedidos)
  y vínculo con Privada.
- **Mi Lugar**: ya acepta varios proyectos en una localidad, porque cada loteo es una fila y no hay
  índice único por localidad. Solo se le suma la regla de §3.
- **Esta decisión revierte una garantía vigente**: la unicidad de localidad entre registros activos
  (migraciones `0014`/`0015` y el índice `uq_{tabla}_localidad_id_activo` de `0030`,
  `spec-normalizacion-localidades.md §4.7`). Por eso todo lo que se apoyaba en esa garantía entra
  en §5.
- Descartado: una sola fila por localidad con una sublista de expedientes. Necesitaba una tabla
  nueva y rehacer el alta y la edición, y el estado y el checklist quedaban uno por localidad
  aunque en el ejemplo cada expediente avanza por separado.

## 3. Regla de duplicados: se bloquea el expediente repetido

Decisión del usuario del 2026-12-30.

- La misma localidad con **otro** número de expediente **se acepta**.
- Si en el **mismo programa** ya hay un registro activo con el mismo número de expediente, la
  respuesta es **409 `EXPEDIENTE_DUPLICADO`** con `existing_id`. El frontend conserva la opción
  "ir a editar" que hoy existe para `LOCALIDAD_DUPLICADA`/`MUNICIPIO_DUPLICADO`.
- Para comparar números se normaliza: `trim`, minúsculas y sin espacios internos. Así
  `0135-047383/2026` y `0135-047383/2026 ` cuentan como el mismo número.
- La regla vale en el alta (`POST`) y en la edición (`PATCH`, al cambiar el número).
- En la DB: índice único parcial por tabla sobre el expediente normalizado,
  `WHERE deleted_at IS NULL AND expediente IS NOT NULL AND expediente <> ''`. Cubre el doble envío
  del formulario que hoy cubre el índice por localidad: `IntegrityError` → el mismo 409.
- El índice no cruza programas: un número de CC y uno de CH no se comparan entre sí.

## 4. Cambios de backend

### 4.1 Migración `0049`
- `DROP INDEX` de `uq_cc_municipio_depto_activo`, `uq_ch_localidad_depto_activa`,
  `uq_viv_cordon_cuneta_localidad_id_activo` y `uq_viv_cordoba_hogar_localidad_id_activo`.
- `CREATE UNIQUE INDEX` de §3 en `viv_cordon_cuneta`, `viv_cordoba_hogar` y `viv_ml_proyectos`.
- **Antes de aplicarla** hay que hacer una consulta de solo lectura a producción para buscar
  expedientes repetidos entre registros activos, en especial en Mi Lugar, que nunca tuvo esta
  regla. Si aparecen, la migración falla, y no se corrigen datos sin consultarlo con el área.
- `downgrade`: recrea los índices por localidad. Solo funciona si no quedan localidades repetidas.

### 4.2 Alta y edición (`cordon_cuneta/service.py`, `cordoba_hogar/service.py`, `mi_lugar/service.py`)
- `_buscar_duplicado_cc/_ch` deja de buscar por localidad y pasa a buscar por expediente
  normalizado. Los códigos `MUNICIPIO_DUPLICADO`/`LOCALIDAD_DUPLICADA` dejan de emitirse.
- Si la localidad ya tiene registros activos en el programa y el alta llega **sin** expediente,
  ver la decisión abierta **D1**.
- El cambio es el mismo en CC y CH (son casi copias línea por línea). En ML solo se agrega el
  chequeo nuevo.

### 4.3 Lugares que suponían una fila por localidad
| Lugar | Qué pasa hoy con dos filas | Cambio |
|---|---|---|
| `informes/aggregations.cobertura_por_departamento` | Cuenta entidades como localidades cubiertas (su docstring cita la unicidad): Serrano contaría dos veces y la cobertura podría pasar del 100 %. | Contar `localidad_id` distintos (o nombre normalizado si no hay vínculo). Los totales de monto y viviendas siguen sumando todas las filas. |
| `informe_localidades/service._cc_por_localidad/_ch_por_localidad` | `dict` por `(depto, localidad)`: **pierde en silencio** uno de los dos expedientes. | Pasa a `dict → list`. La fila de la localidad muestra la suma y la lista de expedientes (ver **D3**). |
| `geo/asignacion` (`_PROGRAMAS_UNICOS`) | Al vincular a mano, avisa de "duplicado" si la localidad queda con dos filas. | Sacar CC/CH de `_PROGRAMAS_UNICOS`. |
| `resumen_territorial/lineas.py` | Ya arma una línea por entidad e incluye `expediente`: Serrano queda con dos programas `cordoba_hogar`. | Sin cambio de backend. Agregar `cantidad_casas` a la línea si todavía no viaja (lo necesita §6). |
| `programas/tablero.py`, `tablero_analitico` | Los KPIs de "localidades" cuentan filas. | Según **D2**. |
| Privada, `vivienda_sync` (ADR-020) | Busca primero por `nro_expediente`: el expediente nuevo crea su propia gestión. Sin expediente, busca por localidad sin "robar" la gestión de otro caso. | Sin cambio. Verificar con un test. |
| Privada, planificación (ADR-036) | Lee los paneles por localidad. | Verificar que sume o liste y no se quede con la primera fila. |
| Exportación a Gobierno Abierto (ADR-034) | Ya contempla varios proyectos ML por localidad (columna Id). | Sin cambio. |
| Sync viejo del Sheet de CC (`checklist_sync`) | Indexa por localidad. | Sin cambio: está dado de baja desde 2026-09-25. |

## 5. Cambios de frontend

- **Paneles CC/CH/ML** (`CordonCunetaPage.tsx`, `CordobaHogarPage.tsx`, `MiLugarPage.tsx`, siempre
  los tres juntos):
  - La tabla muestra la columna **Expediente** junto a la localidad. Si una localidad tiene más de
    un expediente, una marca "N exptes." al lado del nombre.
  - `AgregarModal`: el manejo del 409 pasa a `EXPEDIENTE_DUPLICADO` ("Ya existe el expediente X en
    {localidad}", con "ir a editar"). Al elegir una localidad que ya tiene expedientes, se avisa
    "Esta localidad ya tiene N expediente(s): se va a cargar uno nuevo".
  - `DetailPanel` y `EditModal`: el número de expediente va en el título, para no confundir dos
    fichas de "Serrano".
- **Checklist Técnico** (`ChecklistTecnicoPage.tsx`): el selector de entidad muestra
  "Localidad — Expte. X".
- **Resumen Territorial / Ficha de Localidad** (`fichaMunicipio.ts`, `ResumenTerritorialPage.tsx`,
  PDF/Excel): cada expediente es un renglón propio dentro del programa, con número, viviendas, monto
  y estado. Así Serrano muestra los dos expedientes de Córdoba Hogar.
- `IndicadoresPrincipalesLocalidad.contar`: hoy cuenta líneas, así que con dos expedientes contaría
  2 en "Córdoba Hogar". Ver **D2**.

## 6. Pruebas
- Alta de una segunda fila en la misma localidad con otro expediente → 201.
- Mismo expediente con otro formato (espacios, mayúsculas) en el mismo programa → 409 `EXPEDIENTE_DUPLICADO`.
- El mismo expediente en otro programa → 201.
- `PATCH` que cambia a un expediente existente → 409.
- Cobertura por departamento con dos expedientes en una localidad: cuenta 1 localidad cubierta.
- `informe_localidades` con dos expedientes: no se pierde ninguno.
- Vinculación con Privada: dos casos con distinto expediente → dos gestiones.
- Los tests corren en SQLite, que no hace cumplir los índices parciales igual que Postgres. La
  migración `0049` se verifica contra un Postgres local con datos parecidos a los de producción.

## 7. Despliegue
- Sin cambios de gateway: son los mismos endpoints.
- Orden: consulta de solo lectura de §4.1 → migración `0049` en Cloud Shell → `svc-vivienda` (CI)
  → frontend. Mientras no se despliega el frontend, el 409 nuevo se muestra como un error genérico.
  Si el backend y el frontend salen el mismo día, no hace falta otra cosa.
- El checkout local de `services/` está 40 commits atrás de `origin_back/main`: se implementa en un
  worktree propio creado desde `origin_back/main`.

## 8. Decisiones (cerradas en 1.0.0 con la propuesta)
- **D1. Alta sin número de expediente en una localidad que ya tiene uno.**
  Propuesta: exigir el número (422 `EXPEDIENTE_REQUERIDO`, con los ids existentes para ofrecer "ir
  a editar"). Sin número no hay forma de distinguir un expediente nuevo de un doble envío.
  Alternativa: aceptarlo con un aviso.
- **D2. Qué cuentan los KPIs** ("Córdoba Hogar: N" en los indicadores, los tableros y el informe).
  Propuesta: **localidades** distintas, con un subtítulo "M expedientes" cuando difieren. Los
  montos y las viviendas suman todos los expedientes.
- **D3. Informe Localidades por Departamento.** Propuesta: una fila por localidad, con viviendas y
  monto sumados, los números de expediente listados y el estado de cada uno.
- **D4. Orden (`orden`) del panel.** Propuesta: el expediente nuevo va al final, como cualquier alta
  de hoy. Alternativa: ubicarlo junto a la otra fila de la misma localidad.
