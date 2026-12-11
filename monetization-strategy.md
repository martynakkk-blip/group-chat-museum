# Monetization Strategy: Group Chat Museum

**Status:** model koncepcyjny do opisu projektu. Nie badano willingness-to-pay i nie wdrażamy płatności w projekcie klasowym.

## Market context — hipotezy

- **Użytkownik:** członkowie jednej grupy znajomych.
- **Płatnik:** administrator/kurator grupy albo wspólna pula grupowa; nie każdy członek osobno.
- **Purchase behavior:** emocjonalna pamiątka i długoterminowy hosting mogą uzasadniać opłatę, ale użycie może być okazjonalne.
- **Konkurencyjny kontekst:** Retro jest bezpłatną aplikacją z grupowymi albumami, Lugelo deklaruje bezpłatne wspólne dzienniki, a Shared Memories pokazuje płatne plany dla galerii wydarzeń. Nie należy traktować tych cen jako potwierdzonego benchmarku dla Group Chat Museum.

## Proponowany model

**Freemium per museum/group**, a nie subskrypcja per użytkownik.

| Plan | Koncepcyjny zakres | Status |
|---|---|---|
| Free | Jedno muzeum, podstawowe pokoje/eksponaty, zaproszenia do grupy, widok 2D/3D | Zakres do projektu |
| Group Plus | Więcej pokoi i miejsca na media, motywy, niestandardowy link, eksport i roczne podsumowanie | Hipoteza płatnej wartości |
| Jednorazowy dodatek | Katalog muzeum lub fotoksiążka do pobrania/wydruku | Alternatywa dla rzadko używanego abonamentu |

Limity i ceny nie są ustalone. Motywy/skin-y powinny być dodatkiem, nie jedynym powodem cyklicznej opłaty. Zaproszeni członkowie powinni móc oglądać i dodawać eksponaty bez osobnej subskrypcji.

## Konwersja — koncepcja

- Pokazać pełne działające muzeum przed upsellem.
- Płatne funkcje dotyczą długoterminowej wartości: rozszerzonego archiwum, przestrzeni na media, własnego wyglądu i eksportu.
- Nie blokować dostępu do już dodanych wspomnień po wygaśnięciu płatności; umożliwić eksport i usunięcie.
- W ramach projektu zajęć pokazać makietę planów lub locked-state UI; nie podłączać Stripe ani prawdziwych danych płatniczych.

## [RISKS]

- **Niska częstotliwość:** grupa może używać muzeum tylko po wyjeździe lub raz w roku; miesięczny plan może być trudny do uzasadnienia.
- **Darmowe substytuty:** albumy i komunikatory już zapewniają podstawowe przechowywanie.
- **Płatnik w grupie:** grupa może nie uzgodnić, kto płaci, albo właściciel odejdzie.
- **Koszt mediów:** wideo i długoterminowy hosting mogą przewyższać przychód z małego planu.
- **Założenia bez danych:** wszystkie rekomendacje monetyzacji są hipotezami; w tym projekcie nie będą sprawdzane testem rynkowym.
