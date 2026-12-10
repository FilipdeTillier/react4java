# Spotkanie 1: UI jako funkcja stanu (60 minut)

## Kluczowe zagadnienia

* **Semantyczny HTML:** `header`, `nav`, `main`, `section`, `button` zamiast `div` z `onClick`, `label` + `input`, hierarchia nagłówków – i dlaczego to ważne dla dostępności i testów.
* **Flexbox na co dzień:** `flex-direction`, `justify-content`, `align-items`, `gap`, `flex: 1`, zawijanie.
* **Frontend vs backend:** długo żyjący proces w przeglądarce użytkownika, zawodna sieć, użytkownik może zmienić wszystko.
* **Zapoznanie z npm:** czym jest `package.json` i `package-lock.json`, `node_modules`, zależności vs `devDependencies`, sekcja `scripts`; podstawowe komendy (`npm install`, `npm install <pakiet>` / `-D`, `npm run <skrypt>`, `npm ci`, `npx`); instalacja i uruchomienie projektu (`npm install` → `npm run dev`).
* **Przegląd projektu startowego:** Vite, struktura folderów, `StrictMode`.

## Cykl życia aplikacji: backend a frontend

Backend obsługuje żądanie i o nim zapomina. Frontend uruchamia się raz i pamięta, co robi użytkownik, dopóki karta jest otwarta.

| | Backend | Frontend |
|---|---|---|
| Gdzie działa | na naszym serwerze | w przeglądarce użytkownika |
| Start | przy wdrożeniu | przy każdym otwarciu lub odświeżeniu strony |
| Jednostka pracy | żądanie → odpowiedź | zdarzenie → zmiana stanu → nowy widok |
| Pamięć między akcjami | brak, stan jest w bazie | jest, stan żyje w pamięci karty |
| Użytkownicy | wielu naraz | jeden na instancję |
| Koniec | przy wyłączeniu lub nowym wdrożeniu | przy zamknięciu karty |
| Nowa wersja | działa dla wszystkich od razu po wdrożeniu | użytkownik ma starą, dopóki nie odświeży strony |

### Backend jest bezstanowy

- Proces serwera działa długo, ale nie pamięta użytkownika między żądaniami. Każde żądanie niesie wszystko, co potrzebne: token, parametry, dane.
- Trwały stan jest w bazie, a nie w pamięci aplikacji.
- Dzięki temu kolejne żądanie może obsłużyć dowolna instancja, a restart serwera nie gubi danych.

### Frontend trzyma obecny stan

- Aplikacja pamięta pobrane dane, wpisany tekst, otwarte okno i wybraną zakładkę.
- Widok wynika ze stanu. Gdy stan się zmienia, React przelicza widok.
- Odświeżenie strony uruchamia aplikację od zera. Przetrwa tylko to, co zapisano poza pamięcią: w URL, `localStorage`, ciasteczkach albo na backendzie.

### Frontend to czytelny obraz backendu

- Frontend pobiera dane z API i pokazuje je w formie przystępnej dla użytkownika. Ze statusu `SHIPPED` robi „W drodze”, a z listy rekordów tabelę z filtrami.
- To kopia z chwili pobrania. Ktoś inny mógł już zmienić te dane, dlatego ostatnie słowo ma backend.
- Frontend odpowiada też za stany, których w bazie nie ma: ładowanie, błąd, brak wyników, brak sieci.

### Kod frontendu jest jawny

- Przeglądarka musi pobrać kod, żeby go uruchomić, więc każdy może go przeczytać. Minifikacja utrudnia czytanie, ale niczego nie ukrywa.
- W kodzie frontendu nie ma miejsca na sekrety: hasła, prywatne klucze API, dane dostępowe. Dotyczy to też zmiennych środowiskowych, które trafiają do paczki podczas budowania, np. `VITE_*`.
- Użytkownik widzi wszystkie żądania i odpowiedzi w zakładce Network. Jeśli API zwraca pole, którego ekran nie pokazuje, użytkownik i tak może je odczytać.
- Użytkownik może zmienić HTML, stan aplikacji i treść żądania albo wywołać API z pominięciem interfejsu.

**Wniosek:** ukrycie przycisku poprawia wygodę, ale nie jest zabezpieczeniem. Uprawnienia, walidację i reguły biznesowe zawsze sprawdza backend.

### Obsługa czasochłonnych requestów

Żądanie z przeglądarki może trwać długo, nie udać się, wrócić w innej kolejności albo zostać wysłane dwa razy.

- Pokazuj stany ładowania i błędu, a przy błędzie daj „Spróbuj ponownie”.
- Blokuj przycisk podczas wysyłki, ale backend i tak musi znieść duplikat.
- Nie gub tego, co użytkownik wpisał.
- Sprawdzaj aplikację w DevTools z throttlingiem albo w trybie „Offline”.

### Przykład: zmiana adresu dostawy

1. Użytkownik otwiera formularz. Frontend pobiera adres i trzyma go w stanie.
2. Użytkownik pisze przez 5 minut. Backend nic o tym nie wie.
3. Użytkownik klika „Zapisz”. Frontend wysyła żądanie z danymi i tokenem.
4. Backend sprawdza uprawnienia i dane, zapisuje adres, odpowiada i kończy pracę nad żądaniem.
5. Frontend aktualizuje stan i pokazuje potwierdzenie.

Gdyby użytkownik odświeżył stronę w kroku 2, wpisany tekst by zniknął, bo istniał tylko w pamięci karty. Gdyby w kroku 3 zerwała się sieć, frontend powinien pokazać błąd, zostawić wpisany adres w formularzu i pozwolić spróbować ponownie.


## Zadania – własny projekt w Vite (vanilla JS)

Cel: przećwiczyć npm, semantyczny HTML i Flexbox na czystym HTML/CSS/JS, zanim wejdziemy w Reacta. Trzy zadania, łącznie ok. 3 godziny. Pomocne przykłady: [`examples/`](examples/) (semantyczny HTML, Flexbox, npm).

### 1. Projekt i npm (~30 min)

- [ ] utwórz projekt: `npm create vite@latest moja-strona -- --template vanilla`, potem `npm install` i `npm run dev`,
- [ ] w README projektu sprawdz: co jest w `dependencies`, a co w `devDependencies` i dlaczego? Co robi każdy skrypt z `scripts`?
- [ ] zainstaluj Prettiera (`npm install -D prettier`) i dodaj skrypt `format`,
- [ ] sprawdź, że `node_modules` jest w `.gitignore`, a `package-lock.json` nie.

### 2. Strona na semantycznym HTML (~1 h)

Prosta strona z paroma elementami dowolnej tematyki:

- [ ] `header` z `nav`, `main` z co najmniej dwiema `section`, `aside` i `footer`,
- [ ] jeden `h1`, potem `h2` / `h3` bez przeskakiwania poziomów,
- [ ] w jednej sekcji dodać `article` z jakimiś paragrafami
- [ ] prosty formularz: każdy `input` z `label`, wysyłka przez `button type="submit"`.

Przykladowy layout dla inspiracji i kopiowania css'ów: https://www.figma.com/design/hUl3ov7fgaHHvS47ULLglL/Zadanie-domowe-1--semantyczny-HTML-i-Flexbox?node-id=0-1&t=Tt6JnML6Xn4lkbou-1

### 3. Layout na Flexboxie (~1,5 h)

Ułóż stronę z zadania 2 według opisu poniżej. Jak to osiągniesz, zależy od Ciebie: eksperymentuj, aż wygląda tak, jak chcesz.

- [ ] **Nagłówek:** zdjęcie (np. logo albo awatar) po lewej, a obok niego, po prawej stronie, tytuł strony.
- [ ] **Nawigacja:** pod nagłówkiem 5 linków ułożonych w jednym rzędzie i wyśrodkowanych na stronie.
- [ ] **Treść:** główna część strony i panel boczny obok siebie; główna część zajmuje większość szerokości. Na telefonie panel boczny ląduje pod treścią.
- [ ] **Sekcje / artykuły:** kilka bloków treści obok siebie w rzędzie, które przy braku miejsca same przechodzą do kolejnej linii.
- [ ] **Stopka:** zawsze na samym dole okna, nawet gdy treści jest mało.

**Jak oddać:** repozytorium na GitHubie (bez `node_modules`).


