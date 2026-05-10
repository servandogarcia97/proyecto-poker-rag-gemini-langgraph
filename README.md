# Proyecto Poker RAG

Asistente educativo sobre poker Spin & Go construido con Gemini, ChromaDB y LangGraph.

## Contenido

- Notebook principal: [notebooks/asistente_poker_rag_langgraph.ipynb](notebooks/asistente_poker_rag_langgraph.ipynb)
- Corpus local reutilizable: `notebooks/data/raw/`
- Base vectorial persistida: `data/chroma_db_v2/`

## Requisitos

- Python 3.10+
- Una clave válida en `.env` con `GOOGLE_API_KEY=...`

## Instalación

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Ejecución recomendada

1. Abre el notebook `notebooks/asistente_poker_rag_langgraph.ipynb`.
2. Ejecuta las celdas en orden.
3. Si ya existe corpus local en `notebooks/data/raw/`, el notebook reutiliza esos documentos y evita depender del scraping.
4. Si ya existe `data/chroma_db_v2/`, la base vectorial se carga sin reindexar desde cero.

## Resultado esperado

El cuaderno deja preparado:

- Un flujo RAG funcional con recuperación semántica.
- Un agente LangGraph con memoria por `thread_id`.
- Una demo de memoria conversacional.
- Preguntas documentadas para la entrega.
- Inspección manual de fuentes recuperadas para justificar las respuestas.

## Limitaciones

- El asistente no sustituye tablas Nash ni software de estudio específico.
- Debe responder únicamente con base en el corpus cargado.
- El scraping es opcional y puede fallar si el sitio fuente cambia o no hay red.
