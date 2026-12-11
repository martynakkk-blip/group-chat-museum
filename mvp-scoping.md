# MVP Scope: Group Chat Museum

**Kontekst:** projekt edukacyjny. Celem jest pokazanie kompletnego przepływu produktu, nie walidacja sprzedaży. Nie implementujemy w tym zakresie prawdziwego billing-u.

## Cel MVP

Pokazać, że grupa może zebrać wspomnienia z kontekstem, umieścić je w tematycznych pokojach i zwiedzić je w przeglądarce w formie prostego muzeum 3D point-and-click.

## Core loop

1. Kurator otwiera przykładowe muzeum lub zakłada nowe.
2. Dodaje pokój z tytułem i motywem.
3. Dodaje eksponat: cytat, zdjęcie lub krótki film oraz opis kontekstu.
4. Udostępnia prywatny link członkom grupy.
5. Członek otwiera muzeum, przechodzi point-and-click do pokoju i klika eksponat.
6. Eksponat wyświetla się w panelu z podpisem, datą i autorem.

## Must-have dla projektu

- Strona startowa z jasnym opisem i demonstracyjnym muzeum.
- Widok listy muzeów / otwarcie muzeum demonstracyjnego.
- Utworzenie i edycja pokoju/wystawy.
- Dodanie eksponatu: tekst/cytat i zdjęcie; wideo może być reprezentowane przez miniaturę i link w demonstratorze.
- Stylizowana scena 3D z ustalonymi punktami widzenia, przejściami między 2–3 pokojami oraz hotspotami.
- Kliknięcie obiektu otwiera dostępny panel HTML z pełną treścią.
- Prosty widok 2D/lista jako alternatywa dla sceny 3D.
- Przykładowe, fikcyjne materiały; nie używać prywatnych zdjęć ani prawdziwych rozmów.

## Później / opcjonalnie

- Prawdziwe logowanie i grupowe uprawnienia.
- Upload i trwałe przechowywanie zdjęć/filmów.
- Zaproszenia e-mailowe, komentarze i reakcje.
- Integracja z Discordem: komenda kontekstowa **Dodaj do muzeum** dla świadomie wybranej wiadomości lub załącznika.
- Motywy/skin-y, niestandardowy adres, roczne podsumowanie.
- Abonament i płatności.

## Poza zakresem

- Automatyczne pobieranie historii lub skrobanie rozmów z WhatsApp/Discord/Messenger.
- Własny przycisk najechania kursorem w interfejsie Discorda; przyszła integracja korzystałaby z natywnego menu kontekstowego.
- Swobodne chodzenie awatarem, fizyka, kolizje i multiplayer w czasie rzeczywistym.
- VR/WebXR, wirtualne headsety i zaawansowane animacje.
- Publiczna wyszukiwarka muzeów i profile społeczne.
- Produkcyjna obsługa płatności, SLA, zaawansowana moderacja.

## Warianty realizacji przestrzeni

| Wariant | Zakres | Decyzja |
|---|---|---|
| 2D galeria | Pokoje jako strony/siatki eksponatów | Fallback i tryb dostępności |
| 3D point-and-click | Ustalona kamera, hotspoty, drzwi/strzałki i płynne przejścia między pokojami | **Wybrany wariant dla głównej demonstracji** |
| Free-roam 3D | Ciągłe sterowanie klawiaturą/touch, awatar, kolizje i pełna geometria | Poza zakresem projektu |

## Kryteria ukończenia

- Demo ma co najmniej 2 pokoje i 6 przykładowych eksponatów.
- Kliknięcie drzwi/hotspotu zmienia pokój; kliknięcie eksponatu otwiera panel z opisem.
- Każdy eksponat jest dostępny z widoku 2D nawet bez WebGL.
- Na urządzeniu dotykowym nawigacja działa przyciskami, nie tylko hoverem/klawiaturą.
- Projekt nie publikuje zawartości prywatnej i nie prosi o dostęp do kont komunikatorów.

Kryteria są kryteriami demonstratora na zajęcia, a nie metrykami rynkowymi.
