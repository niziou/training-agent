# 09 — UI MVP (Jinja2 + HTMX) (slice 8)

## 🎯 Cel

- Masz minimalny web UI na Jinja2 + HTMX korzystający z istniejącego API.
- Strony: log workout, lista treningów, tygodniowy wolumen, coach, propozycje ćwiczeń.
- UI zawsze pokazuje, co zostanie zapisane, i nigdy nie zapisuje po cichu.

## 🧠 Koncepcje

### UI jako cienka warstwa nad API

Nie duplikuj logiki w UI. Strony wołają te same serwisy/endpointy, co API. HTMX pozwala robić częściowe odświeżenia (wyślij formularz, podmień fragment strony) bez pisania frontendowego frameworka.

### Trzy wyraźne kroki tam, gdzie jest LLM

Na stronie logowania i (później) głosowej rozdziel wizualnie: (1) wejście/transkrypt, (2) podgląd sparsowanego treningu, (3) zapis. Użytkownik ma widzieć i potwierdzić, zanim cokolwiek trafi do bazy.

### Minimalizm

Nie inwestuj w design. Proste tabele > efektowne wykresy. Wykresy i dashboard to przyszłość (`docs/12`).

## 🔧 Wzorce

### Montaż szablonów w FastAPI

```python
from fastapi import Request
from fastapi.templating import Jinja2Templates

templates = Jinja2Templates(directory="app/ui/templates")

@router.get("/ui/weekly-volume")
def weekly_volume_page(request: Request, service = Depends(get_volume_service)):
    report = service.calculate_weekly_volume(...)
    return templates.TemplateResponse("weekly_volume.html", {"request": request, "report": report})
```

### HTMX — parse bez przeładowania

```html
<form hx-post="/workouts/parse" hx-target="#preview" hx-swap="innerHTML">
  <textarea name="raw_text"></textarea>
  <button type="submit">Parsuj</button>
</form>
<div id="preview"><!-- tu wpadnie podgląd sparsowanego treningu --></div>
```

Endpoint może zwrócić fragment HTML (dla HTMX) albo JSON (dla API) — rozważ osobne trasy `/ui/...` renderujące szablony.

## ✍️ Zadania

1. Skonfiguruj `Jinja2Templates` i katalog `app/ui/templates` + minimalny CSS.
2. Zbuduj strony wg `docs/12`:
   - `/ui/log-workout` — textarea, przycisk parse, podgląd, ostrzeżenia o nieznanych ćwiczeniach, zapis.
   - `/ui/workouts` — karty ostatnich treningów.
   - `/ui/weekly-volume` — tabela grup ze statusami.
   - `/ui/coach` — typ treningu + wiadomość + wynik (plan do skopiowania, warnings, explanation).
   - `/ui/exercise-proposals` — lista propozycji z akcjami accept/edit/reject.
3. Dodaj „copyable plan" na stronie coacha w formacie tekstowym z `docs/12`.
4. Zadbaj, by nieznane ćwiczenia w podglądzie oferowały akcję klasyfikacji.

## ✅ Definition of Done

- Z przeglądarki: wklejasz tekst → parse → przegląd → zapis; trening pojawia się na liście.
- Strona wolumenu pokazuje aktualne statusy.
- Strona coacha zwraca plan + warnings + explanation i pozwala go skopiować.
- Propozycje można zaakceptować/odrzucić z UI.
- Nic nie zapisuje się bez jawnego kliknięcia „zapisz".

## ⚠️ Pułapki

- Logika biznesowa wślizgująca się do szablonów/tras UI. Trzymaj ją w serwisach.
- Zapis od razu po parsowaniu — złamana zasada human-in-the-loop.
- Brak pokazania nierozwiązanych ćwiczeń — user zapisze śmieci.
- Przekombinowany frontend. MVP = tabele i formularze.

## 📎 Specyfikacja

- `docs/12_frontend_mvp.md`
