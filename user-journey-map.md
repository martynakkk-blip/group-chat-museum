# User Journey Map: Group Chat Museum

**Założenie:** ścieżka opisana dla demonstratora klasowego; nie pochodzi z badań użytkowników.

## Success metric projektu

Użytkownik z zaproszeniem potrafi w krótkiej sesji wejść do muzeum, znaleźć pokój, otworzyć eksponat i zrozumieć jego kontekst. Podstawowe treści pozostają osiągalne również przez widok 2D.

## Mapa 7 etapów

| Etap | Cel użytkownika | Interakcja | Potencjalne tarcie | Rozwiązanie projektowe |
|---|---|---|---|---|
| 1. Link / landing | Zrozumieć, czym jest muzeum | Widzi krótki opis i przykładową wystawę | Użytkownik myśli, że to zwykły album lub publiczna strona | Podkreślić prywatność i pokazać przykładowy pokój |
| 2. Wejście do muzeum | Otworzyć link grupy | Otwiera demo lub przykładowe muzeum | Wymuszone konto przed zobaczeniem wartości | W projekcie demonstracyjnym pozwolić najpierw obejrzeć sample |
| 3. Orientacja | Zrozumieć nawigację 3D | Krótka podpowiedź: klikaj drzwi/hotspoty | Nie wiadomo, jak poruszać kamerą | Widoczne strzałki, mapa pokoi i przycisk „Widok 2D” |
| 4. Zwiedzanie | Przejść do interesującej wystawy | Kliknięcie drzwi/strzałki zmienia ustalony punkt widzenia | Trudne sterowanie na telefonie, ładowanie sceny | Point-and-click zamiast WASD; krótka animacja i przyciski dotykowe |
| 5. Otwarcie eksponatu | Obejrzeć materiał i historię | Kliknięcie ramki otwiera panel | Tekst w 3D może być nieczytelny | Treść renderować w HTML poza canvasem 3D |
| 6. Dodanie eksponatu | Wnieść własny moment | Formularz: materiał, podpis, kontekst, pokój | Zbyt wiele pól i obawa o prywatność | Minimalny formularz; widoczne ustawienie dostępu; fikcyjne dane w demo |
| 7. Udostępnienie / powrót | Zaprosić grupę i ponownie zwiedzać | Kopiuje link lub wybiera roczne podsumowanie | Niejasne uprawnienia i właściciel muzeum | Pokazać rolę kuratora i jasne zasady dostępu |

## Aha moment

Pierwsze kliknięcie eksponatu, które pokazuje nie tylko plik, ale jego podpis i kontekst grupowy. Samo wejście do 3D nie jest wartością, jeśli użytkownik nie może szybko znaleźć historii.

## Najważniejszy bottleneck

**Nawigacja nie może utrudniać odnalezienia treści.** Dlatego point-and-click ma prostą mapę i widok 2D; nie wymagamy użytkownikowi nauczenia się sterowania jak w grze.
