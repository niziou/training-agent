# 01 — Szkielet FastAPI (slice 1)

## 🎯 Cel

- Działająca aplikacja FastAPI z endpointem `GET /health`.
- Konfiguracja czytana z env przez Pydantic Settings.
- Sesja bazy przez dependency injection.
- Uruchamialny stack `docker compose` (app + Postgres).
- Skonfigurowany `pytest` z pierwszym testem.

## 🧠 Koncepcje

### Dependency injection w FastAPI

FastAPI wstrzykuje zależności przez `Depends(...)`. Dzięki temu np. sesję bazy dostajesz jako argument funkcji-endpointu, a w testach podmieniasz ją na testową bez dotykania kodu produkcyjnego. To fundament testowalności całej aplikacji.

### Konfiguracja z env

Nie hardkoduj `DATABASE_URL`, kluczy itd. Używaj `pydantic-settings`: klasa `Settings` czyta zmienne środowiskowe i waliduje typy. Jedna instancja `Settings` = jedno źródło konfiguracji.

### Po co Docker Compose od początku

Baza w kontenerze = wszyscy mają identyczne środowisko, a ty nie instalujesz Postgresa ręcznie. `app` zależy od `postgres`, wolumen na dane jest trwały, aplikacja słucha na porcie 8000.

## 🔧 Wzorce

### `app/config.py`

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    database_url: str
    use_fake_llm: bool = True
    openai_api_key: str | None = None
    openai_model: str = "gpt-4.1-mini"
    # ... kolejne pola dołożysz w następnych rozdziałach

def get_settings() -> Settings:
    return Settings()  # rozważ cache przez functools.lru_cache
```

### `app/database.py` (szkielet — dokończysz)

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, DeclarativeBase

class Base(DeclarativeBase):
    pass

# engine i SessionLocal zbuduj z settings.database_url
# UWAGA: URL do Postgresa; sterownik psycopg (v3): postgresql+psycopg://...
```

### `app/dependencies.py`

```python
from collections.abc import Generator
from sqlalchemy.orm import Session

def get_db() -> Generator[Session, None, None]:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

### `app/main.py`

```python
from fastapi import FastAPI

def create_app() -> FastAPI:
    app = FastAPI(title="Training Agent")

    @app.get("/health")
    def health():
        return {"status": "ok"}

    return app

app = create_app()
```

### `docker-compose.yml` (fragment do uzupełnienia)

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: training
      POSTGRES_PASSWORD: training
      POSTGRES_DB: training
    volumes:
      - pgdata:/var/lib/postgresql/data
  app:
    build: .
    depends_on: [postgres]
    ports: ["8000:8000"]
    env_file: .env
volumes:
  pgdata:
```

## ✍️ Zadania

1. Utwórz `pyproject.toml`/`requirements.txt` z zależnościami: `fastapi`, `uvicorn[standard]`, `sqlalchemy`, `psycopg[binary]`, `alembic`, `pydantic`, `pydantic-settings`, `pytest`, `httpx` (do testów).
2. Napisz `config.py`, `database.py`, `dependencies.py`, `main.py` wg wzorców. Dokończ `engine`/`SessionLocal`.
3. Napisz `Dockerfile` (bazuj na `python:3.12-slim`, zainstaluj zależności, uruchom `uvicorn app.main:app --host 0.0.0.0 --port 8000`).
4. Dokończ `docker-compose.yml` i stwórz `.env` na bazie `.env.example` ze specyfikacji.
5. Dodaj `Makefile` z komendami: `run`, `test`, `migrate`, `seed`, `lint` (na razie część może być pusta/placeholder).
6. Napisz test `tests/test_health.py` używając `httpx`/`TestClient`, sprawdzający, że `GET /health` zwraca 200 i `{"status": "ok"}`.

## ✅ Definition of Done

- `docker compose up` startuje app + Postgres bez błędów.
- `curl localhost:8000/health` zwraca `{"status": "ok"}`.
- `GET /docs` (Swagger) się otwiera.
- `pytest` przechodzi (co najmniej test health).
- Konfiguracja jest czytana z env — zmiana `.env` zmienia zachowanie, nic nie jest zahardkodowane.

## ⚠️ Pułapki

- Zły sterownik/URL bazy. Specyfikacja używa `postgresql+psycopg://...` (psycopg 3), nie `psycopg2`.
- `app` startuje szybciej niż Postgres — połączenie odrzucone. Na razie wystarczy retry przy pierwszym żądaniu / restart; healthcheck Postgresa dołożysz opcjonalnie.
- Tworzenie `Settings()` w wielu miejscach z różnymi wartościami. Miej jedną funkcję dostępową.
- Logika w `health` poza `create_app` prowadzi do rozjazdów w testach — trzymaj fabrykę aplikacji.

## 📎 Specyfikacja

- `IMPLEMENTATION_TASKS.md` (Slice 1), `docs/01_architecture.md`, `docs/14_deployment.md`, `.env.example`
