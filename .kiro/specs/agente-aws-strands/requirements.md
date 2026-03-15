# Requirements Document

## Introduction

Agente conversacional de consola construido con Strands Agents y Amazon Bedrock que actúa como arquitecto de soluciones AWS experto. El agente responde en español, utiliza herramientas personalizadas para estimar costos, recomendar arquitecturas y buscar servicios AWS, y persiste el historial de conversación entre sesiones.

## Glossary

- **Agent**: Instancia del agente conversacional basada en Strands Agents con modelo Claude 3.5 Sonnet vía Amazon Bedrock.
- **Tool**: Función Python decorada con `@tool` que el Agent puede invocar para realizar operaciones específicas.
- **Historial**: Archivo JSON (`historial.json`) que almacena todas las conversaciones previas con timestamp, pregunta y respuesta.
- **Session**: Ejecución del programa desde el inicio hasta que el usuario escribe `salir`, `exit` o `quit`.
- **CLI**: Interfaz de línea de comandos a través de la terminal.
- **Strands_Agents**: Framework de agentes de IA de AWS utilizado para construir el Agent.
- **Bedrock**: Servicio de Amazon que provee acceso a modelos fundacionales de IA generativa.

---

## Requirements

### Requirement 1: Inicialización del agente

**User Story:** As a developer, I want the agent to initialize with the correct model and tools, so that it is ready to answer AWS questions from the first interaction.

#### Acceptance Criteria

1. THE Agent SHALL use the model `us.anthropic.claude-3-5-sonnet-20241022-v2:0` via Amazon Bedrock with cross-region inference.
2. THE Agent SHALL load environment variables from `.env` before initializing.
3. THE Agent SHALL be configured with the tools: `estimar_costo_lambda`, `recomendar_arquitectura`, `buscar_servicio_aws`, `calculator` and `current_time`.
4. THE Agent SHALL use a system prompt that establishes its role as an expert AWS solutions architect that always responds in Spanish.
5. IF the `.env` file does not exist or required variables are missing, THEN THE Agent SHALL raise a descriptive error before starting the conversation loop.

---

### Requirement 2: Bucle de conversación interactiva

**User Story:** As a user, I want to interact with the agent through the terminal in a continuous loop, so that I can ask multiple AWS questions in a single session.

#### Acceptance Criteria

1. WHEN the CLI session starts, THE Agent SHALL display a startup message indicating it is ready and how to exit.
2. WHEN the user submits a non-empty input, THE Agent SHALL invoke the model and print the response to stdout.
3. WHEN the user submits an empty input, THE Agent SHALL ignore it and prompt again without invoking the model.
4. WHEN the user types `salir`, `exit` or `quit` (case-insensitive), THE Agent SHALL terminate the session gracefully.
5. WHILE the session is active, THE Agent SHALL preserve conversation context across turns within the same session.

---

### Requirement 3: Persistencia del historial de conversación

**User Story:** As a user, I want my conversation history to be saved between sessions, so that I can review past interactions.

#### Acceptance Criteria

1. WHEN a session starts, THE Historial SHALL be loaded from `historial.json` if the file exists.
2. IF `historial.json` does not exist, THEN THE Historial SHALL be initialized as an empty list without raising an error.
3. WHEN the user receives a response, THE Historial SHALL append an entry containing the UTC timestamp in ISO 8601 format, the user's question and the agent's response.
4. WHEN an entry is appended, THE Historial SHALL be persisted to `historial.json` with UTF-8 encoding and human-readable indentation.
5. THE Historial file SHALL be valid JSON at all times after each write operation.

---

### Requirement 4: Resumen del historial al iniciar

**User Story:** As a user, I want to see a summary of my previous conversations when I start a session, so that I have context about past interactions.

#### Acceptance Criteria

1. WHEN a session starts and the Historial contains at least one entry, THE Agent SHALL display the total number of conversations and the date range (first and last entry).
2. WHEN a session starts and the Historial contains at least one entry, THE Agent SHALL display the last 3 questions truncated to 60 characters with their timestamps.
3. WHEN a session starts and the Historial is empty, THE Agent SHALL display a message indicating there is no previous history.
4. THE Agent SHALL display the summary before the conversation loop begins.

---

### Requirement 5: Herramienta de estimación de costos Lambda

**User Story:** As a developer, I want to estimate the monthly cost of an AWS Lambda function, so that I can plan my infrastructure budget.

#### Acceptance Criteria

1. WHEN `estimar_costo_lambda` is invoked with `invocaciones`, `duracion_ms` and `memoria_mb`, THE Tool SHALL return a dict with `costo_requests_usd`, `costo_computo_usd` and `costo_total_usd`.
2. THE Tool SHALL apply the AWS Lambda free tier: 1,000,000 free requests per month and 400,000 free GB-seconds per month.
3. THE Tool SHALL use the public AWS Lambda pricing: $0.20 per million requests and $0.0000166667 per GB-second.
4. WHEN `invocaciones` is within the free tier, THE Tool SHALL return `costo_requests_usd` equal to 0.
5. WHEN GB-seconds used are within the free tier, THE Tool SHALL return `costo_computo_usd` equal to 0.
6. THE Tool SHALL return all monetary values rounded to 6 decimal places.

---

### Requirement 6: Herramienta de recomendación de arquitectura

**User Story:** As a developer, I want to get AWS architecture recommendations for a given use case, so that I can design my solution following best practices.

#### Acceptance Criteria

1. WHEN `recomendar_arquitectura` is invoked with a valid `caso_de_uso`, THE Tool SHALL return a dict with `descripcion`, `servicios` and `consideraciones`.
2. THE Tool SHALL support the following use cases: `api_rest`, `streaming`, `ml_inference`, `static_web` and `batch`.
3. WHEN `recomendar_arquitectura` is invoked with an unrecognized `caso_de_uso`, THE Tool SHALL return a dict with an `error` message and the list of valid `casos_validos`.
4. THE Tool SHALL normalize the input by converting it to lowercase and stripping whitespace before matching.

---

### Requirement 7: Herramienta de búsqueda de servicios AWS

**User Story:** As a developer, I want to list AWS services by category, so that I can discover relevant services for my use case.

#### Acceptance Criteria

1. WHEN `buscar_servicio_aws` is invoked with a valid `categoria`, THE Tool SHALL return a dict with `descripcion` and a `servicios` map of service names to descriptions.
2. THE Tool SHALL support the following categories: `compute`, `storage`, `database`, `ai` and `networking`.
3. WHEN `buscar_servicio_aws` is invoked with an unrecognized `categoria`, THE Tool SHALL return a dict with an `error` message and the list of valid `categorias_validas`.
4. THE Tool SHALL normalize the input by converting it to lowercase and stripping whitespace before matching.

---

### Requirement 8: Herramientas built-in de Strands

**User Story:** As a user, I want the agent to perform mathematical calculations and retrieve the current time, so that I can get accurate numerical and temporal information during the conversation.

#### Acceptance Criteria

1. WHEN the user asks for a mathematical calculation, THE Agent SHALL invoke the `calculator` tool from `strands_tools` and return the result.
2. WHEN the user asks for the current date or time, THE Agent SHALL invoke the `current_time` tool from `strands_tools` and return the result.
3. THE Agent SHALL always respond in Spanish regardless of which tool is invoked.

---

### Requirement 9: Idioma y personalidad del agente

**User Story:** As a Spanish-speaking user, I want the agent to always respond in Spanish with expert AWS knowledge, so that I can get professional guidance in my language.

#### Acceptance Criteria

1. THE Agent SHALL always respond in Spanish, regardless of the language used in the user's input.
2. THE Agent SHALL adopt the persona of an expert AWS solutions architect in all responses.
3. WHEN describing tool capabilities in the system prompt, THE Agent SHALL list all available tools with their purpose in Spanish.
