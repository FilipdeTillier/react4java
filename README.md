# Kurs Frontend (React) dla Javowców

**Cel:** Po kursie backendowiec (Java) bierze typowy frontendowy ticket w naszym projekcie React i dowozi go bez prowadzenia za rękę: nowy ekran, formularz, integrację z API, błąd w obsłudze stanu. Kurs uczy, jak myśli React, jak zbudowana jest nowoczesna aplikacja React i jakich bibliotek używa zespół – tak, żeby uczestnicy przestali zgadywać, dlaczego komponent się re-renderuje i gdzie powinien mieszkać stan.

**Format:** jedno spotkanie na żywo = 1 godzina. Po spotkaniu opcjonalna misja (ok. 2–3 h). Pr'ki do review wystawiamy i wysyłamy.

**Stos:** React 19, TypeScript, Vite, Vitest + Testing Library, React Router, mock API (MSW).

---

## Etap 1

| # | Spotkanie | Zakres | Misja (PR) |
|---|---|---|---|
| 1 | [UI jako funkcja stanu](sessions/session-01/README.md) | TypeScript w React, semantyczny HTML, Flexbox, frontend vs backend, cykl renderowania, przegląd projektu startowego | typowany komponent + layout dashboardu |
| 2 | [Komponenty, layout i typowanie](sessions/session-02/README.md) | JSX, props i children, struktura komponentów, listy i `key`, renderowanie warunkowe, kompozycja, `ref` jako prop, event loop | lista i szczegóły zadań z danych mock, pusty stan, reużywalny Card/Badge |
| 3 | [Stan](sessions/session-03/README.md) | `useState`, niemutowalność, smart vs presentational, podnoszenie stanu, `useReducer`, stan jako migawka | filtrowanie i sortowanie, zaznaczenie współdzielone przez rodzeństwo, reducer z testami |
| 4 | [Efekty i świat zewnętrzny](sessions/session-04/README.md) | `useEffect` jako synchronizacja, cleanup, zależności, „You might not need an effect”, `useRef`, `useEffectEvent`, race conditions | lista z mock API ze stanami ładowania i błędu, synchronizacja z cleanupem |

## Backend → React: ściąga dla etapu 1

Analogie są przybliżone – na spotkaniach pokazujemy, gdzie przestają działać.

| Znasz z backendu | W React | Spotkanie |
|---|---|---|
| Czysta funkcja: wejście → wyjście | Komponent: props + stan → UI | 1, 2 |
| Request scope, bezstanowy handler | Każdy render to nowe wywołanie funkcji; stan przeżywa między renderami | 1, 3 |
| Command handler / maszyna stanów | `useReducer` | 3 |
| Cykl życia zasobu, `try/finally`, zamykanie połączeń | `useEffect` z cleanupem | 4 |

---

## Struktura repozytorium

```text
sessions/
├── session-01/
│   ├── README.md      # co będzie na spotkaniu + misja
│   ├── starter/       # projekt startowy (Vite + React + TS + mock API)
│   └── solution/      # rozwiązanie misji
├── session-02/ ...    # README.md + solution/
├── session-03/ ...
└── session-04/ ...
```

Projekt startowy jest jeden – w `session-01/starter`. Każda kolejna sesja buduje na kodzie z poprzedniej. `solution/src` zawiera tylko pliki dodane lub zmienione w danej sesji, w tej samej strukturze co `src/` projektu.
