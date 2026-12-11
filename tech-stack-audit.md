# Tech Stack Audit: Group Chat Museum

**Cel:** webowa demonstracja prywatnego muzeum grupy znajomych z nawigacją point-and-click. To rekomendacja dla projektu, nie implementacja ani gwarancja produkcyjnego bezpieczeństwa.

## Wybór interakcji 3D

| Podejście | Możliwe? | Złożoność | Ocena dla projektu |
|---|---|---|---|
| Statyczna galeria 2D | Tak | Niska | Najprostszy fallback i dostępność; nie pokazuje motywu zwiedzania. |
| Point-and-click w 3D | Tak | Średnia | **Rekomendowane:** 3D scena z ustalonymi punktami kamery, klikanymi drzwiami i eksponatami. Daje efekt muzeum bez pełnej symulacji chodzenia. |
| Swobodne chodzenie 3D | Tak | Wysoka | Wymaga ciągłego sterowania, kolizji, geometrii, kamery i większej optymalizacji; nie jest potrzebne, by opowiedzieć wspólną historię. |
| VR/WebXR | Technicznie możliwe | Bardzo wysoka | Poza zakresem: wymaga osobnego UX, urządzeń i testów; nie zwiększa podstawowej wartości dla projektu. |

### Co znaczy point-and-click

Każdy pokój ma 1–3 ustalone miejsca widoku. Użytkownik wybiera drzwi, strzałkę lub pokój z mapy; kamera płynnie przechodzi do kolejnego punktu. Eksponat jest hotspotem. Po kliknięciu jego tekst/media otwierają się w zwykłym panelu HTML nad lub obok sceny 3D.

To nadal jest interaktywne muzeum 3D — po prostu bez swobodnego sterowania awatarem. Na telefonie punkty wybiera się przyciskami dotykowymi. Obok sceny zawsze istnieje lista pokoi/eksponatów.

## Proponowany stack

| Warstwa | Rekomendacja | Uzasadnienie |
|---|---|---|
| Aplikacja webowa | Next.js + React + TypeScript | Jeden projekt dla routingu, stron i interfejsu; TypeScript pomaga utrzymać model eksponatów i pokoi. |
| Interfejs | CSS/Tailwind lub komponenty znane zespołowi | Szybkie panele, formularze i responsywność. Nie dodawać biblioteki UI bez potrzeby. |
| Scena 3D | Three.js przez React Three Fiber | React Three Fiber jest rendererem React dla Three.js; hotspoty i stan sceny można łączyć z interfejsem React. Używać stabilnej wersji zgodnej z wybraną wersją React, nie alpha. |
| Modele | Proste low-poly obiekty własne w Blenderze; eksport GLB/glTF | Mała liczba modeli, przewidywalne ładowanie i łatwa zmiana sceny. |
| Dane w demonstratorze | JSON/seed data i fikcyjne media | Najmniejsza złożoność dla pracy klasowej; bez zbierania prywatnych zdjęć. |
| Backend — tylko jeśli wymagane | Supabase Auth + PostgreSQL + Storage z prywatnymi bucketami i RLS | Pozwala obsłużyć konta, grupy i media; wymaga poprawnych polityk dostępu i dodatkowego czasu. |
| Hosting — jeśli potrzebny | Vercel dla aplikacji; storage poza repozytorium | Oddziela kod od ciężkich plików. Nie commitować prywatnych mediów ani sekretów. |

Nie trzeba używać WebGPU, silnika gier, Unity, awatarów ani mikroserwisów. Standardowe WebGL umożliwia renderowanie interaktywnej grafiki 3D w przeglądarce, ale faktyczna wydajność zależy od urządzenia i dostępności akceleracji. Wymagany jest fallback 2D.

## Architektura treści i sceny

- Dane produktu (muzeum, pokój, eksponat, dostęp) są niezależne od geometrii.
- Scena 3D mapuje `roomId` na model pokoju i `artifactId` na hotspot.
- Kliknięcie obiektu wywołuje zwykły komponent React z pełnym tekstem, obrazem, opisem i kontrolkami.
- Jeśli WebGL nie wystartuje, te same rekordy renderują się jako dostępna galeria 2D.
- Wideo nie powinno być odtwarzane jako tekstura na ścianie w MVP; otwierać je w standardowym playerze/panelu.

## Potencjalna integracja z Discordem — poza MVP

Najprostszy oficjalny przepływ to aplikacja Discord z komendą typu **MESSAGE**. Użytkownik wybiera wiadomość z menu kontekstowego (kliknięcie prawym przyciskiem lub menu wiadomości na urządzeniu dotykowym), a Discord wysyła interakcję zawierającą wskazaną wiadomość i powiązane dane/załączniki. To nie dodaje własnego przycisku hover do klienta Discorda.

- Obsłużyć wyłącznie wiadomość wskazaną przez użytkownika; nie podłączać Gateway do pasywnego czytania kanałów ani pobierania historii.
- Przed zapisem pokazać podgląd i pozwolić wybrać muzeum/pokój; sprawdzić po stronie serwera, czy wywołujący ma prawo dodawać eksponaty do tego muzeum.
- Zachować autora, datę i informację o źródle. Załącznik kopiować do prywatnego storage muzeum dopiero po potwierdzeniu; nie traktować URL-a z Discorda jako trwałego archiwum.
- Uzgodnić w grupie zasady dodawania cudzych wiadomości, widoczność i możliwość usunięcia eksponatu.
- Discord wspiera instalację aplikacji w serwerze lub na koncie użytkownika. Instalacja serwerowa udostępnia aplikację członkom serwera, ale wymaga autoryzacji przez osobę z odpowiednimi uprawnieniami; instalacja użytkownika jest widoczna tylko dla instalującej osoby. Wybór zależy od tego, czy każdy członek ma móc korzystać z komendy.
- Łączenie kont Discord i muzeum przez OAuth2 wdrażać tylko wtedy, gdy jest potrzebne; żądać minimalnych uprawnień. Przed implementacją sprawdzić aktualne zasady Discorda, dostępność pól w interakcji i obsługę załączników dla wybranego typu instalacji.

Ta integracja jest rozszerzeniem produktu, nie częścią demonstratora klasowego. Do jego prezentacji wystarczą fikcyjne eksponaty dodawane przez formularz.

## Ocena wariantów

Punktacja 1–10; TTI/OB/CS/DF z perspektywy niewielkiego zespołu webowego, familiarity zależy od wiedzy zespołu.

| Wariant | TTI | OB | CS | DF | Średnia | Decyzja |
|---|---:|---:|---:|---:|---:|---|
| Galeria 2D | 9 | 9 | 9 | 8 | 8.75 | Fallback i szybki punkt startowy |
| Point-and-click 3D w React Three Fiber | 6 | 7 | 7 | 5 | 6.25 | Dodać jako główną część prezentacji po działającej galerii 2D |
| Free-roam 3D + awatar | 3 | 4 | 5 | 3 | 3.75 | Odrzucić z zakresu |

## Ryzyka techniczne i ograniczenia

- Duże modele/tekstury wydłużą ładowanie; używać małej sceny, lekkich materiałów, kompresji i ładowania na żądanie.
- Wrażliwe funkcje nie mogą zależeć od hovera; klikalne elementy muszą mieć etykiety, fokus klawiatury i obsługę dotyku.
- Canvas 3D nie zastępuje semantycznego HTML — tekst, formularze i media powinny pozostać dostępne poza nim.
- Utrata WebGL nie może oznaczać utraty dostępu do eksponatów; zapewnić widok 2D.
- Przy prawdziwych mediach potrzebne są prywatne uprawnienia, ograniczenia typu/rozmiaru pliku, signed URLs, usuwanie i kopie zapasowe.
- Na potrzeby prezentacji używać fikcyjnych materiałów, żeby nie przechowywać prywatnych zdjęć, cytatów z czatów ani filmów znajomych.

## Źródła techniczne

- [React Three Fiber — Introduction](https://r3f.docs.pmnd.rs/getting-started/introduction) — renderer React dla Three.js, interakcje i wymagane dopasowanie głównych wersji React/R3F.
- [MDN — WebGL API](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API) — grafika 3D/2D w zgodnej przeglądarce i zależność od sprzętu użytkownika.
- [Three.js Manual](https://threejs.org/manual/#en/creating-a-scene) — podstawy sceny, kamery i obiektów.
- [Discord — Application Commands](https://docs.discord.com/developers/interactions/application-commands#message-commands) — natywne komendy wiadomości dostępne z menu kontekstowego.
- [Discord — Receiving and Responding to Interactions](https://docs.discord.com/developers/interactions/receiving-and-responding#interaction-object-resolved-data-structure) — interakcja zawiera wskazaną wiadomość i powiązane dane.
- [Discord — Application Resource](https://docs.discord.com/developers/resources/application#installation-context) — różnice między instalacją aplikacji na serwerze i na koncie użytkownika.
