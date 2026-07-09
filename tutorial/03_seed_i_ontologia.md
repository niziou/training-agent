# 03 — Seed i ontologia treningowa (slice 2, część 2)

## 🎯 Cel

- Masz skrypt seedujący, który tworzy: domyślnego użytkownika, wzorce ruchu, grupy mięśniowe, zakresy docelowe (target ranges) oraz minimalny katalog ćwiczeń z aliasami i kontrybucjami.
- Rozumiesz, dlaczego seedujemy tylko fundament ontologii, a nie „wszystkie ćwiczenia świata".

## 🧠 Koncepcje

### Ontologia = jak system rozumie ćwiczenia

Ćwiczenie to nie tylko nazwa. To: wzorzec ruchu, zestaw mięśni z kontrybucjami, typ sprzętu, atrybuty obciążenia (grip, kręgosłup), poziom trudności. Ta wiedza sprawia, że system potrafi liczyć wolumen i planować.

### Seedujemy tylko bazę, resztę dokłada klasyfikator

Hardkodowana lista nigdy nie będzie kompletna. Dlatego seed zawiera tylko:
- wzorce ruchu (z `docs/07`),
- grupy mięśniowe (z `docs/07`),
- zakresy docelowe tygodniowe (z `docs/09`),
- kilka ćwiczeń faktycznie używanych na treningu + typowe aliasy (PL/EN).

Nieznane ćwiczenia obsłuży później workflow klasyfikacji (rozdział 07).

### Decyzja do podjęcia: gdzie trzymać target ranges

Specyfikacja mówi o zakresach docelowych (`chest: 8-16`, itd.), ale `docs/03` **nie definiuje tabeli** na nie. Masz trzy opcje — wybierz świadomie i zanotuj:
1. osobna tabela `muscle_group_targets` (rekomendacja: czysto, konfigurowalne przez usera w przyszłości),
2. kolumny `target_min`/`target_max` na `muscle_groups`,
3. słownik w kodzie/konfiguracji (najszybsze na MVP).

Kurs rekomenduje **opcję 1 lub 2** — silnik wolumenu (rozdział 05) i tak potrzebuje tych wartości z bazy, żeby liczyć status low/ok/high.

### Idempotentność

Seed powinno dać się uruchomić wielokrotnie bez duplikatów. Wzorzec: „pobierz albo utwórz" (`get_or_create`) po naturalnym kluczu (np. `name`, `canonical_name`, `normalized_alias`).

## 🔧 Wzorce

### `get_or_create`

```python
def get_or_create(db, model, defaults=None, **lookup):
    obj = db.query(model).filter_by(**lookup).one_or_none()
    if obj:
        return obj
    obj = model(**lookup, **(defaults or {}))
    db.add(obj)
    db.flush()
    return obj
```

### Przykładowa kontrybucja (Back Squat)

```
quadriceps 1.0, glutes 0.8, adductors 0.5, spinal_erectors 0.3
```

Skala: 1.0 = główny cel, 0.7–0.9 silny drugorzędny, 0.4–0.6 znaczący, 0.2–0.3 słaby/stabilizator, 0.0 bez istotnego wolumenu.

## ✍️ Zadania

1. Zaimplementuj `app/seed.py` i podłącz do `make seed` (skrypt CLI lub komenda uruchamiana w kontenerze).
2. Zaseeduj wszystkie wzorce ruchu i grupy mięśniowe z `docs/07_training_ontology.md`. Ujednolić rozjazdy między `docs/02` a `docs/07` — przyjmij `docs/07` jako źródło prawdy i to zanotuj.
3. Zaimplementuj wybrane rozwiązanie na target ranges i zaseeduj zakresy z `docs/09_volume_engine.md` (uwaga: dołóż `upper_chest`, którego nie ma na liście — zdecyduj sam sensowny zakres lub oznacz jako brak targetu).
4. Zaseeduj minimalny katalog: Back Squat, Deadlift, Bench Press, Overhead Press, Row, Calf Raise (+ ich kontrybucje i aliasy: `martwy`→Deadlift, `ohp`→Overhead Press, `łydki`→Calf Raise, `przysiad`→Back Squat...).
5. Zapewnij idempotentność (`get_or_create`) i uruchom seed dwa razy — liczba wierszy się nie zmienia.

## ✅ Definition of Done

- `make seed` wypełnia bazę fundamentem ontologii + minimalnym katalogiem.
- Ponowne uruchomienie nie tworzy duplikatów.
- Każde zaseedowane ćwiczenie ma ≥1 kontrybucję i sensowne aliasy.
- Istnieje domyślny użytkownik, którego użyje API w trybie single-user.
- Zakresy docelowe są zapisane tak, że silnik wolumenu będzie mógł je odczytać.

## ⚠️ Pułapki

- Kontrybucje mylone z „sumą do 1". Nie sumują się — każdy mięsień niezależnie (bench: chest 1.0 + triceps 0.6 + anterior_delts 0.5 to OK).
- Aliasy niznormalizowane — zapisuj `normalized_alias` (lowercase, trim, bez zbędnych spacji), inaczej rozwiązywanie nazw później nie zadziała.
- Seed bez `flush()`/`commit()` — nic nie trafia do bazy.
- Zbyt ambitny katalog. Trzymaj minimum; resztę dołoży klasyfikator.

## 📎 Specyfikacja

- `docs/07_training_ontology.md`, `docs/02_domain_model.md`, `docs/09_volume_engine.md`, `docs/03_database_schema.md` (sekcja seed)
