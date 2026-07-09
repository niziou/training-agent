# Cheatsheet — Training Agent

Szybka ściąga komend i wzorców używanych w całym kursie. Zakłada strukturę projektu z rozdziału 00 i stack ze specyfikacji (FastAPI + Postgres + SQLAlchemy 2.0 + Alembic + Pydantic v2 + Docker Compose + pytest).

---

## Środowisko / venv

```bash
python3 --version                     # sprawdź 3.12+
python3 -m venv .venv                  # utwórz venv
source .venv/bin/activate              # aktywuj (bash/zsh)
deactivate                             # dezaktywuj
pip install -r requirements.txt        # instalacja zależności
pip freeze > requirements.txt          # zapisz aktualne wersje
```

Zależności bazowe kursu:

```bash
pip install "fastapi" "uvicorn[standard]" "sqlalchemy" "psycopg[binary]" \
            "alembic" "pydantic" "pydantic-settings" "pytest" "httpx" \
            "jinja2" "python-multipart" "rapidfuzz"
```

`python-multipart` — potrzebne do uploadu audio (rozdział 11). `rapidfuzz` — fuzzy matching (rozdział 07).

---

## Uruchamianie aplikacji

```bash
uvicorn app.main:app --reload                     # lokalnie, hot-reload
uvicorn app.main:app --host 0.0.0.0 --port 8000   # jak w kontenerze
```

Przydatne URL-e:

```
http://localhost:8000/health     # healthcheck
http://localhost:8000/docs       # Swagger UI (interaktywne API)
http://localhost:8000/redoc      # ReDoc
http://localhost:8000/ui/...     # strony (od rozdziału 09)
```

---

## Docker Compose

```bash
docker compose up                 # start (foreground, widzisz logi)
docker compose up -d              # start w tle
docker compose up --build         # przebuduj obrazy i start
docker compose down               # stop + usuń kontenery
docker compose down -v            # + usuń wolumeny (KASUJE dane Postgresa!)
docker compose ps                 # lista usług
docker compose logs -f app        # logi aplikacji (follow)
docker compose logs -f postgres   # logi bazy
docker compose exec app bash      # shell w kontenerze app
docker compose exec app pytest    # testy w kontenerze
docker compose restart app        # restart samej aplikacji
```

---

## Alembic (migracje)

```bash
alembic init alembic                                  # jednorazowa inicjalizacja
alembic revision --autogenerate -m "initial mvp tables"  # wygeneruj migrację z modeli
alembic revision -m "manual change"                   # pusta migracja (ręczna)
alembic upgrade head                                  # zastosuj wszystkie migracje
alembic upgrade +1                                    # o jedną w górę
alembic downgrade -1                                  # o jedną w dół
alembic downgrade base                                # cofnij wszystko
alembic current                                       # aktualna wersja
alembic history --verbose                             # historia migracji
alembic heads                                         # sprawdź rozjazdy (multiple heads)
```

⚠️ Autogenerate widzi tylko modele **zaimportowane** przed `Base.metadata`. Importuj wszystkie modele w `app/models/__init__.py` i ustaw `target_metadata = Base.metadata` w `alembic/env.py`.

W kontenerze:

```bash
docker compose exec app alembic upgrade head
```

---

## Seed

```bash
python -m app.seed                        # jeśli seed.py ma blok uruchomieniowy
docker compose exec app python -m app.seed
make seed
```

---

## pytest

```bash
pytest                          # wszystkie testy
pytest -q                       # zwięźle
pytest -v                       # szczegółowo
pytest tests/test_volume.py     # jeden plik
pytest tests/test_volume.py::test_warmups_excluded   # jeden test
pytest -k "volume and warmup"   # po wyrażeniu w nazwie
pytest -x                       # stop na pierwszym błędzie
pytest --lf                     # tylko te, które ostatnio padły
pytest -s                       # pokaż print/logi (bez capture)
pytest --cov=app                # pokrycie (wymaga pytest-cov)
```

Testy async (parser/coach/voice) — dodaj `pytest-asyncio` i oznaczaj `@pytest.mark.asyncio` (lub ustaw `asyncio_mode = auto`).

---

## Postgres / psql

```bash
docker compose exec postgres psql -U training -d training   # wejdź do bazy
```

W `psql`:

```
\dt                 -- lista tabel
\d+ workouts        -- schemat tabeli (kolumny, FK, indeksy)
\di                 -- lista indeksów
\l                  -- lista baz
\du                 -- lista ról
\q                  -- wyjście
SELECT count(*) FROM workouts;
SELECT * FROM exercise_aliases LIMIT 20;
TRUNCATE workouts CASCADE;   -- wyczyść (ostrożnie)
```

URL połączenia (ze specyfikacji):

```
DATABASE_URL=postgresql+psycopg://training:training@postgres:5432/training
```

Z hosta (poza kontenerem) użyj `localhost` zamiast `postgres`, jeśli port jest wystawiony.

---

## curl — szybkie próby API

```bash
# health
curl -s localhost:8000/health | jq

# zapis treningu
curl -s -X POST localhost:8000/workouts \
  -H 'Content-Type: application/json' \
  -d '{"performed_at":"2026-07-06T18:00:00+02:00","workout_type":"A",
       "exercises":[{"name":"Back Squat","raw_name":"przysiad",
       "sets":[{"weight_kg":20,"reps":10,"is_warmup":true},
               {"weight_kg":80,"reps":5,"rpe":7.5}]}]}' | jq

# parsowanie tekstu
curl -s -X POST localhost:8000/workouts/parse \
  -H 'Content-Type: application/json' \
  -d '{"raw_text":"Trening B\nMartwy 110x5x2\nOHP 50x5x3"}' | jq

# tygodniowy wolumen
curl -s "localhost:8000/analytics/weekly-volume" | jq

# klasyfikacja nieznanego ćwiczenia
curl -s -X POST localhost:8000/exercises/classify \
  -H 'Content-Type: application/json' \
  -d '{"raw_name":"Landmine laterlal barbel raise","create_proposal":true}' | jq

# sugestia coacha
curl -s -X POST localhost:8000/coach/suggest-workout \
  -H 'Content-Type: application/json' \
  -d '{"requested_workout_type":"A","user_message":"Czuję się mocno, ale bez głupich skoków","save_suggestion":false}' | jq

# upload audio (rozdział 11)
curl -s -X POST localhost:8000/voice/sessions/<id>/audio \
  -F "file=@nagranie.webm;type=audio/webm" | jq
```

`jq` ładnie formatuje JSON — jeśli nie masz, pomiń `| jq`.

---

## Makefile (cele z `docs/14`)

```bash
make run       # uruchom aplikację (compose up)
make test      # pytest
make migrate   # alembic upgrade head
make seed      # skrypt seedujący
make lint      # ruff/mypy
```

---

## Lint / typy

```bash
ruff check .            # linter
ruff check . --fix      # + autofix
ruff format .           # formatowanie
mypy app                # sprawdzanie typów (opcjonalne)
```

---

## Git (przypomnienie: commity/pushe robisz Ty sam)

```bash
git status
git add -p                       # przeglądaj zmiany kawałkami
git diff
git log --oneline --graph -20
```

---

## Zmienne środowiskowe (`.env`)

```bash
DATABASE_URL=postgresql+psycopg://training:training@postgres:5432/training
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4.1-mini
OPENAI_BASE_URL=
USE_FAKE_LLM=true

# Voice (rozdział 11)
STT_PROVIDER=fake
VOICE_AUDIO_RETENTION_MODE=delete_after_transcription   # keep | disabled
VOICE_MAX_AUDIO_SIZE_MB=50
VOICE_ALLOWED_MIME_TYPES=audio/webm,audio/mpeg,audio/wav,audio/mp4
```

Zasada wyboru klienta LLM (ustalona w rozdz. 10): `USE_FAKE_LLM=true` → zawsze Fake; w przeciwnym razie pusty `OPENAI_API_KEY` → fallback na Fake.

---

## Szybkie mapowanie: rozdział → komendy, które zaczną działać

| Rozdział | „Działa", gdy przechodzi |
|---|---|
| 01 | `curl /health`, `pytest`, `docker compose up` |
| 02 | `alembic upgrade head`, `\dt` w psql |
| 03 | `make seed` (idempotentnie) |
| 04 | `curl -X POST /workouts`, `GET /workouts` |
| 05 | `GET /analytics/weekly-volume`, testy wolumenu |
| 06 | `POST /workouts/parse` (Fake LLM) |
| 07 | `POST /exercises/classify` + accept |
| 08 | `POST /coach/suggest-workout` (Fake LLM) |
| 09 | `http://localhost:8000/ui/...` w przeglądarce |
| 10 | te same endpointy z `USE_FAKE_LLM=false` |
| 11 | `POST /voice/...` pełny cykl, `/ui/voice-log` |
