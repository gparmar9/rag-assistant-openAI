# Asistente turístico de Tenerife (RAG + LLM)

Entregable final del módulo de **Large Language Models** (Máster Pontia). Es un asistente conversacional que responde preguntas sobre turismo en Tenerife usando **RAG** (Retrieval-Augmented Generation) sobre una guía en PDF, mantiene **memoria de conversación** multi-turno y puede consultar el **tiempo meteorológico** mediante function calling.

## Características

- **RAG con citación de fuentes**: recupera fragmentos relevantes de la guía turística y cita página/chunk en cada respuesta.
- **Conversación multi-turno**: mantiene un historial (`chat_history`) para responder preguntas de seguimiento.
- **Control de longitud del historial**: recorta automáticamente los turnos más antiguos con `tiktoken` para no superar un límite de tokens.
- **Function calling**: herramienta `get_weather` que consulta la API de Open-Meteo y registra cada llamada en `get_weather.log`.
- **Streaming**: las respuestas pueden mostrarse en tiempo real, fragmento a fragmento.
- **Evaluación**: conjunto de prompts de prueba, métricas (tiempo, longitud, aciertos) con tabla y gráficos, y discusión de casos límite.

## Estructura del proyecto

```
.
├── asistente_rag.ipynb     # Notebook principal con todo el desarrollo
├── data/
│   └── TENERIFE.pdf         # Guía turística usada como base documental del RAG
├── docs/
│   └── Enunciado Entrega Final.pdf  # Enunciado de la práctica
├── requirements.txt         # Dependencias del proyecto
└── get_weather.log          # Log generado al ejecutar la herramienta del tiempo
```

## Tecnologías

- Python 3.11+
- [LangChain](https://www.langchain.com/) (`langchain-core`, `langchain-openai`, `langchain-community`)
- OpenAI: `gpt-4.1-mini` (chat) y `text-embedding-3-small` (embeddings)
- `InMemoryVectorStore` como vector store
- `tiktoken` para el control de tokens
- `matplotlib` para los gráficos de evaluación
- API de [Open-Meteo](https://open-meteo.com/) para los datos meteorológicos

## Instalación

1. Clona el repositorio y entra en la carpeta del proyecto.
2. Crea y activa un entorno virtual:

   ```bash
   py -3.11 -m venv .venv
   # Windows
   .venv\Scripts\activate
   # Linux/Mac
   source .venv/bin/activate
   ```

3. Instala las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

4. Crea un archivo `.env` en la raíz del proyecto con tu clave de OpenAI:

   ```
   OPENAI_API_KEY=tu_clave_aqui
   ```

## Uso

Abre `asistente_rag.ipynb` en Jupyter o en VS Code y ejecuta las celdas en orden. El notebook está organizado en secciones:

1. **Carga de credenciales**: lee la API key desde `.env`.
2. **Carga y preprocesado del PDF**: divide la guía de Tenerife en chunks.
3. **Embeddings y Vector Store (RAG)**: indexa los chunks y genera respuestas con citación de fuentes.
4. **Conversación multi-turno**: memoria conversacional y control de longitud del historial.
5. **Function calling**: herramienta `get_weather` con logging de errores.
6. **Streaming**: respuestas generadas en tiempo real.
7. **Evaluación y análisis crítico**: prompts de prueba, métricas, gráficos y limitaciones conocidas.

## Notas

- El índice del vector store se reconstruye en cada ejecución (no se persiste a disco).
- `get_weather` solo devuelve datos para fechas pasadas (API histórica de Open-Meteo).
