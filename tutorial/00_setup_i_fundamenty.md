# 00 — Środowisko i fundamenty pojęciowe

## 🎯 Cel

- Masz gotowe środowisko: Python 3.12+, wirtualne środowisko, git, Docker.
- Rozumiesz architekturę warstwową, którą będziesz budować przez cały kurs.
- Rozumiesz, dlaczego LLM jest tu tylko „tłumaczem", a nie mózgiem trzymającym prawdę.

## 🧠 Koncepcje

### Dlaczego backend-first, a nie „chatbot z pamięcią"

Chatbot potrafi rozmawiać o treningu, ale nie odpowie **dokładnie** na pytania typu „ile serii roboczych na czworogłowe zrobiłem w tym tygodniu?". To wymaga policzalnych, ustrukturyzowanych danych. Dlatego:

- treningi trzymamy w relacyjnej bazie (Postgres),
- obliczenia (wolumen, progresja) robimy deterministycznie w Pythonie,
- LLM używamy tylko tam, gdzie potrzebne jest rozumienie języka: parsowanie bałaganu, klasyfikacja nieznanych ćwiczeń, rekomendacja i wyjaśnienie.

### Warstwy aplikacji

```
API (routery FastAPI)      ← cienkie: przyjmij request, zawołaj serwis, zwróć response
  └── Services             ← logika biznesowa / use case'y
        └── Repositories   ← jedyne miejsce dotykające bazy
              └── DB (Postgres)
  └── LLM clients          ← wąski interfejs, wymienne implementacje (Fake / prawdziwy)
```

Reguła, której będziemy pilnować bezwzględnie: **routery nie zawierają logiki biznesowej**, a **LLM nie ma dostępu do bazy**.

### Przepływ danych przez system

```
wejście użytkownika
  → serwis FastAPI
  → walidacja i zebranie kontekstu (deterministycznie)
  → workflow LLM/tool tam, gdzie się przydaje
  → walidacja Pydantic
  → potwierdzenie użytkownika (gdy trzeba)
  → zapis do bazy
```

Zapamiętaj kierunek: dane „utwardzają się" w miarę przechodzenia przez warstwy. Surowy tekst jest miękki, wpis w bazie jest twardy.

## 🔧 Wzorce

### Struktura projektu (docelowa)

```
training-agent/
  app/
    main.py          # tworzenie aplikacji FastAPI
    config.py        # ustawienia z env (Pydantic Settings)
    database.py      # silnik + sesje SQLAlchemy
    dependencies.py  # zależności FastAPI (sesja DB, klienci)
    models/          # modele SQLAlchemy (tabele)
    schemas/         # modele Pydantic (walidacja I/O)
    repositories/    # dostęp do bazy
    services/        # logika biznesowa
    llm/             # interfejs + implementacje klientów LLM
    api/             # routery
    ui/              # szablony Jinja2 (później)
    seed.py          # dane startowe
  alembic/           # migracje
  tests/
  docker-compose.yml
  Dockerfile
  pyproject.toml (lub requirements.txt)
  .env.example
```

### Rozróżnienie: model SQLAlchemy vs schemat Pydantic

To dwie różne rzeczy o podobnych nazwach — nie myl ich:

- **model SQLAlchemy** (`app/models/`) = wiersz w tabeli, mapowanie ORM.
- **schemat Pydantic** (`app/schemas/`) = kształt danych na wejściu/wyjściu API i walidacja LLM.

Nigdy nie zwracaj modelu ORM prosto z API — zawsze mapuj na schemat Pydantic. To izoluje warstwę bazy od kontraktu API.

## ✍️ Zadania

1. Zainstaluj Python 3.12+ i sprawdź: `python3 --version`.
2. Utwórz katalog projektu obok kursu, np. `~/projects/training-agent/` i w nim repo git (`git init`). Kurs jest w podkatalogu `tutorial/`.
3. Utwórz i aktywuj wirtualne środowisko (`python3 -m venv .venv && source .venv/bin/activate`).
4. Zdecyduj o menedżerze zależności (proste: `pip` + `requirements.txt`; nowocześniej: `uv` lub `poetry`). Na potrzeby kursu wystarczy `pip`.
5. Sprawdź, że masz `docker` i `docker compose` (`docker compose version`).
6. Narysuj (na kartce/w pliku) diagram warstw i zaznacz strzałkami, w którą stronę wolno wołać (API→service→repo→DB), a czego robić nie wolno (API→DB, LLM→DB).

## ✅ Definition of Done

- `python3 --version` pokazuje 3.12+.
- Masz repo git z aktywnym venv i pustą strukturą `app/` (same puste katalogi na razie wystarczą).
- Potrafisz własnymi słowami wyjaśnić, dlaczego LLM nie zapisuje do bazy.

## ⚠️ Pułapki

- Instalowanie pakietów globalnie zamiast w venv — później konflikty wersji.
- Mylenie modeli ORM ze schematami Pydantic. Trzymaj je w osobnych katalogach od początku.
- Pokusa, żeby „na szybko" wołać bazę z routera. Nie rób tego nawet raz — łamie to całą architekturę.

## 📎 Specyfikacja

- `README.md`, `CLAUDE.md`, `PROJECT_SCOPE.md`
- `docs/00_vision.md`, `docs/01_architecture.md`
