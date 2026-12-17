# mesh-raport #public

Automatyczny raport z publicznego kanału **Public** (MeshCore) na [jomesh.com](https://jomesh.com/#/channels/Public) — tematy rozmów, statystyki i profile użytkowników.

**Strona: https://sq2mtg.github.io/mesh-raport/**

Raport jest generowany automatycznie przez agenta AI (Muse) na podstawie publicznych wiadomości z kanału i publikowany na GitHub Pages. Może zawierać błędy i uproszczenia — wiążące jest to, co faktycznie napisano na kanale.

## Funkcje

### Raport dnia
- Bieżący dzień regenerowany z całego dnia przy każdej aktualizacji.
- Wersja **krótka** (lista tematów) i **rozwinięta** (sekcje tematyczne z osią czasu) — przełącznik na stronie.
- Treść skupia się na **tematach rozmów i ustaleniach**, bez cytatów dosłownych, ale z **uczestnikami każdego tematu**: nicki przy wypowiedziach, planach i ustaleniach, linia „Rozmawiali:” pod każdą sekcją wersji rozwiniętej i nicki głównych uczestników przy tematach wersji krótkiej — bez anonimowych zwrotów typu „rozmowa zeszła” czy „wskazano też”.
- Powitania są pomijane; osoby, które danego dnia **rozpoczęły rozmowę**, wymieniane są w sekcji „Rozmowy rozpoczęli”.
- Testy zasięgu i raporty hopów grupowane w jeden zbiorczy punkt.
- Statystyki dnia: liczba wiadomości, nadawców, zakres godzin, najaktywniejsi.
- **Nicki nadawców/adresatów na czerwono** w całym raporcie; kliknięcie nicku użytkownika z profilem przenosi do jego strony profilowej.

### Archiwum
- Osobna zakładka z zapisami **wszystkich dni** (włącznie z bieżącym), pogrupowanymi miesiącami, od najnowszego.
- Karta każdego dnia: data, dzień tygodnia, liczba wiadomości i nadawców, godzina aktualizacji, tematy, przełącznik wersja krótka/rozwinięta.
- **Wyszukiwarka** po temacie, osobie i dacie; licznik dni i statystyki archiwum.
- Tekstowe zapisy dni w repozytorium: `archive/RRRR-MM-DD.md`.

### Analityka
- **Tematy** — ranking poruszanych tematów z liczbą poruszeń. Do rankingu trafiają tylko tematy poruszone **minimum 2 razy w ciągu 30 dni**; tematy nieporuszane przez **60 dni** są z rankingu kasowane. Rejestr tematów: `analytics/tematy.json`.
- **Użytkownicy** — ranking liczby wiadomości wysłanych przez użytkowników z **ostatnich 2 miesięcy** (dane zbierane od 12.12.2026).
- **Profile** — strona profilowa każdego aktywnego użytkownika, który wysłał **więcej niż 3 wiadomości** kiedykolwiek, z wyszukiwarką listy profili. Adres profilu: `https://sq2mtg.github.io/mesh-raport/#profil/<nick>`.
  - Zawartość profilu: opis, imię, miejscowość, praca, hobby, posiadane urządzenia MeshCore i repeatery oraz statystyki (liczba wiadomości, pierwszy/ostatni raz widziany, dni aktywności, rozpoczynane rozmowy, tematy).
  - Wprowadzane są **tylko dane pewne**, wynikające z wiadomości samego użytkownika; brak danych oznaczany jest jako „brak danych”.
  - Miejscowość często wynika z nicku według tablic rejestracyjnych powiatu (np. GTC = Tczew, GWE = Wejherowo, CG = Grudziądz, GDA = Gdańsk) — takie dane oznaczone są jako „wg nicku”, o ile użytkownik sam ich nie potwierdził.
  - Dane profili: `analytics/profile.json`.
  - **Formularz zgłoszenia usunięcia/edycji danych** na każdej stronie profilowej (pole tekstowe). Zgłoszenie otwiera wstępnie wypełnione GitHub Issue w tym repozytorium (tytuł „Zgłoszenie profilu: <nick>”); po zatwierdzeniu trafia do właściciela raportu. Samo zgłoszenie nie zmienia profilu automatycznie.

### Automatyzacja
- **Aktualizacja strony co każdą pełną godzinę** — pobranie nowych wiadomości z publicznego API JoMesh, regeneracja raportu bieżącego dnia, archiwum, analityki i profili, kontrola jakości przed publikacją (m.in. kompletność archiwum, brak artefaktów generowania, czerwone nicki) i publikacja na GitHub Pages bez ręcznego zatwierdzania.
- **Wieczorne podsumowanie** raz dziennie ok. 20:54 czasu polskiego — krótkie streszczenie tematów i osób rozpoczynających rozmowy.
- Obsługa zgłoszeń z formularzy profilowych: nowe GitHub Issues są sprawdzane przy każdej godzinnej aktualizacji i przekazywane właścicielowi.

### Pozostałe
- Statystyki odwiedzin strony: GoatCounter (kod `sq2mtg`).
- Przycisk wsparcia **Buy me a coffee** (konto `sq2mtg`) obok zakładek, ze statycznym linkiem zapasowym, gdy zewnętrzny skrypt jest blokowany.
- Strona działa na telefonie i komputerze, w trybie jasnym i ciemnym.

## Struktura repozytorium

| Ścieżka | Zawartość |
|---|---|
| `index.html` | Cała strona raportu (Raport dnia / Archiwum / Analityka / profile) |
| `archive/RRRR-MM-DD.md` | Tekstowy zapis raportu każdego dnia |
| `analytics/tematy.json` | Rejestr tematów do rankingu analityki |
| `analytics/profile.json` | Dane profili użytkowników |
| `README.md` | Ten plik |

## Lista zmian i aktualizacji

### 17.12.2026
- Raport podaje **uczestników każdego tematu**: nicki wplecione w treść sekcji przy wypowiedziach, planach i ustaleniach, linia „Rozmawiali:” pod każdą sekcją wersji rozwiniętej oraz nicki głównych uczestników przy tematach wersji krótkiej i w wieczornym podsumowaniu. Koniec anonimowych zwrotów „rozmowa zeszła” / „wskazano też” / „gadano” bez podmiotu; raport dnia i archiwum 12–17.12 przepisane z uczestnikami, a automaty (godzinny i wieczorny) mają nową zasadę wpisaną w instrukcje i kontrolę jakości.
- Usunięto przyciski nawigacyjne („chipsy”) z tytułami sekcji tematycznych pod przełącznikiem „Krótka wersja / Rozwinięta” — zasłaniały połowę strony. Został sam przełącznik wersji; automat godzinny ma zakaz ich przywracania, a kontrola jakości sprawdza ich brak.

### 16.12.2026
- Nowy styl treści raportu: bez powitań, tylko osoby rozpoczynające rozmowę, bez cytowania kto co komu powiedział, nacisk na tematy; raport dnia i archiwum 12–16.12 przepisane w nowym stylu.
- Nowa zakładka **Analityka** z podzakładkami Tematy / Użytkownicy / Profile.
- Ranking tematów (min. 2 poruszenia w 30 dni, kasowanie po 60 dniach ciszy) — na starcie 21 tematów w rankingu.
- Ranking użytkowników z ostatnich 2 miesięcy (298 użytkowników).
- Profile użytkowników z więcej niż 3 wiadomościami — na starcie 97 profili z wyszukiwarką; dane tylko pewne, z własnych wiadomości; miejscowość także z nicku wg tablic rejestracyjnych (oznaczona „wg nicku”).
- Klikalne czerwone nicki w raporcie, archiwum i rankingach prowadzą do strony profilowej (`#profil/<nick>`).
- Formularz zgłoszenia usunięcia/edycji danych na profilach (przez GitHub Issues tego repozytorium); automat godzinny przekazuje zgłoszenia właścicielowi.
- Dane analityki publikowane w repozytorium (`analytics/tematy.json`, `analytics/profile.json`).

### 14.12.2026
- Nicki nadawców/adresatów na **czerwono** w całym raporcie — wersja krótka i rozwinięta, oś czasu, ranking najaktywniejszych i karty archiwum; automat zachowuje czerwone nicki przy każdej aktualizacji.
- Aktualizacja raportu **co każdą pełną godzinę** (wcześniej co 2,5 godziny).

### 13.12.2026
- Naprawa archiwum po nocnej aktualizacji, która opróżniła zakładkę Archiwum: archiwum zawiera zapisy **wszystkich dni włącznie z bieżącym** i nigdy nie jest puste; instrukcje automatu poprawione.
- Kontrola jakości przed każdą publikacją (artefakty generowania typu `\1`, kompletność archiwum, przycisk wsparcia, statystyki, czerwone nicki) — wadliwa wersja nie jest publikowana.

### 12.12.2026
- Start monitorowania kanału Public na jomesh.com i pierwszy raport dnia.
- Strona raportu na własnym hostingu **GitHub Pages** pod stałym adresem https://sq2mtg.github.io/mesh-raport/ (bez paska platformy generującej).
- Pełna automatyzacja publikacji tokenem ograniczonym do tego repozytorium — aktualizacje bez ręcznego zatwierdzania commitów.
- Statystyki odwiedzin GoatCounter (kod `sq2mtg`).
- Aktualizacja strony co 2,5 godziny (później co godzinę); wieczorne podsumowanie raz dziennie ok. 20:54.
- Zakładka **Archiwum** z zapisami dni pogrupowanymi miesiącami i wyszukiwarką; zapisy dni także jako `archive/RRRR-MM-DD.md` w repozytorium.
- Nagłówek strony „mesh-raport #public” (usunięte zdublowane linie nagłówka).
- Przycisk **Buy me a coffee** (konto `sq2mtg`) obok zakładek, ze statycznym żółtym linkiem zapasowym, gdy skrypt zewnętrzny się nie wyrenderuje.
