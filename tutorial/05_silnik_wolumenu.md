# 05 — Silnik wolumenu (slice 4)

## 🎯 Cel

- Masz `VolumeService` liczący tygodniowy wolumen efektywnych serii per grupa mięśniowa.
- Działa `GET /analytics/weekly-volume` ze statusami low/ok/high/unknown.
- Masz komplet testów silnika (to najważniejsza deterministyczna logika w MVP).

## 🧠 Koncepcje

### Efektywne serie (effective sets)

Dla każdej **roboczej** serii (nie-rozgrzewkowej):

```
effective_sets[mięsień] += 1.0 * kontrybucja_ćwiczenia[mięsień]
```

Przykład — Back Squat, 3 serie robocze, kontrybucje quadriceps 1.0 / glutes 0.8 / adductors 0.5 / spinal_erectors 0.3:

```
quadriceps     += 3.0
glutes         += 2.4
adductors      += 1.5
spinal_erectors+= 0.9
```

### Rozgrzewki się nie liczą

Seria jest rozgrzewkowa, gdy `is_warmup = true`. W MVP nie zgaduj agresywnie — licz tylko jawne flagi.

### Status względem zakresów

```
effective_sets < target_min           → low
target_min <= effective_sets <= max    → ok
effective_sets > target_max            → high
brak zdefiniowanego targetu            → unknown
```

### Dlaczego to musi być deterministyczne (nie LLM)

ADR 005: użytkownik potrzebuje przewidywalnych, testowalnych liczb na dashboardzie. LLM się do tego nie nadaje. Ten serwis to czysty Python, w pełni pokryty testami.

## 🔧 Wzorce

### Kształt zwracany przez serwis

```json
{
  "period": {"start": "2026-06-29", "end": "2026-07-05"},
  "volume": [
    {"muscle_group": "quadriceps", "effective_sets": 6.0,
     "target_min": 8, "target_max": 16, "status": "low"}
  ]
}
```

### Szkielet obliczeń

```python
class VolumeService:
    def calculate_weekly_volume(self, user_id, start_date, end_date) -> VolumeReport:
        # 1. pobierz serie robocze w zakresie dat (join workouts→exercises→sets)
        #    filtruj is_warmup == False i performed_at w [start, end]
        # 2. dla każdej serii dodaj kontrybucje do słownika effective[mg]
        # 3. dla każdej grupy porównaj z target_min/target_max → status
        # 4. zwróć okres + listę pozycji
        ...
```

Uwaga na zakres dat: domyślnie bieżący tydzień kalendarzowy. Uważaj na strefy czasowe i granice (inclusive/exclusive) — ustal jedną konwencję i testuj ją.

## ✍️ Zadania

1. Zaimplementuj `VolumeService.calculate_weekly_volume(...)` czytający kontrybucje i zakresy z bazy.
2. Dodaj endpoint `GET /analytics/weekly-volume` z parametrami `start_date`, `end_date` (domyślnie bieżący tydzień).
3. Napisz testy pokrywające przypadki z `docs/09`:
   - rozgrzewki wykluczone,
   - wiele ćwiczeń sumuje się poprawnie,
   - kontrybucje mnożą się poprawnie (Back Squat 3 serie),
   - Bench Press liczy chest/triceps/anterior_delts,
   - nieznany target → `unknown`,
   - filtr dat działa,
   - usunięty trening przestaje się liczyć.
4. (Opcjonalnie) przygotuj strukturę pod widoki łączone (back = lats+upper_back), ale **przechowuj i licz granularnie**.

## ✅ Definition of Done

- `GET /analytics/weekly-volume` zwraca listę grup z `effective_sets`, `target_min/max`, `status`.
- Wszystkie testy z listy powyżej przechodzą.
- Zmiana daty treningu poza zakres = znika z wyniku; usunięcie treningu = znika z wyniku.
- Rozgrzewki nie wpływają na `effective_sets`.

## ⚠️ Pułapki

- Liczenie rozgrzewek — najczęstszy błąd. Filtruj `is_warmup` na poziomie zapytania.
- Zaokrąglenia `float`. Kontrybucje trzymaj jako `Numeric`/`Decimal`; do prezentacji zaokrąglaj świadomie.
- Granice tygodnia i strefy czasowe — off-by-one na `end_date`. Napisz test dokładnie na granicy.
- Pobieranie wszystkiego do Pythona i liczenie w pętli jest OK na MVP, ale filtruj daty i warm-upy już w zapytaniu.

## 📎 Specyfikacja

- `docs/09_volume_engine.md`, `docs/18_adrs.md` (ADR 005), `docs/13_testing_strategy.md`
