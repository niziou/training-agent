# 02 — Baza danych i modele SQLAlchemy (slice 2, część 1)

## 🎯 Cel

- Masz modele SQLAlchemy 2.0 dla rdzenia: `User`, `MovementPattern`, `MuscleGroup`, `Exercise`, `ExerciseAlias`, `ExerciseMuscleContribution`, `Workout`, `WorkoutExercise`, `WorkoutSet`.
- Masz pierwszą migrację Alembic tworzącą wszystkie tabele MVP.
- Rozumiesz relacje i klucze obce między encjami.

## 🧠 Koncepcje

### Model domenowy w skrócie

Rdzeń dzieli się na dwie części:

1. **Katalog wiedzy o ćwiczeniach** (globalny, nie per-user): `exercises` + `exercise_aliases` + `movement_patterns` + `muscle_groups` + `exercise_muscle_contributions`. To „baza wiedzy", nie tylko lista nazw.
2. **Log treningowy** (per-user): `workouts` → `workout_exercises` → `workout_sets`.

Kluczowa tabela łącząca światy: `exercise_muscle_contributions` — mówi, ile jedna seria danego ćwiczenia „dolicza" do danej grupy mięśniowej (skala 0.0–1.0). Na tym oprze się cały silnik wolumenu.

### Decyzje schematu (ze specyfikacji)

- **UUID** jako klucze główne.
- **timestamptz** — daty ze strefą czasową.
- `exercise_aliases.normalized_alias` jest **unikalny** i indeksowany — to serce rozwiązywania nazw.
- `exercise_muscle_contributions` ma `unique(exercise_id, muscle_group_id)`.
- Kasowanie treningu kaskaduje na `workout_exercises` i dalej na `workout_sets` (`ON DELETE CASCADE`).

### SQLAlchemy 2.0 — styl `Mapped`

W SQLAlchemy 2.0 kolumny deklarujesz typowanym stylem `Mapped[...]` + `mapped_column(...)`. Relacje przez `relationship(...)`. To daje wsparcie typów i czytelność.

## 🔧 Wzorce

### Przykład modelu (do rozszerzenia)

```python
import uuid
from datetime import datetime
from sqlalchemy import ForeignKey, String, Numeric, func
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.orm import Mapped, mapped_column, relationship
from app.database import Base

class Exercise(Base):
    __tablename__ = "exercises"

    id: Mapped[uuid.UUID] = mapped_column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    canonical_name: Mapped[str] = mapped_column(String, unique=True)
    display_name: Mapped[str | None]
    movement_pattern_id: Mapped[uuid.UUID | None] = mapped_column(ForeignKey("movement_patterns.id"))
    # ... pozostałe pola metadanych z docs/02
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())

    contributions: Mapped[list["ExerciseMuscleContribution"]] = relationship(back_populates="exercise")
    aliases: Mapped[list["ExerciseAlias"]] = relationship(back_populates="exercise")
```

### Relacja z kaskadą

```python
class Workout(Base):
    __tablename__ = "workouts"
    id: Mapped[uuid.UUID] = mapped_column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    # ...
    exercises: Mapped[list["WorkoutExercise"]] = relationship(
        back_populates="workout",
        cascade="all, delete-orphan",
    )
```

### Alembic

```bash
alembic init alembic
# skonfiguruj sqlalchemy.url tak, by brał z env (albo nadpisz w env.py)
# ustaw target_metadata = Base.metadata (zaimportuj wszystkie modele!)
alembic revision --autogenerate -m "initial mvp tables"
alembic upgrade head
```

## ✍️ Zadania

1. Zamodeluj wszystkie tabele MVP z `docs/03_database_schema.md`. Dokładnie odwzoruj typy, nullowalność, `unique`, klucze obce i indeksy (`idx_workouts_user_performed_at`, indeks na `normalized_alias`, itd.).
2. Dodaj ograniczenia z `workout_sets`: `pain_score` 0–10, `rpe` 1–10, `rir` >= 0 (użyj `CheckConstraint`).
3. Skonfiguruj Alembic tak, aby `target_metadata` = metadata twojej `Base`, a URL bazy pochodził z env.
4. Zaimportuj wszystkie modele w jednym miejscu (np. `app/models/__init__.py`), żeby autogenerate je widział.
5. Wygeneruj i uruchom pierwszą migrację. Sprawdź w bazie, że tabele istnieją.
6. (Świadoma decyzja projektowa) `exercises` **nie** ma `user_id` — katalog jest współdzielony. Zanotuj to sobie.

## ✅ Definition of Done

- `alembic upgrade head` tworzy wszystkie tabele MVP bez błędów.
- Podejrzenie schematu w bazie (`\d+ workouts` w `psql`) pokazuje właściwe kolumny, FK i indeksy.
- `alembic downgrade base` i ponowny `upgrade` działają (migracja jest odwracalna).
- Relacje działają: usunięcie `Workout` kasuje powiązane `workout_exercises` i `workout_sets`.

## ⚠️ Pułapki

- **Autogenerate nie widzi modeli, których nie zaimportowałeś** — migracja wyjdzie pusta. Importuj wszystkie modele przed `Base.metadata`.
- Zapomniany `default=uuid.uuid4` → błąd przy insertach (brak PK).
- Mylenie `default` (po stronie Pythona) z `server_default` (po stronie bazy) dla `created_at`.
- `numeric` vs `float`: dla ciężarów/kontrybucji używaj `Numeric` — unikasz błędów zaokrągleń.
- Brak `cascade`/`ON DELETE CASCADE` → osierocone serie po usunięciu treningu.

## 📎 Specyfikacja

- `docs/03_database_schema.md`, `docs/02_domain_model.md`
