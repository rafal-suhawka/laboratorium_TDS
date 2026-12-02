# Sprawozdanie — Laboratorium 1

**Repozytorium:** https://github.com/rafal-suhawka/laboratorium_TDS/tree/main

**Aplikacja:** OpenCode · **model:** `glm-5.3-flash` (`opencode-go`) · **wariant:** `default`

## 1. Jaki wynik zlecono, jakie zmiany były dozwolone i o jakie informacje do odbioru poproszono agenta?

Wynikiem miał być raport JSON dla `data/exercise.csv`, zapisany w `results/exercise-summary.json`. Skrypt ma podsumować istniejące etykiety, a nie trenować model ani samodzielnie klasyfikować wiadomości.

**Etap 1:** bez zmian kodu, danych i testów. 

**Etap 2:** dozwolona była zmiana etykiety jednej wiadomości z `ham` na `spam`, a następnie odświeżenie i sprawdzenie raportu. Pozostałe dane, kod i testy miały pozostać bez zmian.

**Odbiór:** poproszono o wskazanie i odczyt raportu, pokazanie wejścia, polecenia i wyniku procesu, podanie wyniku testu oraz zgłoszenie niewykonanych kroków i zmian plików.

W trakcie rozmowy był też eksperyment z tymczasowym zakomentowaniem walidacji duplikatów w `describe_data.py`.

## 2. Jak powstał raport? Wskaż wejście, polecenie, narzędzie, środowisko wykonania i wynik procesu. Dodaj link do końcowego raportu i wyjaśnij jego liczebności.

**Wejście:** W pliku data/exercise.csv każda wiadomość może zajmować kilka linii, ale nadal liczy się jako jeden rekord.

**Polecenie:** `python3.12 describe_data.py --data data/exercise.csv --out results/exercise-summary.json`

**Narzędzie:** terminal (`shell`) uruchomiony przez OpenCode.

**Środowisko:** komputer lokalny, macOS 26.7, katalog roboczy `/Users/lepszy_ludwik/project`. Domyślne `python3` wskazywało wersję 3.9.6, niższą niż wymagana w README; użyto więc Pythona 3.12.14.

**Wynik procesu:** kod wyjścia `0`; komunikat: `Messages: 8; labels: {'ham': 4, 'spam': 4}`.

**Końcowy plik**: [`results/exercise-summary.json`](results/exercise-summary.json). Raport zawiera ścieżkę wejścia, SHA-256 danych, liczbę rekordów, liczniki etykiet i informacje o interpreterze/katalogu uruchomienia. SHA-256 w raporcie (`7dc8080d…b818b8152`) zgadza się z wynikiem `shasum -a 256 data/exercise.csv`.

`exercise.csv` jest ośmioma wiadomościami z ćwiczeniowego wycinka korpusu SpamAssassin, a nie kompletnym ani reprezentatywnym zbiorem do trenowania lub oceny filtra. Kolumny to: `message_id` (identyfikator rekordu), `text` (temat i pełna treść) oraz `label` (etykieta źródłowa `ham`/`spam`). 

## 3. Który fragment dokumentacji lub kodu wyjaśniłeś? Podaj plik i miejsce, własne wyjaśnienie oraz mały przypadek: przewidywanie, sposób sprawdzenia i wniosek.

Wyjaśniłem pętlę walidującą w `describe_data.py`, linie 21–29:

    for number, row in enumerate(rows, start=1):
        if None in row or any(not value or not value.strip() for value in row.values()):
            raise ValueError(f"Record {number}: missing or extra field.")
        if row["message_id"] in seen_ids:
            raise ValueError(f"Record {number}: duplicate message_id.")
        if row["label"] not in counts:
            raise ValueError(f"Record {number}: label must be ham or spam.")
        seen_ids.add(row["message_id"])
        counts[row["label"]] += 1

Dla każdego rekordu skrypt sprawdza, czy pola są obecne, `message_id` nie powtarza się, a `label` jest równa `ham` albo `spam`. Dopiero po tych kontrolach zapisuje identyfikator w zbiorze `seen_ids` i zwiększa licznik. Dzięki temu wadliwy rekord przerywa przetwarzanie zamiast po cichu zawyżyć raport.

**Mały przypadek (przewidywanie):** CSV zawiera trzy rekordy, lecz pierwszy i drugi mają ten sam `message_id` (`m1`), a trzeci ma `m2`. Przewidywałem, że oryginalny kod zatrzyma się na rekordzie 2 z błędem duplikatu i nie zapisze raportu.

**Sprawdzenie i wniosek:** sesja uruchomiła oryginalny kod na takim pliku tymczasowym: otrzymano `Error: Record 2: duplicate message_id.` i kod wyjścia `1`. W eksperymencie dydaktycznym chwilowe wyłączenie tej kontroli pozwoliło skryptowi zakończyć się sukcesem i policzyć 3 rekordy (2 `ham`, 1 `spam`), mimo że były tylko 2 różne identyfikatory. Po eksperymencie kontrolę przywrócono. Wniosek: ta walidacja zapobiega raportowaniu wiarygodnie wyglądających, ale zawyżonych liczebności.

## 4. Jak uruchomiono gotowy test, jaki był wynik i czego dotyczyło sprawdzenie?

Uruchomiono polecenie z README, używając interpretera spełniającego wymaganie wersji:

```bash
python3.12 -m unittest discover -s tests -v
```

Wynik: `Ran 1 test`, `OK`, kod wyjścia `0`. Test `tests/test_report.py` uruchamia skrypt na trzech syntetycznych wiadomościach z `tests/fixtures/messages.csv` (2 `ham`, 1 `spam`) i sprawdza sukces procesu, zapis oraz poprawność raportu, wskazanie wejściowego pliku i liczebności `3 / 2 / 1`. Korzysta z katalogu tymczasowego, nie odczytuje ani nie nadpisuje raportu ćwiczeniowego. Test sprawdza ten mały przypadek, a nie skuteczność przyszłego klasyfikatora.

## 5. Jaką etykietę zmieniono w etapie 2? Jakiej zmiany liczebności oczekiwałeś, jakie operacje wybrałeś i dlaczego? Porównaj wynik przed zmianą i po nowym wykonaniu.

W `data/exercise.csv` zmieniono wyłącznie etykietę `exercise-001` z `ham` na `spam`. Wybór był dydaktyczny (wiadomość zawiera stopkę reklamową); nie oznacza, że jej treść została ponownie oceniona. Pozostałe pola i rekordy pozostały bez zmian.

Przed ponownym uruchomieniem oczekiwałem, że `ham` spadnie o 1, `spam` wzrośnie o 1, a łączna liczba pozostanie równa 8, zmieniła się kategoria jednej wiadomości, nie liczba wiadomości. Wybrałem ponowne uruchomienie skryptu, odczyt raportu i porównanie jego sumy SHA-256 z aktualnym CSV, by potwierdzić zarówno wartości, jak i źródło raportu.

| Stan | `ham` | `spam` | Razem | SHA-256 wejścia |
|---|---:|---:|---:|---|
| Przed zmianą | 5 | 3 | 8 | `95e9049fe9f1283ba65514c7060499d175deaa88cd8c582097ced4cceed6ed07` |
| Po zmianie i ponownym uruchomieniu | 4 | 4 | 8 | `7dc8080df480e67e5361218ae0e75f26c963ede9d72788985b25cedb818b8152` |

Wynik zgadza się z przewidywaniem. Raport sprzed zmiany zachowano w [`saved/exercise-summary.json`](saved/exercise-summary.json); aktualny raport znajduje się w [`results/exercise-summary.json`](results/exercise-summary.json). Hash w nowym raporcie zgadza się z aktualnym plikiem danych. Hash w `data/manifest.json` nadal opisuje oryginalny CSV, więc po celowej zmianie etykiety jego rozbieżność jest oczekiwana.
