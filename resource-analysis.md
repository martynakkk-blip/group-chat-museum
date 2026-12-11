# Resource Analysis: Group Chat Museum

**Kontekst:** orientacyjna estymacja demonstratora na zajęcia. Nie znamy składu zespołu, doświadczenia ani terminu; poniższe wartości są roboczym zakresem, a nie obietnicą.

## Założenia estymacji

- 1–2 osoby znające podstawy React/web development.
- Główny zakres: dwa lekkie pokoje 3D point-and-click, przykładowe eksponaty i fallback 2D.
- Fikcyjne dane i lokalny seed/JSON; bez realnego auth, uploadów, Stripe i produkcyjnego hostingu.
- Wykorzystanie prostych własnych low-poly modeli; bez zatrudnionego grafika.

## Szacunek prac

| Obszar | Szacunek (osobo-dni) | Uwagi |
|---|---:|---|
| Doprecyzowanie przepływów i modelu danych | 1–2 | Pokoje, eksponaty, autor, kontekst, hotspoty |
| UI webowe: landing, lista, formularze demonstracyjne | 2–4 | Responsywny HTML, stan lokalny/seed |
| Scena 3D, 2 pokoje, kamera i przejścia point-and-click | 3–6 | Największa niewiadoma; ograniczyć liczbę modeli |
| Hotspoty i panele eksponatów | 2–3 | Treść poza canvasem w HTML |
| Widok 2D, obsługa dotyku/klawiatury i fallback | 2–3 | Część dostępności i odporności na brak WebGL |
| Wizualne dopracowanie, dokumentacja, przygotowanie prezentacji | 2–3 | Własne fikcyjne treści |
| **Suma bazowa** | **12–21** | Zależnie od znajomości R3F i gotowości assetów |
| **Bufor 25%** | **3–6** | Integracja sceny, błędy rendererów, poprawki layoutu |
| **Łącznie** | **15–27 osobo-dni** | Orientacyjny przedział dla zakresu powyżej |

Jeśli wymagane będą prawdziwe konta, zaproszenia, uploady, prywatne przechowywanie i role, należy dodać osobny etap oraz estymację. To zwiększa pracę i odpowiedzialność za bezpieczeństwo; nie jest automatycznie częścią demonstratora.

## Koszty i integracje

- **Wersja prezentacyjna:** bez płatnych integracji; używać sample data i lokalnych/bezpłatnych assetów zgodnie z licencją.
- **Wersja wieloużytkownikowa:** Supabase Auth/Postgres/Storage oraz hosting; koszty zależą od limitów darmowych i rozmiaru mediów, sprawdzić przed wdrożeniem.
- **Płatności:** Stripe nie jest potrzebny, bo subskrypcja jest koncepcyjna, nie implementowana.
- **Media:** duże filmy są głównym możliwym kosztem storage/transfer; w demonstratorze używać krótkich, lekkich przykładów.

## Plan etapów dla zespołu studenckiego

1. **Etap 1 — treść i nawigacja:** seed data, widok 2D i schemat pokojów.
2. **Etap 2 — scenka:** jeden pokój point-and-click i hotspoty; dopiero potem drugi pokój.
3. **Etap 3 — pełen przepływ:** panel eksponatu, widok fallback, responsywność.
4. **Etap 4 — prezentacja:** przykładowe muzeum z fikcyjnym lore, instrukcja i krótki demo walkthrough.

Jeżeli termin jest krótki, zmniejszyć liczbę pokojów/eksponatów, nie usuwać widoku 2D ani dostępnych opisów.

## Ryzyka zasobów

- Nieznajomość 3D może zwiększyć pracę sceny bardziej niż sam interfejs.
- Tworzenie własnych modeli/tekstur może zająć więcej czasu niż zakładano.
- Prawdziwy backend i media mogą odciągnąć czas od głównego efektu.
- Należy sprawdzić licencje modeli, fontów, zdjęć i dźwięków użytych w prezentacji.
