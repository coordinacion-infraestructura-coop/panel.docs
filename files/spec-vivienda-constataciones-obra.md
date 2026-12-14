# Spec: Constataciones de avance de obra (Cordón Cuneta y Córdoba Hogar)

**Estado**: draft
**Versión**: 0.1.0
**Servicio**: `svc-vivienda` (dentro del módulo `checklist_tecnico`, sin servicio nuevo)
**Responsable de spec**: Pedro Bonafe
**Última actualización**: 2026-12-14
**Specs relacionadas**: `spec-checklist-tecnico-dgv.md` (v1.9.0: hitos y mediciones),
`spec-portal-areas-de-acceso.md` (área `checklist`)

### Changelog
- **0.1.0 (2026-12-14)** — Borrador inicial. Está escrito a partir del pedido del área del
  4/12/2026 y de sus respuestas del 14/12/2026.

---

## 0. Origen

Este spec sale del documento del área de Vivienda
`docs/context/areas/secretaria_Vivienda/Observaciones y pedidos para la App GestorCoop 20261210.pdf`,
sección *"módulo de gestión de visitas a obra para CCyA y CH"*:

> En cada sección de porcentaje de avance habilitar la posibilidad de "marcar" o señalar que la
> obra de esa localidad llegó a ese porcentaje y hay que gestionar el viaje para constatar ese
> avance de obra. Luego establecer un plazo de tiempo para que se realice la constatación. Que se
> pueda habilitar o deshabilitar la constatación y que se pueda editar después el período.
> Agregar una vista de calendario […] tanto del programa CCyA como CH para analizar
> superposiciones para el caso de coordinar visitas conjuntas, o no. Ningún dato funciona como
> condicionante para otra tarea, solamente es un registro. La coordinación de la logística de los
> viajes se hará de forma manual, POR AHORA.

**Respuestas del área (2026-12-14):**

| Pregunta | Respuesta |
|---|---|
| ¿Quién habilita? | El área técnica. |
| ¿Alcanza con un período? | Sí, solo el período (desde / hasta). |
| ¿Se registra la visita realizada? | No como dato aparte: cuando se hace, se carga la medición. La fecha de esa medición ya se muestra en la tarjeta de cada hito. |
| ¿Programas? | Por ahora solo Cordón Cuneta y Córdoba Hogar. Mi Lugar lo carga Hábitat, y el área va a averiguar quién es el responsable. |
| ¿Calendario? | Sí. |

## 1. Propósito

Registrar, por expediente y por hito de avance (40 / 70 / 100%), que la obra **está lista para
que se constate ese avance**, y el **período** en que debe hacerse la visita. Mostrar todas las
constataciones de CC y CH en un **calendario** para ver cuándo se superponen y decidir si se
coordinan visitas conjuntas.

Es **solo un registro**: no habilita ni bloquea ninguna otra acción. No condiciona la carga de
mediciones, ni el pago de hitos, ni el Estado del expediente.

## 2. Alcance

### Incluido
- Una constatación por expediente y por hito (`40`, `70`, `100`), con estado
  habilitada/deshabilitada y período desde/hasta. Las dos cosas se pueden editar.
- La carga se hace desde la tarjeta de cada hito en la "Ejecución de obra" del Checklist Técnico.
- Una vista de calendario mensual con las constataciones habilitadas de CC y CH, con el color de
  cada programa.
- Programas: `cc` y `ch`.

### Fuera de alcance
- Mi Lugar, hasta que el área confirme quién es el responsable en Hábitat.
- La logística de los viajes (vehículo, personas, agenda): "se hará de forma manual, POR AHORA".
- Registrar la visita realizada: la medición ya la registra (§0).
- Avisos y notificaciones automáticas (por ejemplo, "vence el período"). Se pueden evaluar después
  con el módulo `notificaciones`.
- El hito `anticipo`, que es financiero y no se constata en obra.

## 3. Modelo de datos

Migración `0049`. Tabla nueva:

```
viv_checklist_constatacion
id                UUID PK
checklist_id      UUID NOT NULL REFERENCES viv_checklist_tecnico(id) ON DELETE CASCADE
hito              VARCHAR(10) NOT NULL CHECK (hito IN ('40','70','100'))
habilitada        BOOLEAN NOT NULL DEFAULT true
fecha_desde       DATE NOT NULL
fecha_hasta       DATE NOT NULL
created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
created_by        VARCHAR(200) NULL
created_by_nombre VARCHAR(255) NULL
updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
updated_by        VARCHAR(200) NULL
deleted_at        TIMESTAMPTZ NULL

UNIQUE (checklist_id, hito)
CHECK (fecha_hasta >= fecha_desde)
```

- **Una fila por expediente y por hito.** "Deshabilitar" no la borra: pone `habilitada = false` y
  conserva el período, así que volver a habilitarla lo recupera.
- **Fechas:** pueden ser futuras (el período se fija antes del viaje) o pasadas (una carga tardía).
  No se valida contra la fecha de medición: ningún dato condiciona a otro.
- **Historial:** cada alta o cambio se guarda en `viv_audit_log` (antes y después). Sin tabla de
  historial propia.
- **Programa:** solo se permite si `viv_checklist_tecnico.programa` es `cc` o `ch`. Con `ml`
  devuelve `422 PROGRAMA_SIN_CONSTATACION`.

## 4. Endpoints

Base: `/api/v1/vivienda/checklist-tecnico`

```
GET  /{programa}/{entidad_id}/constataciones         # las 3 posibles (40/70/100), con null donde no hay fila
PUT  /{programa}/{entidad_id}/constataciones/{hito}  # body: habilitada, fecha_desde, fecha_hasta — alta o edición
GET  /constataciones?desde=YYYY-MM-DD&hasta=YYYY-MM-DD[&programa=cc|ch][&incluir_deshabilitadas=false]
                                                     # calendario: períodos que se cruzan con [desde, hasta]
```

- `PUT` es idempotente (upsert por `(checklist_id, hito)`) y responde `422` si
  `fecha_hasta < fecha_desde`, si el hito no es 40/70/100 o si el programa es `ml`. Crea el
  checklist on-the-fly, igual que el resto del módulo.
- `GET /constataciones` (calendario) devuelve por fila: `programa`, `entidad_id`, `nombre`
  (localidad o municipio), `departamento`, `hito`, `habilitada`, `fecha_desde`, `fecha_hasta` y,
  solo informativa, `fecha_medicion_hito` (§5.6 del spec del checklist), para ver de un vistazo si
  ese avance ya se midió. El rango `desde`–`hasta` es obligatorio y no puede pasar de 120 días; así
  queda acotado, como pide la convención de paginación.
- **Permisos**: igual que el resto del módulo. Lectura con `ROLES_LECTURA` y el área `checklist` o
  `cc`/`ch`; escritura con `require_edicion(("checklist",), *ROLES_ESCRITURA)`, porque el área técnica
  es la que habilita.
- **Gateway**: 3 paths nuevos, cada uno con su `options:` (`security: []`), y una config nueva
  `ministerio-config-v{YYYYMMDD}`. El literal `constataciones` queda en el mismo nivel que
  `{programa}`, así que conviene llamarlo `/checklist-tecnico-constataciones` (con guion, misma
  convención que `programas-tablero`) para evitar el 404 de ruteo del API Gateway. Hay que confirmarlo
  al implementar.

## 5. Frontend

### 5.1 En el Checklist Técnico (tarjeta de cada hito 40 / 70 / 100, solo CC y CH)
- Un bloque **"Constatación"** con un interruptor *Habilitada* y dos fechas, *desde* y *hasta*.
  Se guarda solo (autosave, como el resto del módulo).
- Si está habilitada, la tarjeta muestra una etiqueta *"Constatar del dd/mm al dd/mm"*, en ámbar
  mientras el período está vigente o por venir y en gris si ya pasó.
- La fecha de medición del hito ("Medido dd/mm") sigue donde está. Es la constancia de que la visita
  se hizo (respuesta del área).

### 5.2 Calendario — ruta nueva `/vivienda/constataciones`
- Una grilla mensual propia (7 columnas, CSS grid), sin librería nueva. Cada constatación es una
  barra que ocupa los días de su período, con el color del programa (`programaVisual.tsx`:
  CC naranja, CH celeste) y el texto "Localidad · 40%".
- Los días con barras de más de una localidad se resaltan, porque son superposiciones posibles
  para una visita conjunta.
- Filtros: programa (CC / CH / ambos), departamento y "mostrar deshabilitadas" (en gris).
- Navegación con mes anterior, mes siguiente y hoy, y una vista de lista del mes, ordenada por
  fecha desde, que sirve para imprimir.
- Al hacer clic en una barra se abre el expediente en el Checklist Técnico
  (`/vivienda/checklist-tecnico?programa=cc&entidad=<id>`, que ya existe).
- Navegación: un ítem nuevo en Vivienda, visible para quien tenga el área `checklist`, `cc` o `ch`.

### 5.3 Paneles CC / CH (opcional, se decide en review)
- En el tooltip de los chips de hito: "Constatación dd/mm–dd/mm".

## 6. Criterios de aceptación
- [ ] Migración `0049` aditiva y reversible (`downgrade -1` / `upgrade head`).
- [ ] Habilitar, deshabilitar y volver a habilitar una constatación conserva el período; cada
      cambio queda en el audit log.
- [ ] `PUT` con `hasta < desde`, con hito `anticipo` o con programa `ml` → `422`.
- [ ] El calendario muestra solo las constataciones habilitadas de CC y CH que se cruzan con el
      mes, y resalta los días con más de una.
- [ ] Ninguna constatación bloquea ni cambia mediciones, pagos ni estados.
- [ ] Consulta y Autoridad leen pero no escriben (`403`). Un Operador sin el área `checklist` en
      edición no escribe (`403 AREA_SIN_ACCESO`).

## 7. Preguntas abiertas
1. ¿Un período vencido sin medición debería destacarse en el calendario (en rojo)? Hoy el borrador
   lo muestra en gris, que es neutro.
2. ¿Hace falta ver el calendario desde el panel de CC/CH o alcanza con su propia pantalla?
3. Mi Lugar: queda pendiente quién es el responsable en Hábitat (lo averigua el área).
