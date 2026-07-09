# 07 — Klasyfikator nieznanych ćwiczeń (slice 6)

## 🎯 Cel

- Masz tabelę propozycji + migrację (jeśli nie dodana wcześniej).
- Działa pipeline klasyfikacji: normalizacja → alias → kanoniczne → fuzzy → LLM → walidacja → propozycja.
- Działają endpointy: `POST /exercises/classify`, lista propozycji, `PATCH`, `accept`, `reject`.
- Zaakceptowana propozycja tworzy `Exercise` + `ExerciseAlias` + `ExerciseMuscleContribution`.

## 🧠 Koncepcje

### Nieznane ćwiczenia to obywatel pierwszej kategorii

Realny użytkownik wpisze `Landmine laterlal barbel raise` (z literówkami). Nie da się zahardkodować wszystkiego. System **proponuje** klasyfikację, ale **user zatwierdza** — bo błędna klasyfikacja zatruwa cały przyszły wolumen i planowanie (ADR 004).

### Pipeline

```
raw name → normalize → exact alias → canonical → fuzzy match
        → (jeśli nierozwiązane) LLM classifier
        → walidacja wyjścia → zapis propozycji (status pending)
        → review usera → accept / edit / reject
```

Progi fuzzy (`docs/08`): dokładny alias = automatycznie; >0.92 = sugeruj alias (nadal review); 0.75–0.92 = kandydat „similar"; <0.75 = klasyfikuj jako nowe.

### Walidacja wyjścia LLM (twarde reguły)

- `confidence` ∈ [0,1], każda kontrybucja ∈ [0,1],
- grupy mięśniowe **muszą** istnieć w ontologii (żadnych nowych w MVP),
- wzorzec ruchu istnieje lub `unknown`,
- min. jedna kontrybucja.

### Accept: nowe ćwiczenie vs alias istniejącego

- Nowe: utwórz `Exercise` + alias (dla raw_name) + kontrybucje, oznacz propozycję `accepted`.
- Alias istniejącego: utwórz tylko `ExerciseAlias`, bez nowego ćwiczenia.

## 🔧 Wzorce

### Schemat draftu (wg `schemas/exercise_classification.schema.json`)

```python
class MuscleContribution(BaseModel):
    muscle_group: str
    contribution: float = Field(ge=0, le=1)

class ExerciseClassificationDraft(BaseModel):
    raw_name: str
    proposed_canonical_name: str
    proposed_movement_pattern: str
    proposed_equipment_type: str | None = None
    muscle_contributions: list[MuscleContribution] = Field(min_length=1)
    metadata: dict
    confidence: float = Field(ge=0, le=1)
    needs_user_confirmation: bool
    reasoning_summary: str
```

### Walidacja względem ontologii

```python
def validate_against_ontology(draft, allowed_muscles, allowed_patterns):
    for c in draft.muscle_contributions:
        if c.muscle_group not in allowed_muscles:
            raise InvalidClassificationError(...)
    if draft.proposed_movement_pattern not in allowed_patterns | {"unknown"}:
        raise InvalidClassificationError(...)
```

## ✍️ Zadania

1. Dodaj model + migrację `exercise_classification_proposals` (jeśli nie w slice 2), z indeksami z `docs/03`.
2. Zaimplementuj normalizację i fuzzy matching (np. `rapidfuzz`) z progami z `docs/08`.
3. Rozszerz `FakeLLMClient.classify_exercise` o deterministyczny wynik dla `Landmine Lateral Raise` (użyj przykładu z `docs/08`).
4. Zaimplementuj `ExerciseClassificationService`: pipeline + walidacja względem ontologii + zapis propozycji `pending`.
5. Dodaj endpointy: `POST /exercises/classify`, `GET /exercises/classification-proposals?status=`, `PATCH .../{id}`, `POST .../{id}/accept`, `POST .../{id}/reject`.
6. Zaimplementuj logikę `accept` (nowe ćwiczenie vs alias) w transakcji.
7. Testy: poprawna propozycja → accept tworzy ćwiczenie; accept jako alias; odrzucenie złej grupy mięśniowej; niska pewność zostaje `pending`; reject nie zmienia katalogu.

## ✅ Definition of Done

- `Landmine laterlal barbel raise` tworzy propozycję `pending` z sensownymi kontrybucjami i confidence.
- Accept nowego ćwiczenia dodaje `Exercise` + alias + kontrybucje i to ćwiczenie **liczy się** potem w wolumenie.
- Wyjście z nieistniejącą grupą mięśniową jest odrzucane.
- Reject zostawia katalog bez zmian; propozycja ma status `rejected`.
- Testy z listy przechodzą.

## ⚠️ Pułapki

- Ciche tworzenie ćwiczeń z parsera/logu — zabronione. Zawsze przez propozycję + potwierdzenie.
- Brak walidacji względem ontologii — LLM „wymyśli" grupę mięśniową i zatruje wolumen.
- Accept poza transakcją — połowiczny stan (ćwiczenie bez kontrybucji).
- Zbyt agresywny fuzzy (za niski próg) — błędne auto-aliasy. Trzymaj progi z `docs/08`.

## 📎 Specyfikacja

- `docs/08_exercise_classifier.md`, `schemas/exercise_classification.schema.json`, `prompts/exercise_classifier.md`, `docs/04_api_contracts.md`, `docs/18_adrs.md` (ADR 004)
