# Wybrany pomysł: Group Chat Museum

**Etap:** projekt edukacyjny / koncepcja produktu  
**Data opracowania:** 11 grudnia 2026  
**Walidacja popytu:** nie była i nie będzie prowadzona w ramach tego projektu.

## Jednozdaniowy opis

Prywatna strona internetowa, na której grupa znajomych wspólnie zamienia kultowe cytaty, zdjęcia, filmiki i historie z grupowego czatu w kuratorowane, tematyczne wystawy, które można zwiedzać jak muzeum.

## Problem i wartość — hipoteza

Wspólne wspomnienia grupy są rozproszone pomiędzy czatami, telefonami i albumami. Kiedy ktoś chce wrócić do konkretnego cytatu albo opowiedzieć nowej osobie historię „tej jednej dramy”, trudno znaleźć materiał i jego kontekst.

Produkt nie ma zastępować komunikatora. Ma przechowywać wybrane artefakty i kontekst w uporządkowanej, prywatnej formie.

## Propozycja wartości

> **Zamień inside jokes i wspomnienia swojej paczki w prywatne muzeum, które można wspólnie budować i później zwiedzać.**

Każdy eksponat zawiera jeden materiał (cytat, zdjęcie, krótki film), podpis, datę, autora i krótkie wyjaśnienie kontekstu. Eksponaty należą do pokojów/wystaw, np. „Wyjazd do Włoch”, „Cytaty roku”, „Legenda o zaginionym kebabie”.

## Główna decyzja dotycząca doświadczenia

Muzeum jest stylizowane na 3D, ale nawigacja będzie **punkt-and-click**:

- poruszanie się między pokojami za pomocą drzwi, strzałek lub mapy;
- kamera przechodzi do ustalonego punktu w wybranym pokoju;
- kliknięcie eksponatu otwiera czytelny panel z materiałem i historią;
- użytkownik może przełączyć się na prosty widok listy/galerii.

To pozwala uzyskać poczucie „zwiedzania” bez systemu awatara, kolizji, ciągłego sterowania i synchronizacji wielu osób. Techniczny wybór jest opisany szerzej w [audycie stosu technologicznego](tech-stack-audit.md).

## Klient i płatnik — hipoteza

- **Grupa docelowa:** zamknięta paczka dorosłych znajomych, która ma wspólne wyjazdy, cytaty i historię.
- **Główna osoba używająca:** kurator/administrator, który zakłada muzeum i zaprasza grupę.
- **Pozostali członkowie:** dodają materiały, reakcje i kontekst; nie powinni potrzebować płatnego konta, by wejść do muzeum.
- **Możliwy płatnik:** administrator lub cała grupa, jeśli chce przechowywać więcej pokoi/mediów i zachować roczne podsumowania.

To segment zaprojektowany na potrzeby projektu, nie potwierdzony profil klienta.

## Co odróżnia koncepcję od albumu

Nie sama liczba zdjęć ani „ładniejszy motyw”. Wartość koncepcji zależy od:

1. **Kuracji:** pokoje układają historię tematycznie, nie tylko chronologicznie.
2. **Kontekstu grupowego:** eksponat wyjaśnia, dlaczego cytat lub obraz jest ważny dla tej konkretnej paczki.
3. **Zwiedzania:** zawartość prezentowana jest jako wystawy, nie feed postów.
4. **Wspólnego autorstwa:** można zobaczyć, kto dodał materiał i kto dopisał historię.
5. **Pamiątki:** muzeum może mieć roczne podsumowanie do obejrzenia lub eksportu.
6. **Przechwytywania w chwili powstania:** przyszła integracja może pozwolić dodać wybraną wiadomość z Discorda bez ręcznego kopiowania jej do formularza.

Bliskie produkty i substytuty są już na rynku; zobacz [audyt konkurencji](competitor-audit.md). Nie twierdzimy, że sama metafora muzeum jest nowa lub że popyt został udowodniony.

## Potencjalna integracja z Discordem

Discord udostępnia aplikacjom komendy kontekstowe dla wiadomości. Użytkownik mógłby kliknąć wiadomość lub załącznik, otworzyć menu **Aplikacje** i wybrać **Dodaj do muzeum**. To nie jest własny przycisk wyświetlany po najechaniu kursorem — integracja korzysta z interfejsu komend Discorda.

Po wybraniu komendy użytkownik wskazuje muzeum i pokój, sprawdza podgląd wiadomości i załączników, a następnie potwierdza zapis. Zachowujemy źródłowego autora i kontekst. To ma być zapis pojedynczego, świadomie wybranego materiału, nie automatyczny import historii ani nasłuchiwanie całego serwera.

Pomysł warto traktować jako potencjalną przewagę w wygodzie dodawania, nie jako udowodnioną przewagę rynkową. Integracja zwiększa zakres i ryzyko prywatności, więc pozostaje poza demonstratorem MVP; szczegóły techniczne opisuje [audyt stosu technologicznego](tech-stack-audit.md).

## Założenia projektu

- Materiały są dodawane świadomie przez członków — ręcznie lub, w przyszłości, przez wyraźne polecenie dla pojedynczej wiadomości; bez masowego importowania prywatnych rozmów.
- Muzeum i eksponaty są prywatne; dostęp wymaga zaproszenia.
- Dla prezentacji wykorzystujemy przykładowe, fikcyjne materiały, nie prywatne zdjęcia ani prawdziwe „dramy” znajomych.
- 3D jest sposobem prezentacji, a nie warunkiem przechowywania danych; dostępny jest widok 2D.
- Płatność, limity planów i zainteresowanie subskrypcją są elementami koncepcji, nie funkcjami wymaganymi do zaliczenia.

## Granice tego opracowania

Projekt nie obejmuje wywiadów, testów rynku, eksperymentów cenowych ani testów z grupami znajomych. Persona, JTBD, priorytety problemów i monetyzacja w powiązanych dokumentach są hipotezami projektowymi. Nie będą opisywane jako wyniki obserwacji.
