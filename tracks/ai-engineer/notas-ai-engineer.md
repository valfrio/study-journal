# Apuntes — Python AI Engineer Stack
> Generado: 2026-04-17
> Nivel inicial: Novato absoluto
> Metodología: Retrieval Practice + Self-Explanation + Worked Examples

---

## Cómo usar este archivo
Este archivo se actualiza al final de cada concepto estudiado.
NO es documentación — es lo que TÚ entendiste, con tus palabras.
Cada entrada tiene: definición propia, ejemplo, errores cometidos.

---

## Concepto 1 — Qué es un LLM
> Completado: 2026-04-17 | Andamiaje: Novato | Intentos: 1

**Con mis palabras:** Transforma el texto en números, hace operaciones matemáticas, elige el token más probable, genera la respuesta.

**Matiz añadido:** La generación es token por token — cada nuevo token se predice condicionado por todos los anteriores (los del input + los ya generados).

**Confianza final:** Alta.

---

## Concepto 2 — Qué es un token
> Completado: 2026-04-17 | Andamiaje: Novato | Intentos: 1

**Con mis palabras:** Extracto de texto (no una palabra entera, no una letra). El modelo olvida lo que no está en su ventana de contexto.

**Error corregido:** Al principio dije "extracto numerizado". Un token NO es un número — es un trozo de texto al que se le asigna un ID numérico aparte. El token es `"Chat"`, el ID es `7454`.

**Clave nueva:** BPE (Byte-Pair Encoding) fusiona los pares de caracteres más frecuentes en el corpus de entrenamiento. Por eso palabras comunes = 1 token, palabras raras = varios. Español es menos eficiente que inglés en tokens/palabra.

**Confianza final:** Media-alta (el matiz texto vs número me lo llevo claro).

---

## Concepto 3 — Qué es un embedding
> Completado: 2026-04-17 | Andamiaje: Novato | Intentos: 1

**Con mis palabras:** Representación vectorial de un texto en vectores n-dimensionales. Permite abstraer la búsqueda exacta: buscar un concepto, no su instancia léxica concreta.

**Ejemplo propio:** "médico" y "doctor" tienen embeddings casi idénticos → búsqueda por significado, no por palabra exacta.

**Escala mental:** `text-embedding-3-small` produce vectores de 1536 dimensiones. La distancia entre dos vectores mide similitud semántica.

**Confianza final:** Alta.

---

## Concepto 4 — Diferencia entre modelo y API
> Completado: 2026-04-17 | Andamiaje: Novato | Intentos: 1

**Con mis palabras:** El modelo son los pesos (archivo). La API es el canal para hablar con él. Si "uso Claude", no tengo el modelo — llamo a la API de Anthropic. Si quiero modelo local: no pago por tokens pero asumo coste enorme de infra de cómputo.

**Ventajas locales que añadí yo:** infra cara, pero ganas privacidad (datos sensibles no salen) y latencia constante (offline / sin depender de terceros).

**3 combinaciones posibles:** modelo cerrado + API terceros (lo común), modelo abierto + API propia (Ollama local), modelo abierto + API terceros (Groq, Together.ai).

**Confianza final:** Alta.

---

## Exit Gate Fase 0 — Síntesis
> Completado: 2026-04-17 | Intentos: 2 (falló el primero)

**Flujo completo cuando escribo "¿Qué es Python?" en ChatGPT:**

1. Navegador → petición HTTPS al backend de OpenAI.
2. Se tokeniza el texto.
3. Dentro del modelo, los tokens se mapean a embeddings (vectores internos — primera capa del transformer).
4. El modelo predice el siguiente token condicionado por el contexto y los tokens ya generados. Todo basado en los pesos aprendidos durante entrenamiento — NO busca en bases de datos externas.
5. Se genera token a token hasta fin.
6. La API devuelve la respuesta al navegador.

**Error que cometí (1º intento):** Dije que se hacía "búsqueda semántica de vectores parecidos" — eso es RAG, NO un LLM a pelo. Un LLM normal no busca en ninguna base de datos: todo el conocimiento está fosilizado en sus pesos. La búsqueda vectorial es un sistema EXTERNO que se monta aparte para aumentar al LLM con información propia.

**Distinción clave para recordar:**
- LLM solo → tokens → transformer → predicción (sin buscar fuera)
- RAG → query → embedding → búsqueda en vector DB → contexto → LLM

**Confianza final:** Alta, tras la corrección.
