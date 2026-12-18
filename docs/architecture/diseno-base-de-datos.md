# Diseño de la base de datos

**Motor:** PostgreSQL 16 + `pgvector` · **Alcance:** 7 tablas (Sprint 1)
**Esquema:** [`sql/001_schema_inicial.sql`](sql/001_schema_inicial.sql)
(probado sobre `pgvector/pgvector:pg16`: se crea sin errores y el índice HNSW se
usa en el `EXPLAIN`).

PostgreSQL guarda el proceso educativo (cuentas, avance, evaluaciones y
proyectos); Google Sheets es el taller donde el estudiante construye su base de
datos.

---

## 1. Diagrama entidad-relación

```mermaid
erDiagram
    users ||--o{ conversations : "tiene"
    users ||--o{ evaluations : "realiza"
    users ||--o{ user_progress : "avanza"
    users ||--o{ sheet_sessions : "construye"
    conversations ||--o{ chat_messages : "contiene"
    sheet_sessions ||--o{ conversations : "agrupa"
    sheet_sessions ||--o{ evaluations : "evalúa"
    knowledge_chunks }o..o{ chat_messages : "cita (jsonb)"

    users {
        int id PK
        citext email UK
        text password_hash
        varchar google_sub UK
        varchar occupation
        text data_to_organize
        text data_purpose
        varchar level
        jsonb preferences
        text google_refresh_token
        timestamptz created_at
        timestamptz updated_at
    }
    conversations {
        int id PK
        int user_id FK
        int sheet_session_id FK
        varchar title
        varchar kind
        timestamptz created_at
        timestamptz updated_at
    }
    chat_messages {
        bigint id PK
        int conversation_id FK
        varchar role
        text content
        boolean in_scope
        jsonb citations
        jsonb usage
        timestamptz created_at
    }
    evaluations {
        bigint id PK
        int user_id FK
        int sheet_session_id FK
        varchar type
        varchar lesson_code
        numeric score
        boolean passed
        jsonb details
        timestamptz created_at
    }
    user_progress {
        int id PK
        int user_id FK
        varchar lesson_code
        varchar status
        jsonb completed_steps
        timestamptz started_at
        timestamptz completed_at
        timestamptz updated_at
    }
    sheet_sessions {
        int id PK
        int user_id FK
        varchar spreadsheet_id
        varchar title
        text description
        int current_step
        varchar status
        jsonb context
        timestamptz created_at
        timestamptz updated_at
    }
    knowledge_chunks {
        bigint id PK
        text content
        jsonb metadata
        varchar source
        int chunk_index
        char content_hash
        varchar embedding_model
        vector embedding
        timestamptz created_at
    }
```

`knowledge_chunks` es independiente: la relación con `chat_messages` es lógica
(las citas guardan `source` y `chunk_index` en JSON), para que reindexar el
corpus no rompa el historial de conversaciones.

---

## 2. Tablas

### 2.1 `users` — cuenta, perfil y preferencias

| Columna | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `integer` | PK, identity | — |
| `full_name` | `varchar(120)` | nullable | Nombre para mostrar |
| `email` | `citext` | NOT NULL, UNIQUE | Login; `citext` evita cuentas duplicadas por mayúsculas |
| `password_hash` | `text` | nullable | Argon2id; `NULL` si solo usa Google |
| `google_sub` | `varchar(255)` | UNIQUE, nullable | Identidad de Google (login y panel de Sheets) |
| `occupation` | `varchar(120)` | nullable | Profesión u ocupación (Req-03) |
| `data_to_organize` | `text` | nullable | Qué información quiere organizar (Req-04) |
| `data_purpose` | `text` | nullable | Para qué la quiere (Req-04) |
| `level` | `varchar(20)` | nullable, CHECK | `principiante` \| `intermedio` \| `avanzado`; `NULL` antes del diagnóstico |
| `preferences` | `jsonb` | NOT NULL, default `{}` | Preferencias de la interfaz |
| `google_refresh_token` | `text` | nullable | Solo si la web crea hojas con la Sheets API; debe guardarse cifrado |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | — |
| `updated_at` | `timestamptz` | NOT NULL, default `now()` | Trigger |

CHECK `users_tiene_credencial`: toda cuenta tiene `password_hash` o `google_sub`.

### 2.2 `conversations` — hilos de chat

| Columna | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `integer` | PK, identity | — |
| `user_id` | `integer` | NOT NULL, FK → `users` · CASCADE | Dueño del hilo |
| `sheet_session_id` | `integer` | FK → `sheet_sessions` · SET NULL | Proyecto del hilo cuando se usa el panel de Sheets; `NULL` en un chat general |
| `title` | `varchar(150)` | NOT NULL, default `'Nuevo chat'` | Título del menú lateral |
| `kind` | `varchar(20)` | NOT NULL, default `'general'`, CHECK | `onboarding` \| `learning` \| `sheets` \| `general` |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | — |
| `updated_at` | `timestamptz` | NOT NULL, default `now()` | Trigger; ordena «más recientes primero» |

### 2.3 `chat_messages` — mensajes, citas y consumo

| Columna | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `bigint` | PK, identity | — |
| `conversation_id` | `integer` | NOT NULL, FK → `conversations` · CASCADE | Hilo al que pertenece |
| `role` | `varchar(15)` | NOT NULL, CHECK | `user` \| `assistant` |
| `content` | `text` | NOT NULL | Texto del mensaje |
| `in_scope` | `boolean` | NOT NULL, default `true` | `false` si se rechazó por estar fuera del alcance |
| `citations` | `jsonb` | NOT NULL, default `[]` | Fragmentos usados como fuente |
| `usage` | `jsonb` | NOT NULL, default `{}` | Modelo, tokens, latencia y versión del prompt |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | — |

### 2.4 `evaluations` — diagnóstico, ejercicios, preparación y evaluación final

| Columna | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `bigint` | PK, identity | — |
| `user_id` | `integer` | NOT NULL, FK → `users` · CASCADE | — |
| `sheet_session_id` | `integer` | FK → `sheet_sessions` · SET NULL | Proyecto evaluado (evaluación final) |
| `type` | `varchar(20)` | NOT NULL, CHECK | `diagnostic` \| `exercise` \| `readiness` \| `final` |
| `lesson_code` | `varchar(50)` | nullable | Solo para `exercise`; referencia al contenido en el repo |
| `score` | `numeric(5,2)` | nullable, CHECK 0–100 | Nota; opcional en ejercicios |
| `passed` | `boolean` | NOT NULL | Aprobado, o «alcanzó el umbral» en diagnóstico y preparación |
| `details` | `jsonb` | NOT NULL, default `{}` | Respuestas, aciertos, retroalimentación y temas a reforzar |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | Una fila por intento |

CHECK `evaluations_lesson_code`: `lesson_code` va si y solo si `type = 'exercise'`.

### 2.5 `user_progress` — avance por lección

| Columna | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `integer` | PK, identity | — |
| `user_id` | `integer` | NOT NULL, FK → `users` · CASCADE | — |
| `lesson_code` | `varchar(50)` | NOT NULL | Referencia al contenido en el repo |
| `status` | `varchar(20)` | NOT NULL, default `'in_progress'`, CHECK | `locked` \| `in_progress` \| `completed` \| `skipped` |
| `completed_steps` | `jsonb` | NOT NULL, default `[]` | IDs de las actividades internas terminadas |
| `started_at` | `timestamptz` | NOT NULL, default `now()` | — |
| `completed_at` | `timestamptz` | nullable | — |
| `updated_at` | `timestamptz` | NOT NULL, default `now()` | Trigger |

UNIQUE `(user_id, lesson_code)`: una fila por lección y estudiante.

### 2.6 `sheet_sessions` — proyectos de Google Sheets

| Columna | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `integer` | PK, identity | — |
| `user_id` | `integer` | NOT NULL, FK → `users` · CASCADE | — |
| `spreadsheet_id` | `varchar(128)` | NOT NULL | ID de la hoja de Google |
| `title` | `varchar(150)` | NOT NULL | Nombre del proyecto (el de la hoja) |
| `description` | `text` | nullable | Descripción editable desde la web |
| `current_step` | `integer` | NOT NULL, default `1`, CHECK ≥ 1 | Primer paso pendiente |
| `status` | `varchar(20)` | NOT NULL, default `'active'`, CHECK | `active` \| `completed` |
| `context` | `jsonb` | NOT NULL, default `{}` | Memoria del proyecto: necesidad, estructura esperada, pasos, errores y mejoras |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | — |
| `updated_at` | `timestamptz` | NOT NULL, default `now()` | Trigger |

UNIQUE `(user_id, spreadsheet_id)`: una fila por hoja y usuario; permite que dos
estudiantes compartan la misma hoja.

### 2.7 `knowledge_chunks` — corpus vectorizado del RAG

| Columna | Tipo | Restricciones | Descripción |
| --- | --- | --- | --- |
| `id` | `bigint` | PK, identity | — |
| `content` | `text` | NOT NULL | Texto del fragmento |
| `metadata` | `jsonb` | NOT NULL, default `{}` | Título, sección, tipo y nivel |
| `source` | `varchar(255)` | NOT NULL | Archivo de origen (`knowledge/raw/leccion-01.md`) |
| `chunk_index` | `integer` | NOT NULL, CHECK ≥ 0 | Posición dentro del archivo |
| `content_hash` | `char(64)` | NOT NULL | SHA-256, para saltar fragmentos sin cambios |
| `embedding_model` | `varchar(80)` | NOT NULL | Modelo que generó el vector |
| `embedding` | `vector(768)` | NOT NULL | Vector del fragmento |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | — |

UNIQUE `(source, chunk_index)`: reingestar no duplica fragmentos.

### 2.8 Contenido de los campos `jsonb`

| Campo | Estructura |
| --- | --- |
| `users.preferences` | `{"ejemplos_negocio", "paso_a_paso", "recordatorios_correo", "idioma"}` |
| `evaluations.details` | `{"version_cuestionario", "respuestas", "aciertos", "total", "pistas_usadas", "retroalimentacion", "temas_a_reforzar"}` |
| `user_progress.completed_steps` | `["l1-ejemplo", "l1-ejercicio-1"]` |
| `sheet_sessions.context` | `{"necesidad", "estructura_esperada", "pasos", "errores", "mejoras"}` |
| `knowledge_chunks.metadata` | `{"titulo", "seccion", "tipo", "nivel", "leccion"}` |
| `chat_messages.citations` | `[{"source", "title", "similarity"}]` |
| `chat_messages.usage` | `{"model", "tokens_in", "tokens_out", "latency_ms", "prompt_version"}` |

---

## 3. Relaciones

```
users 1 --- N conversations        (ON DELETE CASCADE)
users 1 --- N evaluations          (ON DELETE CASCADE)
users 1 --- N user_progress        (ON DELETE CASCADE)
users 1 --- N sheet_sessions       (ON DELETE CASCADE)
sheet_sessions 1 --- N conversations  (SET NULL al borrar el proyecto)
sheet_sessions 1 --- N evaluations    (SET NULL al borrar el proyecto)
conversations 1 --- N chat_messages   (ON DELETE CASCADE)
knowledge_chunks: independiente (búsqueda semántica)
```

---

## 4. Índices

| Índice | Tabla | Para qué |
| --- | --- | --- |
| `users_email_key` (UNIQUE) | `users` | Login y registros sin duplicados |
| `idx_conversations_user_updated` | `conversations` | Menú lateral por actividad |
| `idx_conversations_sheet_session` (parcial) | `conversations` | Hilo del proyecto en el panel |
| `idx_chat_messages_conv_created` | `chat_messages` | Historial y últimos mensajes |
| `idx_evaluations_user_type` | `evaluations` | Último diagnóstico, preparación y final |
| `idx_evaluations_user_lesson` | `evaluations` | Intentos de un ejercicio |
| `idx_evaluations_sheet_session` (parcial) | `evaluations` | Resultado final por proyecto |
| `user_progress_user_lesson` (UNIQUE) | `user_progress` | Avance por lección |
| `idx_sheet_sessions_user_updated` | `sheet_sessions` | «Mis proyectos», recientes primero |
| `sheet_sessions_user_sheet` (UNIQUE) | `sheet_sessions` | Una hoja por usuario |
| `idx_knowledge_chunks_embedding` (HNSW) | `knowledge_chunks` | Búsqueda semántica |
| `idx_knowledge_chunks_tsv` (GIN) | `knowledge_chunks` | Búsqueda léxica de apoyo |

---

## 5. Embeddings y búsqueda

- **Modelo:** `intfloat/multilingual-e5-base`, 768 dimensiones, en local (sin
  API y sin costo). Cambiarlo obliga a re-vectorizar todo.
- **Distancia:** coseno (`<=>`).
- **Índice:** HNSW con `m = 16`, `ef_construction = 64`.

```sql
SELECT id, content, metadata, source,
       1 - (embedding <=> $1) AS similarity
FROM knowledge_chunks
ORDER BY embedding <=> $1
LIMIT 4;
```

- **Ingesta idempotente:** por `source` + `chunk_index` + `content_hash`, se
  reindexa solo lo que cambió.
- **Búsqueda léxica opcional:** `content_tsv` (columna generada en español) con
  índice GIN, para términos exactos como «clave primaria» o «VLOOKUP». Se puede
  combinar con la semántica, pero no es obligatorio para el primer sprint.

---

## 6. Notas de diseño

- `citext` en `email` y `UNIQUE (user_id, spreadsheet_id)` evitan los duplicados
  que romperían el registro y el registro del complemento.
- `evaluations` guarda **una fila por intento** (sin contador `attempts`): el
  historial es lo que permite adaptar la ruta.
- `id bigint` en las tres tablas que crecen de verdad: `chat_messages`,
  `evaluations` y `knowledge_chunks`.
- `updated_at` lo mantiene un trigger común, no la aplicación.
- Borrar un usuario elimina todo lo suyo en cascada; borrar un proyecto deja el
  historial de chat y de evaluación sin vínculo (`SET NULL`).
- Las reglas de negocio (umbrales de aprobación, niveles, pasos) no están en la
  base de datos: viven en el contenido JSON del repositorio (RNF-10).
