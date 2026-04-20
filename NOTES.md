# Hannah Lab ROI Calculator — Change Log

Single-file Spanish-language ROI calculator at `index.html`. Helps Peruvian
prospects visualize the hidden cost of manual work so automation feels like
money redirection, not a new expense.

## Brand + visual identity

- Fonts: DM Sans (body) + Space Mono (numerics) via Google Fonts.
- Palette: `#C8FF00` green accent, `#1A1A1A` black, white surfaces, muted grays.
- Header logo: `<img src="logo.png">` at 110px (70px mobile), replacing text.
- Header meta: "¿Cómo usar?" button with green dot + `hannahlab.com` tag.
- CTA: WhatsApp button linking to `wa.me/51925223153`.
- Meta viewport: `maximum-scale=1.0`; html/body `overflow-x: hidden; width: 100%`
  to kill mobile horizontal scroll.

## Calculator model (final state)

Per-role inputs (5 fields per row):
1. `Cantidad` — how many employees in this role
2. `Sueldo mensual (S/)` — monthly salary
3. `Horas trabajadas` — monthly hours worked at the company (jornada mensual: 160 = 40HH/sem, 192 = 48HH/sem; hint: "horas al mes · 160 = 40HH · 192 = 48HH")
4. `Horas por proyecto` — monthly hours dedicated to this specific process/task
5. `Tipo de empleado` — role description (text, above the numeric row)

Formulas:
```js
costoHora = sueldo / horasMes          // horasMes is direct monthly hours (160, 192, etc.)
costoRol  = costoHora * horas * cantidad
```

Aggregates use `totalJornada += horasMes * cantidad` so
`% dedicación` is weighted by headcount.

Verified example: Asistente ×3 @ S/2500, 24h/proy, 160h/mes →
costoHora S/15.63, costoRol S/1,125/mes, dedicación 15%.

## Results UI

- 5 stat cards (3 cols desktop, 1 col mobile):
  Costo mensual · Costo anual · Equivalente en sueldos · Con automatización
  ahorras (highlighted) · % jornada en tareas manuales.
- 6-column breakdown table: Proceso | Empleados | Hrs/proy. | % Dedicac. |
  Mensual | Anual.
- Dynamic insight: "Tu equipo invierte **X horas al mes** — el **Y%** de su
  jornada — en procesos manuales. Eso representa **S/ X al mes** en planilla
  invisible. En un año son **S/ X** que podrías redirigir a crecimiento."
- Peruvian formatting via `toLocaleString('es-PE')`; `fmtSoles`/`fmtNum`
  display zero as `S/ 0` (not `--`); salary average is weighted by `cantidad`.

## Interactive tutorial (4 steps)

- Persistence: `localStorage` key `hannah_roi_tutorial_seen_v1`.
- Auto-open on first visit: uses `document.readyState === 'complete'` check
  so it fires on `file://` too, with a 600ms delay; otherwise waits for
  `load`.
- Spotlight overlay: fixed-positioned highlight + tooltip driven by
  `getBoundingClientRect()`.
- Scroll tracking: `cancelAnimationFrame`-based loop that always repositions
  on the next frame without queuing; transition disabled during scroll, then
  re-enabled after 150ms so the highlight snaps smoothly.
- Off-screen handling: `positionTutorial` runs scroll-into-view BEFORE the
  mobile width check, then re-calls itself after 400ms.
- Mobile (≤640px): tooltip pinned to `bottom:16px; left:16px; right:16px`
  via early-return in `positionTutorial`.
- Dismissal: ESC key or clicking the mask closes it.
- Mask has no `backdrop-filter: blur` (removed per user request).
- Step 2 copy: "Indica los empleados involucrados: tipo, cuántos son, sueldo
  mensual, sus horas trabajadas al mes (160 = 40HH, 192 = 48HH) y cuántas
  horas por proyecto dedican a esta tarea."

## Layout + responsive

- Sticky header.
- Grid layout for form + results sections.
- Breakpoints at 640px and 960px.
- `field-row-5` (new) collapses to 2 columns on mobile; replaces `field-row-4`
  in the role numeric inputs.

## State shape

```js
newRole() => { id, tipo:'', cantidad:'', sueldo:'', horas:'', horasMes:'' }
//            horas    = Horas por proyecto (dedicated to this process)
//            horasMes = Horas trabajadas (jornada mensual: 160, 192...)
```

Event delegation on the container using `data-*` attributes.

## History of model changes

1. Initial: divided by hardcoded 160 hrs/month.
2. Added per-role `horasLab` field for jornada mensual.
3. Switched to weekly hours × 4.33 (removed `horasLab`).
4. Reverted to monthly hours + `horasLab` (placeholder 160, label
   "Jornada mensual").
5. Weekly hours × 4.33: `horasLab` = weekly hours (placeholder 40, label
   "Horas/semana en la empresa"), multiplied by 4.33 inside the formula.
6. **Final:** Replaced weekly-hours field with direct monthly hours field
   (`horasMes`, label "Horas trabajadas", placeholder 160, hint
   "horas al mes · 160 = 40HH · 192 = 48HH"). Renamed "Horas/mes en esta
   tarea" → "Horas por proyecto" (`horas` field unchanged). Grid updated
   from `field-row-4` to `field-row-5`.
