# 04 — Workout CRUD i rozwiązywanie ćwiczeń (slice 3)

## 🎯 Cel

- Masz schematy Pydantic dla treningu (request/response).
- Masz `WorkoutRepository`, `WorkoutService` i `ExerciseResolutionService`.
- Działają endpointy: `POST /workouts`, `GET /workouts`, `GET /workouts/{id}`, `DELETE /workouts/{id}`.
- Nieznane ćwiczenia są odrzucane (422), a nie po cichu tworzone.
- Masz testy tych zachowań.

## 🧠 Koncepcje

### Rozwiązywanie ćwiczeń (exercise resolution)

Użytkownik wpisuje `przysiad`, a w bazie jest `Back Squat`. `ExerciseResolutionService` mapuje surową nazwę na kanoniczne ćwiczenie: normalizacja → dokładny alias → nazwa kanoniczna → (później) fuzzy. Jeśli nie znajdzie — zwraca „unresolved".

Ważne: przy zapisie treningu **odrzucamy** nierozwiązane ćwiczenia (422 z listą nazw), chyba że request jawnie na to pozwala lub istnieje zaakceptowana propozycja. To wymusza jakość danych (ADR 004).

### Zachowaj surową nazwę

`workout_exercises.raw_name` przechowuje dokładnie to, co wpisał użytkownik — nawet po zmapowaniu na kanoniczne ćwiczenie. Dzięki temu nic nie ginie i można audytować interpretacje.

### Transakcyjność

Zapis treningu (workout + exercises + sets) musi być **atomowy**. Albo zapisuje się wszystko, albo nic. Używasz jednej transakcji/sesji; przy błędzie — rollback.

### Cienki router, gruby serwis

Router `POST /workouts`: waliduje request (Pydantic), woła `WorkoutService.create_workout(...)`, zwraca response. Cała logika (rozwiązywanie, walidacja, zapis) siedzi w serwisie.

## 🔧 Wzorce

### Schemat wejścia (fragment)

```python
from pydantic import BaseModel
from datetime import datetime

class SetIn(BaseModel):
    weight_kg: float | None = None
    reps: int | None = None
    rpe: float | None = None
    is_warmup: bool = False

class ExerciseIn(BaseModel):
    name: str                 # nazwa kanoniczna do rozwiązania
    raw_name: str | None = None
    notes: str | None = None
    sets: list[SetIn]

class WorkoutCreate(BaseModel):
    performed_at: datetime
    workout_type: str | None = None
    raw_text: str | None = None
    notes: str | None = None
    exercises: list[ExerciseIn]
```

### Serwis (szkielet logiki)

```python
class WorkoutService:
    def create_workout(self, data: WorkoutCreate) -> Workout:
        unresolved = []
        resolved = []
        for ex in data.exercises:
            match = self.resolver.resolve(ex.name or ex.raw_name)
            if match is None:
                unresolved.append(ex.name)
            else:
                resolved.append((ex, match))
        if unresolved:
            raise UnresolvedExercisesError(unresolved)  # → router mapuje na 422
        # w JEDNEJ transakcji: utwórz Workout, WorkoutExercise (z raw_name), WorkoutSet
        ...
```

## ✍️ Zadania

1. Zaimplementuj `ExerciseResolutionService.resolve(raw_name)` zwracający dopasowane ćwiczenie lub `None`. Kolejność: normalizacja → alias → nazwa kanoniczna.
2. Zaimplementuj `WorkoutRepository` (dostęp do bazy) i `WorkoutService` (logika). Repo nie zawiera logiki biznesowej, serwis nie robi surowego SQL.
3. Zaimplementuj 4 endpointy CRUD wg `docs/04_api_contracts.md`. `GET /workouts` obsłuż `limit/offset/workout_type/from_date/to_date`.
4. Zwróć 422 z listą nierozwiązanych nazw, gdy któreś ćwiczenie się nie mapuje.
5. Napisz testy: (a) poprawny zapis transakcyjny, (b) odrzucenie nierozwiązanego ćwiczenia, (c) zachowanie `raw_name`, (d) `GET`/`DELETE`.

## ✅ Definition of Done

- `POST /workouts` z rozwiązywalnymi ćwiczeniami zapisuje trening + serie i zwraca jego id.
- `POST /workouts` z nieznanym ćwiczeniem zwraca 422 i listę nazw; nic nie zapisuje.
- `raw_name` jest zachowane w bazie.
- `DELETE /workouts/{id}` kasuje trening wraz z seriami.
- Testy CRUD przechodzą.

## ⚠️ Pułapki

- Brak rollbacku przy częściowym błędzie → osierocone rekordy. Testuj ścieżkę błędu.
- Rozwiązywanie po nieznormalizowanej nazwie → aliasy nie trafiają. Normalizuj tak samo jak przy seedzie.
- Logika w routerze zamiast w serwisie — łamie architekturę i utrudnia testy.
- Zwracanie modelu ORM z API zamiast schematu Pydantic response.

## 📎 Specyfikacja

- `docs/04_api_contracts.md`, `docs/02_domain_model.md`, `docs/13_testing_strategy.md`, `docs/18_adrs.md` (ADR 004)
