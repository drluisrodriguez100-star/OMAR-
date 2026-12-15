# OMAR- — instrucciones permanentes

## Agenda de camas UTI-1 (camas 20–28) — `camas/index.html`
Artifact slug `aaac7a96-1bb7-482e-bfcc-048b610e3be5` · un documento por cama en `camas/c20..c28`.

### Formato de hallazgos (SIEMPRE así, cada pase de sala)
Cada hallazgo va en `rev[]` con:
- `lv`: `critica` (rojo, atender primero) · `importante` (naranja, resolver hoy) · `mejora` (amarillo, o cerca de la meta) · `ok` (verde, en meta).
- `q`: el hallazgo, corto.
- `hoy`: la acción concreta de HOY ("Hoy: …").
- `d`: datos que lo sostienen (valores, fechas, hoja de indicaciones).
- `g`: guía que lo respalda (KDIGO, SCCM, SSC, ASHP/IDSA, ESC, AABB, etc.).
- `f`: fecha de apertura (YYYY-MM-DD); `okf`: fecha de resolución.
- Máximo 1–2 `critica` nuevas por cama por día; lo demás `importante`/`mejora`.
- No duplicar: si el hallazgo sigue, se mantiene el mismo id (cuenta como persistente ≥ 48 h).
- Las alertas son sugerencias ("considerar/verificar"); decide el médico.
- El usuario los tilda en la pestaña Tareas (o en la cama). Respetar lo que borró o resolvió: ante `version_mismatch`, volver a leer y no reponerlo.

### Reglas de privacidad y operación
- Nunca guardar nombre, DNI ni número de HC: solo cama, sexo, edad o iniciales.
- Altas y cambios de cama solo cuando el usuario lo informa.
- No modificar el Doc "Novedades claude 1" salvo pedido explícito.
- No copiar marca ni logo de la institución.
- Push solo a la rama de desarrollo asignada.
