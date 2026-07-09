# 11 — Wejście głosowe (slice 10)

## 🎯 Cel

- Masz `SpeechToTextClient` + `FakeSpeechToTextClient` (transkrypcja oddzielona od parsowania).
- Masz modele/tabele: `voice_input_sessions`, `transcript_segments`, `transcript_corrections`.
- Działa pełny cykl: utwórz sesję → upload audio → transkrypcja → edycja transkryptu → parse → zapis.
- Masz stronę `/ui/voice-log` i testy cyklu życia sesji + normalizacji polskich liczebników.

## 🧠 Koncepcje

### Głos to input pierwszej kategorii

Po treningu najłatwiej „opowiedzieć" sesję. Głos nie jest gadżetem — to prawdopodobnie najwygodniejszy sposób logowania. Ale audio i transkrypt to **artefakty wejściowe**, nie źródło prawdy. Prawdą pozostaje zapisany trening.

### DWA oddzielne kroki (najważniejsza zasada tego rozdziału)

```
audio → [SpeechToText] → transkrypt → [Normalizacja] → [WorkoutParser] → szkic → review → zapis
```

Nie łącz transkrypcji z parsowaniem w jeden „czarny box". Dzięki rozdzieleniu:
- zła transkrypcja → popraw transkrypt,
- dobry transkrypt, zły szkic → popraw parser/prompt.

Parsowanie transkryptu **reużywa** `WorkoutParserService` z rozdziału 06 — nie piszesz go od nowa.

### Lifecycle sesji

`created → audio_uploaded → transcribed → transcript_edited → parsed → saved` (+ `failed`, `abandoned`). Reguły: oryginalny transkrypt **nigdy** nadpisywany; do parsowania bierz `edited_transcript` jeśli jest, inaczej `original_transcript`; audio kasowalne po transkrypcji wg retencji, transkrypt zostaje.

### MVP = batch, nie streaming

Nagraj/prześlij → przetranskrybuj → pokaż → popraw → sparsuj → zapisz. Streaming, komendy głosowe („undo last set"), hands-free to V2/V3.

### Specyfika PL/EN

Transkrypt to polska mowa z angielskimi nazwami ćwiczeń. Normalizuj polskie liczebniki i składnię siłowni:

```
osiemdziesiąt na pięć        → 80 x 5
trzy serie po pięć           → 3 x 5
siedemdziesiąt dwa i pół     → 72.5
RPE osiem                    → rpe: 8
zapas dwa                    → rir: 2
sto dziesięć na pięć         → 110 x 5
```

### Korekty i niejednoznaczności

- „ławka 70 na pięć, nie, 72.5 na pięć" → weź 72.5 x 5 **i dodaj warning** „potwierdź korektę".
- „potem chyba stówka" → nie rozwiązuj po cichu; `null` + `warning`/`needs_confirmation`.
- „trzy serie ławki" bez ciężaru → utwórz ćwiczenie z pustymi polami serii + warning.
- nieznane ćwiczenie (np. landmine lateral raise) → propozycja klasyfikacji (rozdział 07), nie ciche tworzenie.

## 🔧 Wzorce

### Interfejs STT

```python
class SpeechToTextClient(Protocol):
    async def transcribe(self, audio_path: str, *,
                         language_hint: str | None = None,
                         prompt_hint: str | None = None) -> VoiceTranscript: ...

class VoiceTranscript(BaseModel):
    text: str
    language: str | None = None
    confidence: float | None = None
    segments: list[TranscriptSegmentDraft] = []
    provider: str | None = None
    model: str | None = None
    warnings: list[str] = []
```

### FakeSpeechToTextClient

Zwraca deterministyczne transkrypty-fixture'y dla znanych „plików" (np. przykłady z `docs/17` / `docs/19`). Nie tworzy treningów.

### TranscriptNormalizationService

```python
class TranscriptNormalizationService:
    def normalize(self, text: str) -> str:
        # liczebniki PL → cyfry, "na" → "x", "serie po" → "x", RPE/zapas → rpe/rir
        # ZACHOWAJ oryginał; NIGDY nie wymyślaj serii ani ćwiczeń
        ...
```

### Wynik parse (wg `schemas/voice_transcript_parse.schema.json`)

```json
{
  "voice_input_session_id": "uuid",
  "status": "parsed",
  "transcript_used": "edited_transcript",
  "normalized_transcript": "...",
  "parsed_workout": { "...": "jak w /workouts/parse" },
  "warnings": [],
  "ambiguities": [{"fragment": "chyba stówka", "message": "...", "severity": "high"}]
}
```

## ✍️ Zadania

1. Dodaj modele + migrację 3 tabel głosowych z `docs/03` (voice tables) i pola konfiguracji z `.env` (`STT_PROVIDER`, `VOICE_AUDIO_RETENTION_MODE`, `VOICE_MAX_AUDIO_SIZE_MB`, `VOICE_ALLOWED_MIME_TYPES`).
2. Zdefiniuj `SpeechToTextClient` + `VoiceTranscript` i zaimplementuj `FakeSpeechToTextClient`.
3. Zaimplementuj `TranscriptNormalizationService` (liczebniki PL, składnia siłowni). Oryginał zostaje nienaruszony.
4. Zaimplementuj `VoiceInputService` sterujący cyklem życia sesji i wołający STT → normalizację → `WorkoutParserService`.
5. Dodaj endpointy z `docs/19`: `POST /voice/sessions`, `POST .../{id}/audio`, `POST .../{id}/transcribe`, `POST /voice/transcribe` (convenience), `PATCH .../{id}/transcript`, `POST .../{id}/parse`, `POST .../{id}/save-workout`, `GET .../{id}`, `GET /voice/sessions`.
6. Walidacja uploadu: rozmiar (`VOICE_MAX_AUDIO_SIZE_MB`), MIME (`VOICE_ALLOWED_MIME_TYPES`). Retencja audio wg trybu.
7. Dodaj stronę `/ui/voice-log` z wyraźnym podziałem: transkrypt → sparsowany trening → zapis.
8. Testy: cały lifecycle sesji; transkrypcja Fake; edycja transkryptu zachowuje oryginał; normalizacja liczebników PL; obsługa korekt; niejednoznaczności → warning/ambiguity; zapis sparsowanego treningu głosowego.

## ✅ Definition of Done

- Pełny przepływ działa end-to-end na FakeSpeechToTextClient: sesja → (fake) audio → transkrypt → edycja → parse → zapis treningu.
- Oryginalny transkrypt nigdy nie jest nadpisywany; parse używa `edited_transcript` gdy istnieje.
- Polskie liczebniki i składnia („osiemdziesiąt na pięć") są poprawnie normalizowane.
- Korekta („nie, 72.5") daje właściwą wartość **i** warning; „chyba stówka" daje niejednoznaczność.
- Nic nie zapisuje się bez potwierdzenia; nieznane ćwiczenia idą do propozycji.
- Testy cyklu życia i normalizacji przechodzą.

## ⚠️ Pułapki

- Zlanie transkrypcji i parsowania w jedno — traci się debugowalność (główny błąd).
- Nadpisanie oryginalnego transkryptu edycją — trać danych do audytu/re-parsowania.
- Normalizator „naprawiający" zbyt dużo (zgadujący ciężary) — ma normalizować, nie wymyślać.
- Auto-zapis po transkrypcji/parsowaniu — złamana zasada human-in-the-loop.
- Brak limitów uploadu (rozmiar/MIME) — ryzyko i śmieci.
- Pisanie parsera od nowa zamiast reużycia `WorkoutParserService`.

## 📎 Specyfikacja

- `docs/19_voice_input.md`, `schemas/voice_transcript_parse.schema.json`, `prompts/voice_workout_parser.md`, `prompts/speech_to_text_hint.md`, `docs/03_database_schema.md` (voice tables), `docs/11_llm_contracts.md` (STT contract), `docs/17_examples.md`

---

## 🏁 Gratulacje

Po tym rozdziale masz kompletny system z MVP: log treningowy, deterministyczny wolumen, parsowanie tekstu i głosu, klasyfikację nieznanych ćwiczeń, coacha i UI — z LLM trzymanym ściśle w roli interpretera. Dalej możesz iść w roadmapę: rolling windows, progresja per lift, pgvector na notatki, integracje (Garmin), agent tool-calling/LangGraph — patrz `docs/15_roadmap.md`.
