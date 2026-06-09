# CODEX.md — Multilingual Lexical Learning Backend

## 0. Purpose

This file describes the backend architecture for a local-first multilingual vocabulary learning platform.

The first target language is **Spanish**, with support for:
- Spain Spanish (`es-ES`)
- LatAm generic Spanish (`es-LATAM`)
- Argentina Spanish (`es-AR`)
- Mexico Spanish (`es-MX`)
- regional vocabulary, slang, register, warnings, and learner-friendly explanations

The architecture must be designed from day one so that new languages can be added later, for example:
- Galician (`gl-ES`)
- Catalan (`ca-ES`)
- Basque (`eu-ES`)
- Valencian (`ca-ES-valencia` or separate variety if needed)

The backend is not just an LLM wrapper. It is a **multilingual lexical content backend**.

The LLM is used as a generation/enrichment tool, not as the source of truth.

---

## 1. Product idea

The system stores structured vocabulary data, enriches it with explanations and exercises, and builds downloadable packs for mobile clients.

The mobile app should be able to work offline by downloading versioned content packs.

High-level flow:

```text
Dictionary sources / manual input
        ↓
Backend import pipeline
        ↓
Normalized lexical DB
        ↓
LLM generation for explanations and exercises
        ↓
Draft content
        ↓
Review / approval
        ↓
SQLite/JSON pack builder
        ↓
Object storage / CDN
        ↓
Mobile app
```

---

## 2. Core principles

### 2.1 Backend-first, content-first

Do not design this as a realtime LLM app.

The expensive and unstable part — LLM generation — should happen mostly offline or asynchronously.

The mobile app should consume **approved structured content**.

### 2.2 Language-agnostic core

Do not create Spanish-only domain models such as:

```text
spanish_words
spanish_senses
spanish_regions
```

Use generic entities:

```text
Language
LanguageVariety
Lexeme
Sense
RegionalUsage
Example
Exercise
LearningPack
SourceAttribution
```

Spanish is only the first language module.

### 2.3 Hexagonal architecture

Domain and application code must not depend directly on:
- DLE / RAE
- ASALE
- RAG Galician dictionary
- DIEC Catalan dictionary
- Ollama
- OpenAI
- PostgreSQL
- MinIO
- Cloudflare R2
- local filesystem

All external systems must be accessed through ports and adapters.

### 2.4 Modular monolith first

Do not start with microservices.

Use one FastAPI backend with internal modules:

```text
lexicon
generation
packs
users
```

Each module may use hexagonal architecture internally.

### 2.5 Source of truth

PostgreSQL is the source of truth for:
- lexemes
- senses
- regional usages
- examples
- exercises
- source metadata
- generation jobs
- pack metadata

Object storage is only for generated pack files and manifest files.

### 2.6 LLM safety rule

The LLM must not invent dictionary facts.

The LLM may generate:
- learner-friendly explanations
- examples
- exercises
- warnings based on provided structured data
- alternative phrasings

The LLM must not be trusted as the only source for:
- official definitions
- regional labels
- vulgar/slang classification
- grammar facts
- language etymology

When data is missing, the model should output `"needs_review": true`.

---

## 3. Initial stack

Use this stack for the local backend MVP:

```text
Python 3.12+
FastAPI
Pydantic v2
SQLAlchemy 2.x async
Alembic
PostgreSQL
httpx
Ollama local API
MinIO for local object storage
SQLite for mobile packs
pytest
ruff
mypy optional
Docker Compose
```

Keep Ollama outside Docker for local development unless there is a good reason to containerize it.

Local Ollama endpoint:

```text
http://localhost:11434
```

From a Docker container, use:

```text
http://host.docker.internal:11434
```

---

## 4. Local development architecture

```text
                         ┌────────────────────┐
                         │ Content Manager /  │
                         │ Developer          │
                         └─────────┬──────────┘
                                   │
                                   ▼
                           ┌──────────────┐
                           │ FastAPI API   │
                           └──────┬───────┘
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        │                         │                         │
        ▼                         ▼                         ▼
┌──────────────┐          ┌──────────────┐          ┌────────────────┐
│ PostgreSQL   │          │ MinIO         │          │ Ollama          │
│ source truth │          │ pack storage  │          │ local LLM       │
└──────────────┘          └──────────────┘          └────────────────┘
        ▲                         ▲
        │                         │
        ▼                         ▼
┌────────────────┐       ┌────────────────────┐
│ Generation     │       │ Pack Builder         │
│ Worker / CLI   │       │ SQLite/JSON packs    │
└────────────────┘       └────────────────────┘
```

---

## 5. Suggested repository structure

```text
backend/
  CODEX.md
  README.md
  pyproject.toml
  docker-compose.yml
  alembic.ini
  .env.example

  app/
    main.py

    api/
      v1/
        router.py
        lexemes.py
        generation.py
        packs.py
        users.py
        health.py

    core/
      config.py
      logging.py
      errors.py

    infrastructure/
      db/
        session.py
        base.py
        models/
          lexicon.py
          generation.py
          packs.py
          users.py
        repositories/
          sqlalchemy_lexicon_repository.py
          sqlalchemy_generation_repository.py
          sqlalchemy_pack_repository.py
          sqlalchemy_user_repository.py
      storage/
        minio_client.py
        local_fs_client.py
      llm/
        ollama_client.py

    modules/
      lexicon/
        domain/
          entities.py
          value_objects.py
          errors.py
        application/
          import_lexeme.py
          normalize_dictionary_entry.py
          approve_sense.py
          get_lexeme.py
        ports/
          dictionary_lookup_port.py
          lexicon_repository.py
          dictionary_normalizer_port.py
        adapters/
          dictionaries/
            dle_rae_adapter.py
            asale_adapter.py
            rag_galician_adapter.py
            diec_catalan_adapter.py
            euskaltzaindia_adapter.py
            manual_csv_adapter.py
          normalizers/
            dle_rae_normalizer.py
            asale_normalizer.py
            rag_galician_normalizer.py
            diec_catalan_normalizer.py

      generation/
        domain/
          entities.py
          schemas.py
        application/
          create_generation_job.py
          generate_learning_content.py
          regenerate_exercises.py
        ports/
          llm_port.py
          generation_repository.py
          prompt_template_repository.py
        adapters/
          llm/
            ollama_adapter.py
            mlx_lm_adapter.py
            openai_adapter.py
          prompts/
            filesystem_prompt_repository.py

      packs/
        domain/
          entities.py
        application/
          build_pack.py
          publish_pack.py
          get_manifest.py
        ports/
          pack_repository.py
          pack_storage_port.py
          pack_builder_port.py
        adapters/
          builders/
            sqlite_pack_builder.py
            json_pack_builder.py
          storage/
            minio_pack_storage.py
            local_fs_pack_storage.py
            cloudflare_r2_pack_storage.py

      users/
        domain/
          entities.py
          srs.py
        application/
          sync_progress.py
          get_due_reviews.py
        ports/
          user_repository.py

    cli/
      ingest_words.py
      lookup_dictionary.py
      run_generation_worker.py
      build_pack.py
      publish_pack.py

  migrations/
    versions/

  tests/
    unit/
    integration/
    e2e/

  docs/
    architecture/
      c4-context.puml
      c4-containers.puml
      c4-backend-components.puml
      flows/
        import-and-generate.puml
        build-pack.puml

  data/
    seeds/
      es_a1_sample_words.csv
```

---

## 6. Bounded contexts

### 6.1 Lexicon module

Responsible for:
- languages
- language varieties
- lexemes
- senses
- dictionary source entries
- regional usage notes
- normalized dictionary data
- manual corrections
- review status for lexical content

Must not call the LLM directly.

### 6.2 Generation module

Responsible for:
- creating generation jobs
- calling LLM through `LlmPort`
- generating learner explanations
- generating examples
- generating exercises
- validating structured JSON output
- marking content as draft / needs review

Must not directly scrape or call dictionary sources.

It receives already normalized lexical data from the lexicon module.

### 6.3 Packs module

Responsible for:
- selecting approved content
- building mobile packs
- versioning packs
- computing hashes
- publishing pack files
- serving manifest metadata

Must not generate content.

### 6.4 Users module

Responsible for:
- user progress
- SRS state
- review scheduling
- streaks later
- sync between mobile and backend

Can be minimal in MVP.

---

## 7. Domain model

### 7.1 Language

Examples:

```text
es — Spanish
gl — Galician
ca — Catalan
eu — Basque
```

### 7.2 Language variety

Examples:

```text
es-ES
es-LATAM
es-AR
es-MX
gl-ES
ca-ES
eu-ES
```

Use BCP-47-like codes where possible.

### 7.3 Lexeme

A dictionary headword or lexical unit.

Fields:
- `id`
- `language_code`
- `lemma`
- `normalized_lemma`
- `part_of_speech`
- `created_at`
- `updated_at`

### 7.4 Sense

A meaning of a lexeme.

Fields:
- `id`
- `lexeme_id`
- `sense_order`
- `definition_source_summary`
- `learner_explanation_ru`
- `learner_explanation_en`
- `register`
- `domain`
- `status`

Possible statuses:

```text
draft
needs_review
approved
rejected
```

### 7.5 Regional usage

A region/variety-specific usage of a sense.

Fields:
- `id`
- `sense_id`
- `variety_code`
- `usage_status`
- `note_ru`
- `note_es`
- `preferred_alternative`
- `example_es`
- `example_ru`

Possible `usage_status` values:

```text
common
understandable
less_common
rare
informal
slang
vulgar
avoid
unknown
```

### 7.6 Example

Fields:
- `id`
- `sense_id`
- `variety_code`
- `sentence`
- `translation_ru`
- `translation_en`
- `source`
- `generated_by`
- `status`

### 7.7 Exercise

Fields:
- `id`
- `lexeme_id`
- `sense_id`
- `type`
- `level`
- `variety_code`
- `question`
- `answer`
- `distractors`
- `explanation_ru`
- `status`
- `generated_by`

Exercise types:

```text
multiple_choice
cloze
translation_to_ru
translation_to_target
active_recall
choose_regional_variant
register_warning
```

### 7.8 Learning pack

Fields:
- `id`
- `language_code`
- `variety_code`
- `level`
- `name`
- `version`
- `format`
- `storage_url`
- `sha256`
- `size_bytes`
- `created_at`
- `published_at`

---

## 8. Database schema draft

Use migrations with Alembic.

### 8.1 `languages`

```sql
create table languages (
    code text primary key,
    name text not null,
    native_name text,
    writing_system text,
    created_at timestamptz not null default now()
);
```

### 8.2 `language_varieties`

```sql
create table language_varieties (
    code text primary key,
    language_code text not null references languages(code),
    region_code text,
    name text not null,
    description text,
    created_at timestamptz not null default now()
);
```

### 8.3 `lexemes`

```sql
create table lexemes (
    id uuid primary key,
    language_code text not null references languages(code),
    lemma text not null,
    normalized_lemma text not null,
    part_of_speech text,
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now(),
    unique (language_code, normalized_lemma, part_of_speech)
);
```

### 8.4 `raw_dictionary_entries`

```sql
create table raw_dictionary_entries (
    id uuid primary key,
    lexeme_id uuid not null references lexemes(id),
    source text not null,
    source_url text,
    raw_payload jsonb not null,
    fetched_at timestamptz not null default now()
);
```

### 8.5 `senses`

```sql
create table senses (
    id uuid primary key,
    lexeme_id uuid not null references lexemes(id),
    sense_order int not null,
    definition_source_summary text,
    learner_explanation_ru text,
    learner_explanation_en text,
    register text,
    domain text,
    status text not null default 'draft',
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now()
);
```

### 8.6 `regional_usages`

```sql
create table regional_usages (
    id uuid primary key,
    sense_id uuid not null references senses(id),
    variety_code text not null references language_varieties(code),
    usage_status text not null default 'unknown',
    note_ru text,
    note_target_language text,
    preferred_alternative text,
    example text,
    example_translation_ru text,
    created_at timestamptz not null default now()
);
```

### 8.7 `examples`

```sql
create table examples (
    id uuid primary key,
    sense_id uuid not null references senses(id),
    variety_code text references language_varieties(code),
    sentence text not null,
    translation_ru text,
    translation_en text,
    source text,
    generated_by text,
    status text not null default 'draft',
    created_at timestamptz not null default now()
);
```

### 8.8 `exercises`

```sql
create table exercises (
    id uuid primary key,
    lexeme_id uuid not null references lexemes(id),
    sense_id uuid references senses(id),
    type text not null,
    level text,
    variety_code text references language_varieties(code),
    question jsonb not null,
    answer jsonb not null,
    distractors jsonb,
    explanation_ru text,
    status text not null default 'draft',
    generated_by text,
    created_at timestamptz not null default now()
);
```

### 8.9 `generation_jobs`

```sql
create table generation_jobs (
    id uuid primary key,
    lexeme_id uuid references lexemes(id),
    status text not null default 'pending',
    task_type text not null,
    payload jsonb not null,
    result jsonb,
    error text,
    created_at timestamptz not null default now(),
    started_at timestamptz,
    finished_at timestamptz
);
```

### 8.10 `learning_packs`

```sql
create table learning_packs (
    id uuid primary key,
    language_code text not null references languages(code),
    variety_code text references language_varieties(code),
    level text,
    name text not null,
    version int not null,
    format text not null,
    storage_url text,
    sha256 text,
    size_bytes bigint,
    created_at timestamptz not null default now(),
    published_at timestamptz,
    unique (language_code, variety_code, level, name, version)
);
```

---

## 9. Ports

### 9.1 Dictionary lookup port

```python
from dataclasses import dataclass
from typing import Protocol


@dataclass(frozen=True)
class DictionaryLookupRequest:
    language_code: str
    lemma: str
    variety_code: str | None = None


@dataclass(frozen=True)
class RawDictionaryEntry:
    source: str
    source_url: str | None
    language_code: str
    lemma: str
    raw_payload: dict


class DictionaryLookupPort(Protocol):
    async def lookup(self, request: DictionaryLookupRequest) -> list[RawDictionaryEntry]:
        ...
```

Adapters:
- `DleRaeDictionaryAdapter`
- `AsaleDictionaryAdapter`
- `RagGalicianDictionaryAdapter`
- `DiecCatalanDictionaryAdapter`
- `EuskaltzaindiaDictionaryAdapter`
- `ManualCsvDictionaryAdapter`

### 9.2 Dictionary normalizer port

```python
from typing import Protocol


class DictionaryNormalizerPort(Protocol):
    def normalize(self, raw_entries: list[RawDictionaryEntry]) -> "NormalizedDictionaryEntry":
        ...
```

Each source should have its own normalizer.

Examples:
- `DleRaeNormalizer`
- `AsaleNormalizer`
- `RagGalicianNormalizer`
- `DiecCatalanNormalizer`

### 9.3 LLM port

```python
from typing import Protocol


class LlmPort(Protocol):
    async def generate_json(
        self,
        system_prompt: str,
        user_payload: dict,
        schema: dict,
        model: str | None = None,
    ) -> dict:
        ...
```

Adapters:
- `OllamaAdapter`
- `MlxLmAdapter`
- `OpenAiAdapter`
- `VllmAdapter` later

### 9.4 Pack storage port

```python
from typing import Protocol
from pathlib import Path


class PackStoragePort(Protocol):
    async def upload_file(self, local_path: Path, object_key: str) -> str:
        ...

    async def write_manifest(self, manifest: dict) -> str:
        ...

    async def get_manifest(self) -> dict:
        ...
```

Adapters:
- `MinioPackStorage`
- `LocalFsPackStorage`
- `CloudflareR2PackStorage`

### 9.5 Pack builder port

```python
from typing import Protocol
from pathlib import Path


class PackBuilderPort(Protocol):
    async def build(self, command: "BuildPackCommand") -> Path:
        ...
```

Adapters:
- `SqlitePackBuilder`
- `JsonPackBuilder`

---

## 10. Use cases

### 10.1 Import lexeme

Command:

```json
{
  "language_code": "es",
  "lemma": "coger",
  "varieties": ["es-ES", "es-AR", "es-MX"],
  "learner_language": "ru",
  "level": "A2"
}
```

Flow:

```text
1. Get or create lexeme.
2. Lookup dictionary entries through DictionaryLookupPort.
3. Save raw dictionary entries.
4. Normalize entries through source normalizers.
5. Save draft senses and regional usages.
6. Create generation job.
```

### 10.2 Generate learning content

Flow:

```text
1. Load lexeme, senses, regional usages, and source metadata.
2. Build structured LLM payload.
3. Call LlmPort.
4. Validate JSON output with Pydantic schema.
5. Save generated examples and exercises as draft.
6. Mark generation job as completed or failed.
```

### 10.3 Approve content

Flow:

```text
1. Content manager reviews generated content.
2. Approve/reject individual senses, examples, exercises.
3. Only approved content can be included in mobile packs.
```

### 10.4 Build pack

Flow:

```text
1. Select approved content by language, variety, level, and pack name.
2. Build SQLite file.
3. Compress file if needed.
4. Compute sha256.
5. Upload to storage.
6. Update manifest.
7. Save pack metadata.
```

### 10.5 Sync user progress

Flow:

```text
1. Mobile app sends local progress changes.
2. Backend merges progress.
3. Backend returns server state if needed.
4. Content packs and user progress remain separate.
```

---

## 11. API draft

### 11.1 Health

```http
GET /api/v1/health
```

Response:

```json
{
  "status": "ok"
}
```

### 11.2 Import lexeme

```http
POST /api/v1/lexemes/import
```

Request:

```json
{
  "language_code": "es",
  "lemma": "ordenador",
  "varieties": ["es-ES", "es-AR", "es-MX"],
  "learner_language": "ru",
  "level": "A1"
}
```

Response:

```json
{
  "lexeme_id": "uuid",
  "status": "imported",
  "generation_job_id": "uuid"
}
```

### 11.3 Get lexeme

```http
GET /api/v1/lexemes/{lexeme_id}
```

### 11.4 Generate content for lexeme

```http
POST /api/v1/lexemes/{lexeme_id}/generate
```

Request:

```json
{
  "learner_language": "ru",
  "level": "A2",
  "varieties": ["es-ES", "es-AR"],
  "model": "qwen3:4b"
}
```

### 11.5 Approve exercise

```http
PATCH /api/v1/exercises/{exercise_id}/approve
```

### 11.6 Reject exercise

```http
PATCH /api/v1/exercises/{exercise_id}/reject
```

Request:

```json
{
  "reason": "Incorrect regional usage"
}
```

### 11.7 Build pack

```http
POST /api/v1/packs/build
```

Request:

```json
{
  "language_code": "es",
  "variety_code": "es-ES",
  "level": "A1",
  "name": "core",
  "format": "sqlite"
}
```

### 11.8 Get manifest

```http
GET /api/v1/packs/manifest
```

Response:

```json
{
  "version": 1,
  "packs": [
    {
      "id": "es-ES-a1-core",
      "language_code": "es",
      "variety_code": "es-ES",
      "level": "A1",
      "name": "core",
      "version": 1,
      "format": "sqlite",
      "url": "http://localhost:9000/packs/es/es-ES/a1-core-v001.sqlite.zst",
      "sha256": "...",
      "size_bytes": 123456
    }
  ]
}
```

### 11.9 Sync progress

```http
POST /api/v1/users/me/progress/sync
```

Request:

```json
{
  "changes": [
    {
      "lexeme_id": "uuid",
      "exercise_id": "uuid",
      "result": "correct",
      "answered_at": "2026-06-09T12:00:00Z"
    }
  ]
}
```

---

## 12. LLM generation payload

Do not send raw dictionary articles as the main prompt.

Send structured data.

Example payload:

```json
{
  "task": "generate_learning_content",
  "target_language": "es",
  "learner_language": "ru",
  "level": "A2",
  "lexeme": {
    "lemma": "coger",
    "part_of_speech": "verb"
  },
  "senses": [
    {
      "sense_id": "uuid",
      "source_summary": "tomar, agarrar, asir",
      "register": "neutral",
      "regional_usages": [
        {
          "variety_code": "es-ES",
          "usage_status": "common",
          "note": "Common verb in Spain for taking or grabbing something."
        },
        {
          "variety_code": "es-AR",
          "usage_status": "vulgar_warning",
          "note": "Can have a vulgar sexual meaning in Argentina; avoid as a general verb for 'take'."
        }
      ]
    }
  ],
  "required_output": {
    "short_explanation_ru": true,
    "examples": true,
    "exercises": ["multiple_choice", "cloze", "active_recall"],
    "regional_warnings": true
  }
}
```

Expected output must be JSON only:

```json
{
  "needs_review": true,
  "short_explanation_ru": "...",
  "regional_notes": [
    {
      "variety_code": "es-ES",
      "note_ru": "..."
    }
  ],
  "examples": [
    {
      "variety_code": "es-ES",
      "sentence": "...",
      "translation_ru": "..."
    }
  ],
  "exercises": [
    {
      "type": "multiple_choice",
      "question": {},
      "answer": {},
      "distractors": [],
      "explanation_ru": "..."
    }
  ]
}
```

---

## 13. Prompt rules

All prompts must enforce:

```text
You are a language teacher for Russian-speaking learners.

Use only the provided structured lexical data.
Do not quote dictionary entries verbatim.
Do not invent regional meanings.
If regional data is missing, say that it is missing.
If a usage may be vulgar or risky, mark it clearly.
Return valid JSON only.
Set needs_review=true if uncertain.
```

Prompt templates should live in:

```text
app/modules/generation/adapters/prompts/templates/
```

Suggested templates:

```text
spanish_teacher_ru.jinja2
galician_teacher_ru.jinja2
catalan_teacher_ru.jinja2
generic_language_teacher_ru.jinja2
```

---

## 14. Pack design

Mobile packs should be versioned and immutable.

Pack naming:

```text
{language_code}/{variety_code}/{level}-{name}-v{version}.sqlite.zst
```

Examples:

```text
es/es-ES/a1-core-v001.sqlite.zst
es/es-AR/a2-slang-v001.sqlite.zst
gl/gl-ES/a1-core-v001.sqlite.zst
ca/ca-ES/a1-core-v001.sqlite.zst
```

Mobile app should:
- fetch manifest
- compare local versions
- download only changed packs
- verify sha256
- store pack locally
- use local SQLite for exercises

Content and user progress must be separated.

---

## 15. Local Docker Compose

Initial local infrastructure:

```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - postgres
      - minio
    environment:
      DATABASE_URL: postgresql+asyncpg://app:app@postgres:5432/lexicon
      OLLAMA_BASE_URL: http://host.docker.internal:11434
      OBJECT_STORAGE_ENDPOINT: http://minio:9000
      OBJECT_STORAGE_ACCESS_KEY: minio
      OBJECT_STORAGE_SECRET_KEY: minio123
      OBJECT_STORAGE_BUCKET: packs

  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: lexicon
    ports:
      - "5432:5432"
    volumes:
      - pg_data:/var/lib/postgresql/data

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      MINIO_ROOT_USER: minio
      MINIO_ROOT_PASSWORD: minio123
    volumes:
      - minio_data:/data

volumes:
  pg_data:
  minio_data:
```

Run Ollama locally:

```bash
ollama serve
ollama pull qwen3:4b
```

---

## 16. Development commands

Suggested commands:

```bash
# install deps
uv sync
# or
poetry install

# run API
uvicorn app.main:app --reload

# run migrations
alembic upgrade head

# create migration
alembic revision --autogenerate -m "init schema"

# run tests
pytest

# lint
ruff check .

# format
ruff format .

# ingest seed words
python -m app.cli.ingest_words data/seeds/es_a1_sample_words.csv

# lookup dictionary data
python -m app.cli.lookup_dictionary --language es

# run generation worker
python -m app.cli.run_generation_worker

# build pack
python -m app.cli.build_pack --language es --variety es-ES --level A1 --name core
```

---

## 17. Coding rules for AI agent

When implementing this project:

1. Do not put business logic in FastAPI routers.
2. Routers should call application use cases.
3. Domain entities must not import SQLAlchemy.
4. Domain entities must not import FastAPI.
5. Application layer depends on ports, not concrete adapters.
6. Adapters implement ports.
7. Use dependency injection to wire concrete implementations.
8. Keep modules independent.
9. Use Pydantic schemas for API input/output.
10. Use dataclasses or simple domain classes for domain entities.
11. Keep raw dictionary data separate from normalized content.
12. Generated content must start as `draft`.
13. Only `approved` content can be included in packs.
14. All LLM output must be validated before persistence.
15. Never treat LLM output as trusted facts.
16. Do not hardcode Spanish-only assumptions in domain code.
17. Add tests for use cases with fake ports.
18. Add integration tests for Postgres repositories.
19. Add adapter tests separately.
20. Keep local MVP simple; do not add Kafka, Kubernetes, or vector DB unless required later.

---

## 18. Testing strategy

### 18.1 Unit tests

Use fake ports:

```text
FakeDictionaryLookupPort
FakeLlmPort
InMemoryLexiconRepository
InMemoryPackRepository
FakePackStorage
```

Test:
- import lexeme flow
- generation job flow
- approve/reject flow
- build pack flow
- language-agnostic behavior

### 18.2 Integration tests

Use real:
- PostgreSQL test container or test DB
- SQLAlchemy repositories
- MinIO if needed
- Ollama only for optional local tests

### 18.3 Contract tests

For each dictionary adapter:
- expected request
- expected normalized output
- graceful failure on missing word
- source attribution preserved

### 18.4 LLM output validation tests

Use static sample LLM responses.

Validate:
- JSON schema
- missing fields
- invalid exercise types
- invented regional facts marked as invalid where detectable
- `needs_review` behavior

---

## 19. MVP scope

Initial MVP should support:

```text
Language:
  es

Varieties:
  es-ES
  es-LATAM
  es-AR
  es-MX

Learner language:
  ru

Levels:
  A1
  A2

Sources:
  DLE / RAE adapter
  ASALE adapter optional
  manual CSV source

LLM:
  Ollama + Qwen or Salamandra locally

Packs:
  SQLite pack
  local MinIO storage
  manifest endpoint
```

Start with 100–300 words.

Recommended seed words for regional testing:

```text
ordenador / computadora
móvil / celular
zumo / jugo
patata / papa
coche / carro / auto
piso / departamento
coger
conducir / manejar
vosotros / ustedes
vale / dale
guay
currar
chaval
pibe
boludo
che
```

---

## 20. Things not to build at MVP stage

Do not build initially:

```text
Kubernetes
Kafka
RabbitMQ
event sourcing
complex CQRS
vector DB
realtime LLM for every user request
microservices
complex admin UI
payment system
advanced personalization
full mobile sync conflict engine
```

Build simple, testable, local-first backend first.

---

## 21. Production migration path

Local MVP:

```text
Postgres local
MinIO
Ollama local
FastAPI local
```

Cheap production:

```text
Postgres → Neon / Supabase / Fly Postgres / small VPS Postgres
MinIO → Cloudflare R2
FastAPI → Fly.io / Render / Railway / VPS
Ollama → batch generation on local machine or separate worker
```

The runtime production backend should not require LLM for normal mobile app usage.

---

## 22. C4 diagrams

Keep PlantUML C4 diagrams in:

```text
docs/architecture/
```

Required diagrams:
- `c4-context.puml`
- `c4-containers.puml`
- `c4-backend-components.puml`
- `flows/import-and-generate.puml`
- `flows/build-pack.puml`

The C4 model levels used:
- Level 1: System Context
- Level 2: Containers
- Level 3: Components
- Sequence-style flows for key use cases

---

## 23. Architecture summary

This backend is a:

```text
Multilingual Lexical Learning Backend
```

It uses:

```text
modular monolith
hexagonal architecture
language-agnostic domain model
dictionary source adapters
local LLM generation
review-before-publish workflow
versioned mobile packs
offline-first mobile delivery
```

The first implementation target is Spanish, but the architecture must allow adding Galician, Catalan, Basque, and other languages without rewriting the core.

The most important rule:

```text
Do not make the LLM the source of truth.
Use dictionaries and structured data as source material.
Use LLM only to generate learner-friendly content from validated inputs.
```
