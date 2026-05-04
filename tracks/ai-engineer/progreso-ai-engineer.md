# Tracker de Progreso — Python AI Engineer Stack
> Inicio: 2026-04-17 | Nivel inicial: Novato absoluto

## Estado actual

**Fase actual:** 1 — Llamadas a LLM sin frameworks (Fase 0 completada ✅)
**Andamiaje:** Novato absoluto → bajará a Principiante al pasar Fase 1
**Proyecto semilla:** No iniciado (empieza en Fase 2)

---

## Conceptos

| Concepto | Fase | Estado | Intentos | Últ. repaso | Próx. repaso |
|----------|------|--------|----------|-------------|--------------|
| Qué es un LLM | 0 | ✅ | 1 | 2026-04-17 | 2026-04-18 (R1) |
| Qué es un token | 0 | ✅ | 1 | 2026-04-17 | 2026-04-18 (R1) |
| Qué es un embedding | 0 | ✅ | 1 | 2026-04-17 | 2026-04-18 (R1) |
| Modelo vs API | 0 | ✅ | 1 | 2026-04-17 | 2026-04-18 (R1) |
| Síntesis Fase 0 (exit gate) | 0 | ✅ | 2 | 2026-04-17 | 2026-04-18 (R1) |

**Estados:** ✅ Completado · ⚠️ FALLADO · 🔄 Pendiente repaso · ⬜ No visto

---

## Calibración metacognitiva

| Sesión | Confianza media declarada | Precisión real | Tendencia |
|--------|--------------------------|----------------|-----------|
| 2026-04-17 (exit gate Fase 0) | 80% → 70% | ~50% → ~95% | Primero sobreestimó, luego infraestimó → recalibrando |

**Tendencia:** En recalibración. Primer intento sobreestimó (80% declarado / 50% real). Bajó a 70% en el segundo intento cuando la precisión real era 95%. Oscilando pero mejorando.

**Nota clave:** Cuando diga "80%" la primera vez sobre un tema nuevo, probable que la realidad esté entre 50-65%. Conviene rebajar confianza inicial hasta tener más señal.

---

## Proyecto semilla

**Estado:** No iniciado
**Features completadas:**
**Próximo paso:** Se definirá al llegar a Fase 2 (chatbot de PDF con RAG manual)

---

## Conceptos FALLADOS (pendientes de práctica deliberada)

### Exit gate Fase 0 — intento 1 (2026-04-17)
- **Error:** Confundí el flujo de un LLM a pelo con el flujo de RAG. Dije que ChatGPT "hace búsqueda semántica de vectores parecidos" — FALSO. Un LLM solo usa sus pesos entrenados, no busca en ninguna base de datos externa.
- **Corrección fijada:** RAG = sistema externo con vector DB + embeddings + búsqueda. LLM puro = tokens → transformer → predicción (todo interno).
- **Repaso reforzado:** Cuando lleguemos a Fase 2, verificar que esta distinción sigue clara.
