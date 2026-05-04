# Plan de Aprendizaje — Python AI Engineer Stack (v2)

> **v2 — 2026-04-17:** Reorganizado con énfasis en Python idiomático, LangChain en profundidad y LangGraph como fase propia. Las fases de LlamaIndex, vector DBs alternativas y despliegue quedan en "vista rápida" (1 sesión conceptual cada una). Python avanzado (decoradores avanzados, packaging, testing pro, OOP profunda) se aborda en una track separada de **certificación Python** posterior.

Stack objetivo: Python · LangChain · LangGraph · ChromaDB · APIs LLM

---

## Fase 0 — Cómo funciona un LLM ✅ COMPLETADA (2026-04-17)
**Esfuerzo:** 2-3 horas | **Tipo:** Conceptual

Conceptos cubiertos: LLM, tokens, embeddings, modelo vs API.

---

## Fase 1 — Python idiomático para IA + Llamadas a LLM (EXPANDIDA)
**Esfuerzo estimado:** 1-2 días | **Tipo:** Código Python

### Por qué expandida
LangChain y LangGraph asumen un Python idiomático moderno. Sin esto, las fases siguientes son "magia incomprensible". Solo cubrimos lo que el stack IA usa todos los días — el resto va a la track de certificación Python.

### Bloque A — Python idiomático esencial para IA
- **Pydantic v2:** `BaseModel`, `Field`, validación, `model_dump()`. → CRÍTICO porque LangChain modela todo con Pydantic.
- **Type hints avanzados:** `Optional`, `Union`, `Literal`, `TypedDict`, `Annotated`. → LangGraph usa `TypedDict` para definir estado del grafo.
- **`async`/`await` básico:** corutinas, `asyncio.run`, `gather`. → LangChain expone `ainvoke`, `astream`, `abatch` y la doc va medio en async.

### Bloque B — Setup pro
- `uv` (gestor moderno) o `venv` + `pyproject.toml`
- `python-dotenv` y manejo de `.env`
- Estructura de proyecto Python para apps LLM

### Bloque C — Llamadas a LLM con OpenAI SDK directo
- Estructura de mensajes: `system`, `user`, `assistant`
- Llamada básica + lectura de respuesta
- **Streaming** de respuestas
- **Structured outputs con Pydantic** (response_format)
- **Function calling / tool use** nativo
- Contar tokens con `tiktoken`
- Manejo de errores, rate limits, retries con `tenacity`

### Proyecto cumbre Fase 1
CLI chatbot que:
- Mantiene historial persistente en disco
- Usa streaming en la respuesta
- Extrae structured output (ej: detecta entidades mencionadas con Pydantic)
- Maneja rate limits con retries

### Recursos
- Documentación oficial OpenAI Python SDK
- Pydantic v2 docs (sección "Models" + "Validators")
- `pip install openai python-dotenv pydantic tiktoken tenacity`

---

## Fase 2 — RAG manual desde cero
**Esfuerzo estimado:** 2-3 días | **Tipo:** Python puro, sin frameworks IA

### Por qué hacerlo manual antes de LangChain
Si saltas directamente a LangChain RAG, los retrievers son magia. Hacerlo a mano (chunking → embeddings → vector store → similarity search → prompt augmentation) te deja entender qué hace el framework por debajo.

### Pipeline completo
```
Documentos PDF/TXT
      ↓
Chunking (trocear texto en fragmentos)
      ↓
Embeddings (convertir cada chunk a vector numérico)
      ↓
Vector DB — guardar los vectores (ChromaDB local)
      ↓
--- En tiempo de consulta ---
Query del usuario → Embedding
      ↓
Búsqueda por similitud coseno: chunks más similares
      ↓
LLM genera respuesta con ese contexto
```

### Qué aprender
- Extraer texto de PDFs (`pypdf`)
- Estrategias de chunking: tamaño fijo, por párrafos, recursive, overlap
- Generar embeddings con `text-embedding-3-small`
- Instalar y usar ChromaDB en local (modo persistente)
- Búsqueda por similitud coseno
- Construir el prompt con contexto recuperado
- Evaluar calidad: qué pasa si el chunking es malo

### Proyecto cumbre Fase 2
Chatbot que responde preguntas sobre un PDF de tu elección. Sin LangChain, sin nada de azúcar.

### Instalación
```bash
pip install openai chromadb pypdf python-dotenv
```

---

## Fase 3 — LangChain a fondo (MUY EXPANDIDA)
**Esfuerzo estimado:** 4-5 días | **Tipo:** Framework — núcleo del stack

### Subdivisión en 8 sub-fases

#### 3a. LCEL fundamentals
- `Runnable` y la interfaz unificada
- `RunnableSequence`, `RunnableParallel`, `RunnablePassthrough`, `RunnableLambda`
- El operador `|` y por qué es el núcleo de todo LangChain moderno
- `.invoke()` vs `.ainvoke()` vs `.stream()` vs `.batch()`

#### 3b. Prompts y output parsers
- `ChatPromptTemplate`, `PromptTemplate`
- `MessagesPlaceholder` para historial
- `StrOutputParser`, `JsonOutputParser`
- `PydanticOutputParser`

#### 3c. Structured outputs
- `.with_structured_output()` con Pydantic
- Cuándo usar function calling vs JSON mode vs structured outputs nativos

#### 3d. Memory & message history
- `BaseChatMessageHistory`
- `RunnableWithMessageHistory`
- `InMemoryChatMessageHistory` vs persistencia (FileChatMessageHistory, RedisChatMessageHistory)
- Summarization de historial largo

#### 3e. RAG con LangChain
- `Document`, `DocumentLoader`, `TextSplitter`
- `VectorStore`, `Retriever`, `MultiQueryRetriever`, `ContextualCompressionRetriever`
- Comparación línea a línea con la implementación manual de Fase 2 → ver qué desaparece y qué aparece
- Ensemble retrievers, hybrid search

#### 3f. Tools
- `@tool` decorator
- `StructuredTool` con args Pydantic
- Tool calling: `bind_tools`, `tool_calls` en respuestas

#### 3g. Agents (clásico)
- `create_react_agent`
- `AgentExecutor`
- Por qué los agentes clásicos están siendo reemplazados por LangGraph (transición a Fase 4)

#### 3h. Observability & debugging
- Callbacks
- `LangSmith` para tracing
- Cómo debuggear cadenas que fallan

### Proyecto cumbre Fase 3
Agente RAG sobre PDFs con tools (calculadora + búsqueda web), memoria de conversación persistente, streaming, trazas en LangSmith.

### Instalación
```bash
pip install langchain langchain-openai langchain-community langchain-chroma langsmith
```

---

## Fase 4 — LangGraph en profundidad (NUEVA — fase propia)
**Esfuerzo estimado:** 3-4 días | **Tipo:** Framework de orquestación de agentes

### Por qué fase propia
LangGraph es el sucesor de los agentes clásicos de LangChain. La industria está migrando ahí. No es un sub-bullet, es el futuro de los agentes en producción.

### Qué aprender
- **Estado tipado con `TypedDict`** — la definición del estado del grafo es lo primero
- **Nodos y edges** — funciones que transforman estado, edges condicionales
- **Ciclos** — algo que LCEL puro no soporta limpiamente
- **`StateGraph` vs `MessageGraph`**
- **Reducers** — cómo se actualiza el estado (overwrite vs append)
- **Checkpointing** — persistir el estado del grafo entre invocaciones
- **Human-in-the-loop** — pausar el grafo y esperar input humano
- **Subgraphs** — composición
- **Multi-agente** — patrones supervisor, hierarchical, swarm
- **Streaming de eventos** del grafo

### Patrones canónicos a implementar
1. **ReAct agent** — el patrón básico, pero implementado con LangGraph
2. **Plan-and-execute** — agente que primero planifica y luego ejecuta
3. **Reflection** — agente que critica y mejora su propia salida
4. **Supervisor multi-agente** — un agente que coordina especialistas

### Proyecto cumbre Fase 4
Agente investigador con plan-and-execute: recibe una pregunta compleja, descompone en sub-tareas, ejecuta cada una con tools (RAG sobre tus docs + búsqueda web), reflexiona sobre los resultados y compone respuesta final. Con checkpointing para poder reanudar.

### Instalación
```bash
pip install langgraph langgraph-checkpoint-sqlite
```

### Recursos
- docs.langchain.com/langgraph
- "LangGraph Quickstart" + "Multi-Agent Workflows" tutorials

---

## Fase 5 — LlamaIndex (vista rápida)
**Esfuerzo estimado:** 1 sesión | **Tipo:** Conceptual + código mínimo

### Objetivo
Saber qué problema resuelve mejor que LangChain, código mínimo funcional, criterio de cuándo usarlo.

### Qué cubrir (sin proyecto)
- `Document`, `Node`, `VectorStoreIndex`, `QueryEngine`
- `SimpleDirectoryReader` para ingesta masiva
- Por qué LlamaIndex es más opinado que LangChain para RAG puro
- Cuándo usar cada uno: LangChain para agentes complejos / LangGraph para flujos / LlamaIndex para RAG sobre grandes volúmenes de docs

```bash
pip install llama-index
```

---

## Fase 6 — Bases de datos vectoriales (vista rápida)
**Esfuerzo estimado:** 1 sesión | **Tipo:** Panorama

### Objetivo
Saber qué hay y cómo elegir, sin migrar el proyecto.

### Panorama
| BD | Cuándo |
|---|---|
| **Chroma** | Local, dev, proyectos pequeños (lo que usaste en Fase 2) |
| **Qdrant** | Open source, producción, alto rendimiento, fácil con Docker |
| **Pinecone** | Cloud managed, sin infraestructura |
| **pgvector** | Si ya tienes PostgreSQL |
| **FAISS** | En memoria, muy rápido, sin persistencia |
| **Weaviate** | Enterprise, multimodal |

### Conceptos
- Diferencia in-memory / persistente / cloud
- Índices HNSW vs IVF (conceptual)
- Métricas: coseno, euclidiana, producto punto
- Híbrido (semántico + keyword) con BM25

---

## Fase 7 — Despliegue (vista rápida)
**Esfuerzo estimado:** 1 sesión | **Tipo:** Conceptual + receta mínima

### Objetivo
Saber cómo se pone esto en producción sin construir el deploy completo.

### Cubrir
- **FastAPI** wrap del agente como API REST (endpoint mínimo)
- **Dockerfile** mínimo para la aplicación
- **Variables de entorno** y configuración para producción
- **Ollama** para modelos open source locales (cuándo y por qué)
- **vLLM** como servidor de inferencia en producción (cuándo)
- Modelos open source relevantes: `llama3.2`, `mistral`, `qwen2.5`, `nomic-embed-text`

---

## Resumen de esfuerzo total

| Fase | Esfuerzo | Tipo |
|---|---|---|
| 0 ✅ | 2-3 horas | Conceptual |
| 1 | 1-2 días | Código + Python idiomático |
| 2 | 2-3 días | Código sin frameworks |
| 3 | 4-5 días | LangChain a fondo |
| 4 | 3-4 días | LangGraph a fondo |
| 5 | 1 sesión | Vista rápida LlamaIndex |
| 6 | 1 sesión | Vista rápida Vector DBs |
| 7 | 1 sesión | Vista rápida Despliegue |

**Total estimado:** 11-16 días de trabajo efectivo + sesiones cortas.

---

## Track futura (separada, no incluida aquí)
- **Certificación Python** — Python avanzado completo: OOP profunda, decoradores, descriptores, metaclases, generadores custom, packaging y distribución, testing con pytest a fondo, profiling, concurrencia avanzada.
