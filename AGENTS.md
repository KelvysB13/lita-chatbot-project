# AGENTS.md – Contexto del proyecto

Este archivo da contexto a los agentes de IA y a los integrantes del equipo. Léelo antes de trabajar en cualquier parte del repositorio.

## Descripción del proyecto

Chatbot universitario que enseña a construir bases de datos a personas sin conocimientos de informática. Usa una arquitectura RAG (Generación Aumentada por Recuperación): las respuestas se basan en documentos oficiales y materiales del curso cargados en una base vectorial, no en la memoria del modelo, para evitar alucinaciones y poder citar la fuente.

El proyecto se gestiona con Scrum, en Sprints de 2 a 4 semanas, y se aloja en GitHub para trabajar en equipo.

**Nivel de complejidad acordado: medio-alto.** El chatbot funciona con inteligencia artificial generativa, mediante un modelo en la nube (OpenRouter), combinado con RAG. Decisión tomada en reunión del equipo.

## Público objetivo y tono

- Usuarios sin formación técnica: explicar con lenguaje sencillo, ejemplos cotidianos y pasos cortos.
- Evitar la jerga, o definirla al usarla (tabla, campo, registro, clave primaria, relación, consulta SQL).
- Enseñar de forma progresiva: qué es un dato, cómo se organiza en tablas, el modelo entidad-relación, la normalización básica, la creación de tablas y las consultas simples.

## Equipo y roles (9 integrantes)

- Product Owner: Patricia Avendaño
- Scrum Master: Gilberto Sifontes

### Áreas de trabajo

- **Conocimiento y datos**: Patricia Avendaño. Selección de contenidos, documentos fuente, preparación y fragmentación (chunks) para el RAG.
- **Interfaz y despliegue**: Lismarx Gamboa, Inés Salazar, Rolannys Sánchez. Frontend en React, experiencia de usuario y despliegue.
- **Motor del chatbot**: Gilberto Sifontes, Cristian Bolívar, Miguel Mora, Kelvys Concepción. Backend en FastAPI, pipeline RAG, prompts e integración con el LLM.
- **Calidad y documentación**: Samuel Prado. Pruebas, control de calidad de las respuestas y documentación.

Todos los integrantes contribuyen con código.

## Tecnologías (pueden cambiar)

- Backend: Python con FastAPI
- Frontend: React y el ecosistema JavaScript
- Base de datos y vectores: PostgreSQL con pgvector (propuesto); LLM: OpenRouter, solo modelos gratuitos en la nube; modelo de embeddings por definir
- Control de versiones: Git y GitHub

## Estructura de carpetas

```
/
├── AGENTS.md            # Contexto general
├── README.md            # Presentación e instalación
├── docker-compose.yml   # PostgreSQL + pgvector
├── .env.example         # Variables de entorno de ejemplo
├── .gitignore
├── backend/             # API FastAPI
│   ├── app/
│   │   ├── main.py      # Punto de entrada de FastAPI
│   │   ├── core/        # Configuración y variables de entorno
│   │   ├── database/    # Conexión a PostgreSQL y sesión
│   │   ├── models/      # Modelos de tablas (SQLAlchemy)
│   │   ├── schemas/     # Esquemas Pydantic
│   │   ├── routers/     # Endpoints
│   │   ├── services/    # Lógica de negocio
│   │   ├── rag/         # Ingesta, recuperación y generación
│   │   └── prompts/     # Plantillas de prompts
│   ├── migrations/      # Migraciones con Alembic
│   ├── scripts/         # Scripts como la ingesta de documentos al RAG
│   └── requirements.txt
├── frontend/            # Aplicación React
│   ├── src/
│   │   ├── components/  # Componentes reutilizables
│   │   ├── pages/       # Pantallas
│   │   └── services/    # Llamadas a la API
│   └── public/
├── knowledge/           # Documentos para el RAG
│   ├── raw/
│   └── processed/
├── tests/
│   ├── backend/         # Pruebas unitarias
│   └── chatbot_qa/      # Preguntas y respuestas esperadas
├── research/            # Investigación y objeto de estudio
├── docs/
│   ├── scrum/           # Backlog, Sprints, actas
│   └── architecture/    # Decisiones técnicas
└── .github/             # Plantillas de issues y PR
```

## Funcionamiento del RAG (4 fases)

1. **Ingesta y vectorización**: los documentos se dividen en fragmentos y se convierten en vectores guardados en una base vectorial.
2. **Recuperación**: la pregunta del usuario se vectoriza y se buscan los 3 a 5 fragmentos más relevantes.
3. **Aumentación**: la pregunta y los fragmentos se combinan en un prompt que obliga a responder solo con esa información.
4. **Generación**: el LLM redacta una respuesta clara y amable, citando la fuente.

Regla clave: si la información no está en la base de conocimiento, el bot debe decirlo y no inventar.

## Fases de Scrum

1. Inicio (visión y alcance)
2. Planificación y estimación (Product Backlog priorizado)
3. Implementación (Sprints con Daily Scrum de 15 minutos)
4. Revisión y retrospectiva (demostración y mejora)
5. Lanzamiento (despliegue y mantenimiento)

## Componente investigativo: construcción del objeto de estudio

El proyecto sigue el modelo de los 10 pasos para construir el objeto de estudio (fuente: Bruynet, 1974; facilitadores Dr. Carlos Zavarce y Dr. Irvin González López):

1. Coordenada espacio-temporal
2. Temáticas
3. Hechos
4. Síntomas
5. Causas
6. Consecuencias
7. Referentes
8. Bases legales
9. Lo investigable
10. Título tentativo

Momentos de la construcción: idea, problematización, arqueo teórico y justificación metodológica. Estructura tradicional: el problema (planteamiento, formulación, objetivos, justificación), bases teóricas (antecedentes, marco teórico, bases legales), justificación metodológica (tipo y diseño, métodos, captura y procesamiento de datos), bibliografía y anexos.

## Convenciones de trabajo

- Ramas: `main` estable, `develop` para integración y ramas `feature/nombre-corto` por tarea.
- Cada cambio entra por Pull Request con al menos una revisión.
- Commits claros en español, por ejemplo: `feat: endpoint de chat`, `fix: error en recuperación`, `docs: actualizar backlog`.
- No subir claves ni secretos; usar `.env` (incluido en `.gitignore`).
  - Copiar `.env.example` a `.env` para configurar el entorno local.
  - OpenRouter: usar solo modelos gratuitos. Las claves se comparten por un canal privado, nunca en el repositorio.

## Instrucciones para agentes de IA

- Respeta la estructura de carpetas y trabaja solo en el área asignada.
- Prioriza la claridad para usuarios no técnicos en todo contenido dirigido al usuario.
- No inventes contenido académico; usa los documentos de `knowledge/`.
- Documenta las decisiones técnicas en `docs/architecture/`.
- Si una tecnología cambia, actualiza este archivo.
