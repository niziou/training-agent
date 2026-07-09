# Training Agent — kurs budowania aplikacji

Praktyczny, wieloetapowy kurs, w którym **sam budujesz** backendowego „AI trenera" z warstwą głosową, zgodnie ze specyfikacją z `training-agent-docs-with-voice`.

To nie jest gotowe rozwiązanie do skopiowania. Każdy rozdział prowadzi cię przez temat: tłumaczy **po co** i **dlaczego**, pokazuje kluczowe wzorce i fragmenty kodu, a potem daje **zadania** i **checkpointy**, które realizujesz samodzielnie. Kod piszesz ty — kurs pilnuje kierunku.

## Dla kogo

- Programista uczący się Pythona/FastAPI na realnym, nietrywialnym projekcie.
- Ktoś, kto chce zrozumieć architekturę „LLM jako interpreter, baza jako źródło prawdy", a nie tylko sklecić CRUD.

## Wymagania wstępne

- Python 3.12+, umiejętność czytania kodu Pythona.
- Podstawy HTTP/REST i SQL.
- Docker + Docker Compose zainstalowane.
- Terminal, git, edytor kodu.

Nie musisz wcześniej znać: FastAPI, SQLAlchemy 2.0, Pydantic v2, Alembic, pytest — tych narzędzi uczysz się po drodze.

## Jak korzystać z kursu

1. Rób rozdziały **po kolei** — każdy zakłada, że poprzedni działa.
2. Najpierw przeczytaj sekcje *Cel* i *Koncepcje*, dopiero potem *Zadania*.
3. Zadania rób samodzielnie. Fragmenty kodu w rozdziale to **wzorce do zrozumienia**, nie kompletne pliki do wklejenia.
4. Nie idź dalej, dopóki nie spełnisz *Definition of Done* danego rozdziału.
5. Utknąłeś? Zajrzyj do sekcji *Pułapki*, a potem do odpowiedniego dokumentu w `docs/` specyfikacji.

## Konwencje w kursie

- 🎯 **Cel** — co umiesz/masz po rozdziale.
- 🧠 **Koncepcje** — teoria i uzasadnienie decyzji.
- 🔧 **Wzorce** — szkielety kodu do zrozumienia i uzupełnienia.
- ✍️ **Zadania** — co masz zbudować sam.
- ✅ **Definition of Done** — mierzalne kryteria zaliczenia.
- ⚠️ **Pułapki** — typowe błędy.
- 📎 **Specyfikacja** — dokumenty źródłowe do danego etapu.

## Naczelna zasada architektury (zapamiętaj ją na cały kurs)

```
LLM      = interpretacja + rozumowanie + wyjaśnianie
Backend  = prawda + walidacja + reguły + persystencja
```

Baza danych jest jedynym źródłem prawdy. LLM **nigdy** nie pisze do bazy bezpośrednio, nie liczy analityki i nie tworzy po cichu ćwiczeń. Każde wyjście LLM przechodzi walidację Pydantic i (gdzie trzeba) potwierdzenie użytkownika.

## Materiały pomocnicze

- **[CHEATSHEET.md](CHEATSHEET.md)** — ściąga komend (venv, Docker Compose, Alembic, pytest, psql, curl, env) + mapowanie rozdział → komendy.

## Program kursu

### Faza 0 — Fundamenty
- **[00 — Środowisko i fundamenty pojęciowe](00_setup_i_fundamenty.md)**

### Faza 1 — Rdzeń backendu (działający log treningowy + wolumen)
- **[01 — Szkielet FastAPI](01_szkielet_fastapi.md)** (slice 1)
- **[02 — Baza danych i modele SQLAlchemy](02_baza_i_modele.md)** (slice 2)
- **[03 — Seed i ontologia treningowa](03_seed_i_ontologia.md)** (slice 2)
- **[04 — Workout CRUD i rozwiązywanie ćwiczeń](04_workout_crud.md)** (slice 3)
- **[05 — Silnik wolumenu](05_silnik_wolumenu.md)** (slice 4)

### Faza 2 — Warstwa LLM
- **[06 — Parser tekstu z FakeLLMClient](06_parser_tekstu.md)** (slice 5)
- **[07 — Klasyfikator nieznanych ćwiczeń](07_klasyfikator_cwiczen.md)** (slice 6)
- **[08 — Coach: kontekst i sugestie](08_coach.md)** (slice 7)

### Faza 3 — Interfejs i realny model
- **[09 — UI MVP (Jinja2 + HTMX)](09_ui_mvp.md)** (slice 8)
- **[10 — Prawdziwy LLM i retry/repair](10_prawdziwy_llm.md)** (slice 9)

### Faza 4 — Głos
- **[11 — Wejście głosowe](11_wejscie_glosowe.md)** (slice 10)

## Kamienie milowe

- Po Fazie 1: zapisujesz treningi i widzisz tygodniowy wolumen efektywnych serii — bez żadnego LLM.
- Po Fazie 2: wklejasz surowy tekst → dostajesz ustrukturyzowany szkic; nieznane ćwiczenia trafiają do propozycji; coach generuje plan.
- Po Fazie 3: obsługa z przeglądarki + realny model za tym samym interfejsem.
- Po Fazie 4: logujesz trening głosem (nagranie → transkrypt → edycja → parsowanie → zapis).
