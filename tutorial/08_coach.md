# 08 — Coach: kontekst i sugestie (slice 7)

## 🎯 Cel

- Masz `CoachContextService` budujący kuratorowany kontekst dla LLM.
- Masz `PlanningRulesService` generujący **deterministyczne** podpowiedzi (hints).
- Działa `GET /coach/context` i `POST /coach/suggest-workout` (z FakeLLMClient).
- Sugestia jest walidowana schematem; model nie zmyśla historii.

## 🧠 Koncepcje

### Kontekst zamiast „całej bazy"

LLM nie dostaje całej bazy. `CoachContextService` buduje wąski, policzalny kontekst: ostatnie 5–10 treningów, tygodniowy wolumen, aktywne ograniczenia, historia kluczowych ćwiczeń dla żądanego typu, aktualny plan, ostatnie metryki, podpowiedzi planistyczne.

### Deterministyczne hints przed LLM

`PlanningRulesService` liczy w Pythonie twarde podpowiedzi, których LLM ma użyć — nie wymyślać:
- **bez dużych skoków** ciężaru (>5–10% tylko na wyraźną prośbę),
- top set + back-off przy niepewnych dniach,
- szacunek dla świeżych ciężkich wzorców (ciężki hinge w ostatnich 48–72h → nie powtarzaj),
- ograniczenia/kontuzje ważniejsze niż ambicja,
- wolumen poniżej targetu → akcesoria mogą go dobić; powyżej → odpuść.

Reguły są w kodzie, testowalne. LLM tylko ubiera je w plan i wyjaśnienie.

### Model nie zmyśla

Sugestia zawiera `warnings` (np. „mało danych o przysiadzie, nie skacz na 3x5x100") i `explanation`. Gdy brakuje danych, model ma to **powiedzieć**, nie zgadywać.

## 🔧 Wzorce

### Schemat sugestii (wg `schemas/workout_suggestion.schema.json`)

```python
class SuggestionSet(BaseModel):
    weight_kg: float | None = None
    reps: int | None = None
    rpe_target: float | None = Field(default=None, ge=1, le=10)
    is_warmup: bool
    notes: str | None = None

class SuggestionExercise(BaseModel):
    name: str
    goal: str
    sets: list[SuggestionSet]
    notes: str | None = None

class WorkoutSuggestion(BaseModel):
    workout_type: str
    summary: str
    exercises: list[SuggestionExercise]
    warnings: list[str] = []
    explanation: str
```

### Przepływ suggest-workout

```
build_context(requested_type, user_message)
  → generate_hints(context)        # deterministycznie
  → llm.suggest_workout(context, user_message)
  → walidacja Pydantic
  → zwróć plan + warnings + explanation
```

### Przykład hints (fragment)

```json
{"volume_hints": [{"muscle_group": "quadriceps", "status": "low", "hint": "needs more work"}],
 "recovery_hints": ["Heavy deadlift 48h ago; avoid maximal hinge."],
 "constraint_hints": ["Active left hand injury; avoid heavy grip."]}
```

## ✍️ Zadania

1. Zaimplementuj `CoachContextService.build_context(...)` — zbierz elementy kontekstu przez istniejące serwisy/repo (wolumen z rozdziału 05, ograniczenia, ostatnie treningi, historia ćwiczeń).
2. Zaimplementuj `PlanningRulesService.generate_hints(context)` z regułami 1–5 z `docs/10_progression_engine.md`. To czysty, testowalny Python.
3. Rozszerz `FakeLLMClient.suggest_workout` o deterministyczny plan zgodny ze schematem (użyj przykładu z `docs/04`).
4. Dodaj `GET /coach/context` i `POST /coach/suggest-workout` (`requested_workout_type`, `user_message`, `save_suggestion`).
5. Endpointy dot. `constraints` i `body-metrics` (`docs/04`), których potrzebuje kontekst — jeśli jeszcze nie istnieją, dodaj proste CRUD.
6. Testy: kontekst zawiera tylko aktywne ograniczenia; sugestia jest walidowana; warnings z hints trafiają do odpowiedzi; brak danych → brak zmyślania.

## ✅ Definition of Done

- `POST /coach/suggest-workout` z FakeLLMClient zwraca zwalidowany plan z `warnings` i `explanation`.
- Hints są liczone deterministycznie i wpływają na `warnings`.
- `GET /coach/context` zwraca komplet elementów kontekstu.
- Testy kontekstu i sugestii przechodzą.

## ⚠️ Pułapki

- Wrzucanie „wszystkiego" do kontekstu — rośnie koszt i szum. Trzymaj kurację z `docs/06`.
- Reguły planistyczne w promcie zamiast w kodzie — tracisz determinizm i testy.
- Sugestia niezwalidowana — malformed plan trafia do UI.
- Ignorowanie aktywnych ograniczeń — złam tę zasadę raz i coach staje się niebezpieczny.

## 📎 Specyfikacja

- `docs/05_agentic_workflows.md`, `docs/06_memory_model.md`, `docs/10_progression_engine.md`, `docs/04_api_contracts.md`, `schemas/workout_suggestion.schema.json`, `prompts/coach_suggestion.md`
