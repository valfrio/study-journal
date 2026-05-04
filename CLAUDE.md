# CLAUDE.md — Instrucciones para sesiones de estudio

> Este repositorio es el cuaderno de estudio personal de Salva. Contiene tracks de aprendizaje técnico (AI Engineer, futuras certificaciones, etc.) gestionados con la metodología `/profesor-claudio`.

---

## Cómo retomar una sesión de estudio desde cualquier dispositivo

### 1. Clonar el repo
```bash
git clone git@github.com:valfrio/study-journal.git
cd study-journal
```

### 2. Identificar la track activa
Cada track de estudio vive bajo `tracks/<nombre>/`. Para ver el estado actual, lee siempre estos tres archivos en orden:

1. **`tracks/<track>/progreso-<track>.md`** — qué fase y concepto estás cursando, qué has fallado, calibración metacognitiva.
2. **`tracks/<track>/planning-<track>.md`** — calendario de fases y repasos espaciados (R1, R2, R3, R4, R5).
3. **`tracks/<track>/notas-<track>.md`** — apuntes con tus palabras de cada concepto completado.

### 3. Continuar la sesión
Una vez instalado el comando `/profesor-claudio` (ver `Comandos claude/profesor-claudio` o el repo `valfrio/profesor-claudio`):

```
/profesor-claudio
```

Y elegir "Continuar donde lo dejé" → indicar fase y concepto desde el `progreso-<track>.md`.

---

## Metodología — resumen ejecutivo

Todas las tracks aplican la misma metodología basada en evidencia (cognitive science meta-analyses):

| Técnica | Efecto (d de Cohen) | Cómo se aplica |
|---|---|---|
| **Retrieval Practice** | d=0.62 | Cada concepto se cierra con un "retrieval check" (responder de memoria) |
| **Spaced Practice** | d=0.40 | Repasos a 1 → 3 → 7 → 14 → 30 días (R1-R5) |
| **Worked Examples + Fading** | d=0.57 | Ejemplo completo primero, andamiaje retirado progresivamente |
| **Interleaving** | d=0.43 | Mezclar conceptos relacionados en lugar de bloques masivos |
| **Self-Explanation** | d=0.55 | Explicar con tus palabras (no recitar) |
| **Metacognición calibrada** | d=0.48 | Declarar confianza ANTES de responder, comparar con precisión real |
| **Project-Based Learning** | d=0.41 | Proyecto cumbre por fase aplicando los conceptos |

**Exit Gate por fase:** se debe pasar una pregunta de síntesis que integre TODOS los conceptos de la fase. Si falla → corrección + reintento. No se avanza con conceptos rotos.

**Andamiaje inicial:** se ajusta al nivel real declarado al inicio (Novato / Principiante / Intermedio / Avanzado).

---

## Reglas de actualización de archivos

### `notas-<track>.md`
Al pasar el exit gate de **cada concepto**:
- Añadir entrada con: definición con palabras propias, ejemplo, errores cometidos, confianza final.

### `progreso-<track>.md`
- Al completar concepto: ✅ + intentos + fecha del próximo repaso.
- Al fallar: ⚠️ FALLADO + añadir a "práctica deliberada".
- Al pasar exit gate: actualizar calibración metacognitiva (confianza declarada vs precisión real).

### `planning-<track>.md`
- Al completar fase: marcar fecha real vs estimada.
- Al completar concepto: añadir fila al calendario de repasos con fechas concretas (R1=+1d, R2=+3d, R3=+7d, R4=+14d, R5=+30d).

---

## Reglas duras heredadas de `~/.claude/CLAUDE.md`

Aunque Claude no las vea automáticamente desde otro dispositivo, recordatorio:

1. **No dar la razón por defecto.** Contraargumentar cuando se detecte error de razonamiento. No empezar con "buen punto" ni "tiene sentido". Si el usuario tiene razón, decirlo brevemente y avanzar.
2. **Cuentas GitHub:** `salvaAppsur` para trabajo (org AppsurDesarrollo), `valfrio` para personal (este repo, profesor-claudio, etc.).
3. **Calibración del usuario:** Salva tiende a sobreestimar confianza ~80% en primer intento sobre tema nuevo (precisión real ~50%). Recalibra agresivamente. Cuando declare confianza alta sobre concepto recién visto, ser estricto en el retrieval check.

---

## Tracks activas

| Track | Estado | Última sesión |
|---|---|---|
| [`tracks/ai-engineer/`](tracks/ai-engineer/) | 🔵 En curso — Fase 1 pendiente de iniciar | 2026-04-17 |

---

## Tracks futuras planeadas

- **Python certification** (siguiente tras completar AI Engineer track)
