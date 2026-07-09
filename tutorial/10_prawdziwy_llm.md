# 10 — Prawdziwy LLM i retry/repair (slice 9)

## 🎯 Cel

- Masz `OpenAICompatibleLLMClient` za tym samym interfejsem `LLMClient`.
- Masz prompty (parser, classifier, coach) zgodne z `prompts/`.
- Masz pipeline walidacja → retry/repair → błąd.
- Przełączanie Fake/real działa przez konfigurację, bez zmian w reszcie kodu.

## 🧠 Koncepcje

### Ten sam interfejs, inna implementacja

Cała aplikacja zależy od `LLMClient`. Dokładasz drugą implementację — reszta kodu się nie zmienia. To wypłata za dyscyplinę z rozdziału 06.

### Polityka JSON-only

Dla parsowania i klasyfikacji: model zwraca **tylko JSON**, bez Markdown i komentarzy, `null` gdy nie wie, nie zmyśla dat. Temperatura: parsowanie 0–0.2, klasyfikacja 0.1–0.3, sugestia 0.2–0.5.

### Retry/repair

```
1. wywołaj model
2. sparsuj JSON
3. waliduj Pydantic
4. jeśli niepoprawne → jeden „repair prompt" (dołóż komunikat błędu)
5. jeśli nadal niepoprawne → zwróć błąd walidacji
```

Surowe wyjście trzymaj tylko w logach debug, nigdy jako prawdę.

### Higiena promptów

Prompt zawiera: rolę, zadanie, streszczenie schematu, ograniczenia, przykłady, wejście użytkownika. Unika: proszenia o ukryte rozumowanie, tworzenia rekordów w bazie, wymyślania faktów.

### Bezpieczeństwo/awarie

- Brak klucza/dostawcy → fallback na FakeLLMClient lub czysty błąd; CRUD i analityka działają dalej.
- Nieprawidłowy JSON → repair raz, potem błąd.
- Opcjonalny audyt w `llm_interactions` (bez sekretów).

## 🔧 Wzorce

### Szkielet klienta

```python
class OpenAICompatibleLLMClient:
    def __init__(self, api_key, model, base_url=None): ...

    async def parse_workout(self, raw_text: str) -> ParsedWorkout:
        raw = await self._call(system=PARSER_PROMPT, user=raw_text, temperature=0.1)
        return self._validate_or_repair(raw, ParsedWorkout, PARSER_PROMPT, raw_text)

    async def _validate_or_repair(self, raw, schema, prompt, user_input):
        try:
            return schema.model_validate_json(raw)
        except ValidationError as e:
            repaired = await self._call(system=prompt + repair_hint(e), user=user_input, temperature=0)
            return schema.model_validate_json(repaired)  # jeśli znów błąd → propaguj
```

### Wybór klienta

```python
def get_llm_client(settings = Depends(get_settings)) -> LLMClient:
    if settings.use_fake_llm or not settings.openai_api_key:
        return FakeLLMClient()
    return OpenAICompatibleLLMClient(settings.openai_api_key, settings.openai_model, settings.openai_base_url)
```

## ✍️ Zadania

1. Zaimplementuj `OpenAICompatibleLLMClient` dla wszystkich trzech metod interfejsu, czytając config z env (`OPENAI_API_KEY`, `OPENAI_MODEL`, `OPENAI_BASE_URL`).
2. Przenieś prompty z `prompts/` do kodu (lub ładuj z plików) i dołóż streszczenia schematów.
3. Zaimplementuj `_validate_or_repair` z jednym retry.
4. Ustal politykę wyboru klienta: `USE_FAKE_LLM` nadrzędne, pusty klucz jako fallback — i to udokumentuj (rozjazd między `.env` a `docs/14`).
5. (Opcjonalnie) dodaj tabelę `llm_interactions` i loguj typ/model/status walidacji/błąd — bez sekretów.
6. Testy: repair naprawia lekko zepsuty JSON; twardy błąd po drugiej porażce; przełączanie Fake/real wg configu.

## ✅ Definition of Done

- Z ustawionym kluczem `POST /workouts/parse` i `POST /coach/suggest-workout` działają na prawdziwym modelu i przechodzą walidację.
- Bez klucza aplikacja nadal działa na FakeLLMClient.
- Zepsute wyjście jest naprawiane raz; przy powtórnym błędzie zwracany jest czysty błąd walidacji.
- Żadna ścieżka nie pozwala LLM zapisać do bazy.

## ⚠️ Pułapki

- Wyciek klucza do repo/logów. Trzymaj w env, nie commituj `.env`.
- Nieskończony retry. Dokładnie jeden repair.
- Traktowanie surowego wyjścia LLM jako prawdy. Zawsze przez schemat.
- Rozbieżne przełączniki (`USE_FAKE_LLM` vs pusty klucz vs `STT_PROVIDER`) — ustal jasny priorytet.

## 📎 Specyfikacja

- `docs/11_llm_contracts.md`, `prompts/*.md`, `docs/01_architecture.md` (Failure handling), `docs/14_deployment.md`, `docs/18_adrs.md` (ADR 006)
