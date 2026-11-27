# Chatbot universitario para aprender bases de datos

Chatbot que enseña a construir bases de datos a personas sin conocimientos de informática. Usa una arquitectura **RAG** (Generación Aumentada por Recuperación): responde a partir de los documentos del curso guardados en `knowledge/` y cita la fuente. Si la información no está en esos documentos, lo dice en lugar de inventar.

Consulta [AGENTS.md](AGENTS.md) para el contexto completo del proyecto, el equipo y las convenciones.

## Tecnologías

- Backend: Python + FastAPI
- Frontend: React (Vite)
- Base de datos y vectores: PostgreSQL + pgvector
- LLM: OpenRouter (modelos gratuitos)

## Requisitos

- Python 3.11 o superior
- Node.js 20 o superior
- Docker y Docker Compose

## Instalación

1. Copia las variables de entorno y complétalas:

   ```bash
   cp .env.example .env
   ```

2. Levanta PostgreSQL (con pgvector):

   ```bash
   docker compose up -d
   ```

3. Backend:

   ```bash
   cd backend
   python -m venv .venv
   # Windows: .venv\Scripts\activate   |   Linux/Mac: source .venv/bin/activate
   pip install -r requirements.txt
   ```

> Las instrucciones para ejecutar el backend y el frontend se agregarán cuando exista el código.

## Flujo de trabajo

- `main`: versión estable. `develop`: integración. `feature/nombre-corto`: una rama por tarea.
- Todo cambio entra por Pull Request con al menos una revisión.
- Commits en español: `feat: ...`, `fix: ...`, `docs: ...`.
