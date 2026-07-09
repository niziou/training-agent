# 06 — Parser tekstu z FakeLLMClient (slice 5)

## 🎯 Cel

- Masz wąski interfejs `LLMClient` i jego implementację `FakeLLMClient`.
- Działa `POST /workouts/parse`: surowy tekst → ustrukturyzowany szkic treningu (bez zapisu).
- Wyjście LLM jest walidowane schematem Pydantic.
- Nierozwiązane ćwiczenia są oznaczane, nie zapisywane.

## 🧠 Koncepcje

### Dlaczego najpierw FakeLLMClient

Aplikacja ma być użyteczna **bez klucza API**. `FakeLLMClient` zwraca deterministyczne wyniki dla znanych wejść — idealne do testów i lokalnego developmentu. Ten sam interfejs później zaimplementuje prawdziwy model (rozdział 10). To jest wzorzec „port & adapter": kod aplikacji zależy od interfejsu, nie od dostawcy.

### Parser tylko ekstrahuje, nie klasyfikuje

Parser wyłuskuje to, co użytkownik napisał (ćwiczenia, serie, ciężary, RPE, typ treningu). **Nie** przypisuje mięśni ani nie tworzy ćwiczeń — to robią inne warstwy. Zasada rozdzielenia odpowiedzialności.

### Parsowanie ≠ zapis

`POST /workouts/parse` zwraca szkic z `resolution_status` per ćwiczenie i listą `unknown_exercises` + `warnings`. **Żaden zapis** się nie dzieje — użytkownik najpierw przegląda, potem zapisuje (przez `POST /workouts` z rozdziału 04).

### Statusy rozwiązania

`resolved_canonical`, `resolved_alias`, `fuzzy_match`, `unknown`, `pending_classification` — patrz `docs/04`.

## 🔧 Wzorce

### Interfejs LLM

```python
class LLMClient(Protocol):
    async def parse_workout(self, raw_text: str) -> ParsedWorkout: ...
    async def classify_exercise(self, request: ExerciseClassificationRequest) -> ExerciseClassificationDraft: ...
    async def suggest_workout(self, context: CoachContext, user_message: str) -> WorkoutSuggestion: ...
```

### Schemat wyjścia parsera (Pydantic wg `schemas/parsed_workout.schema.json`)

```python
class ParsedSet(BaseModel):
    weight_kg: float | None = None
    reps: int | None = None
    rpe: float | None = Field(default=None, ge=1, le=10)
    rir: float | None = Field(default=None, ge=0)
    is_warmup: bool
    notes: str | None = None

class ParsedExercise(BaseModel):
    raw_name: str
    notes: str | None = None
    sets: list[ParsedSet]

class ParsedWorkout(BaseModel):
    performed_at: str | None
    workout_type: str | None
    exercises: list[ParsedExercise]
    warnings: list[str] = []
```

### FakeLLMClient

```python
class FakeLLMClient:
    async def parse_workout(self, raw_text: str) -> ParsedWorkout:
        # deterministyczne fixture'y dla znanych wejść (np. przykłady z docs/17)
        # zwróć ParsedWorkout; NIE dotykaj bazy
        ...
```

### Wstrzykiwanie klienta

Wybór implementacji na podstawie `settings.use_fake_llm` — dostarcz przez dependency (`Depends(get_llm_client)`), żeby w testach łatwo podmienić.

## ✍️ Zadania

1. Zdefiniuj `LLMClient` (Protocol/ABC) i schematy Pydantic dokładnie wg `schemas/parsed_workout.schema.json`.
2. Zaimplementuj `FakeLLMClient.parse_workout` zwracający deterministyczne wyniki dla przykładów z `docs/17_examples.md`.
3. Zaimplementuj `WorkoutParserService`: woła `llm.parse_workout`, waliduje Pydantic, rozwiązuje ćwiczenia (`ExerciseResolutionService`), buduje odpowiedź z `resolution_status` i `unknown_exercises`.
4. Dodaj `POST /workouts/parse` (przyjmuje `raw_text`, opcjonalny `performed_at_hint`).
5. Dodaj dependency `get_llm_client` przełączające Fake/real wg configu.
6. Testy: parsowanie znanego tekstu, wykrycie nieznanego ćwiczenia, brak jakiegokolwiek zapisu do bazy.

## ✅ Definition of Done

- `POST /workouts/parse` z FakeLLMClient zwraca poprawny szkic dla przykładowego tekstu.
- Nieznane ćwiczenia są w `unknown_exercises`, znane mają `resolution_status`.
- Endpoint niczego nie zapisuje (sprawdzone testem).
- Wyjście niezgodne ze schematem jest odrzucane walidacją (przetestuj celowo złym fixture).

## ⚠️ Pułapki

- Pokusa zapisu treningu w `/parse`. Nie. Parsowanie i zapis to osobne kroki.
- Brak walidacji wyjścia Fake „bo przecież ja je tworzę" — waliduj zawsze tym samym schematem, którego użyje prawdziwy LLM.
- Twardo zakodowany wybór klienta — używaj DI, inaczej testy będą uciążliwe.
- Mieszanie ról: parser nie przypisuje mięśni.

## 📎 Specyfikacja

- `docs/11_llm_contracts.md`, `docs/04_api_contracts.md`, `schemas/parsed_workout.schema.json`, `prompts/workout_parser.md`, `docs/17_examples.md`
