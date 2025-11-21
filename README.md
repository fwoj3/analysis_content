# Zbiór notebooków do analizy danych

Repozytorium gromadzi zestaw notatników Jupyter tworzonych po polsku jako materiał ćwiczeniowy z analizy danych, eksploracji tekstu oraz podstaw programowania w Pythonie. Każdy plik skupia się na jednym zagadnieniu – od przygotowania danych po wizualizację i uczenie modeli – dlatego można je uruchamiać niezależnie albo traktować jako mini‑kurs rozwijający kompetencje data‑science.

## Co znajdziesz w repozytorium

| Notatnik | Temat przewodni |
| --- | --- |
| `Analiza zastanych baz danych – dane ilościowe.ipynb` | Strategie pracy z istniejącymi zbiorami danych ilościowych: czyszczenie, łączenie, podstawowe statystyki i interpretacja wyników. |
| `Analiza zastanych baz danych – dane jakościowe.ipynb` | Przegląd metod kodowania, porządkowania i analizowania danych jakościowych (np. odpowiedzi otwartych). |
| `Struktury danych — rozwiązania.ipynb` | Powtórka z najważniejszych struktur danych w Pythonie wraz z przykładami zastosowań. |
| `Wprowadzenie do analizy tresci.ipynb` | Pierwsze kroki w analizie treści: definiowanie kategorii, przygotowanie korpusu i metryki. |
| `analiza sentymentu.ipynb` | Budowa prostych modeli sentiment analysis z wykorzystaniem bibliotek NLP. |
| `analiza sieci dodatkowe.ipynb` | Dodatkowe ćwiczenia z analizy sieci (network analysis) oraz wizualizacji grafów. |
| `braki danych.ipynb` | Techniki diagnozowania i uzupełniania braków danych, od prostych imputacji po bardziej zaawansowane podejścia. |
| `funkcje.ipynb` | Najważniejsze konstrukcje funkcji w Pythonie oraz wzorce ponownego użycia kodu. |
| `generator danych.ipynb` | Generowanie syntetycznych danych do testów i eksperymentów. |
| `obsługa plików.ipynb` | Czytanie i zapisywanie danych w różnych formatach (CSV, JSON, itp.). |
| `preprocesowanie tekstu.ipynb` | Czyszczenie, tokenizacja i normalizacja tekstu przed dalszą analizą. |
| `web scraping.ipynb` | Pobieranie danych z sieci z użyciem bibliotek takich jak `requests` i `BeautifulSoup`. |
| `wizualizacja danych rozwiązania.ipynb` | Ćwiczenia ukazujące dobre praktyki wizualizacji przy użyciu `matplotlib` i `seaborn`. |
| `word embeddings.ipynb` | Reprezentacje tekstu oparte na wektorach: word2vec, GloVe i porównania embeddingów. |

> Nazwy plików są jednocześnie najlepszym drogowskazem – jeśli szukasz konkretnej techniki, przejdź od razu do odpowiadającego jej notatnika.

## Jak uruchomić notatniki

1. Zainstaluj Pythona 3.10+ oraz `pip`.
2. (Opcjonalnie) utwórz środowisko wirtualne: `python -m venv .venv && source .venv/bin/activate`.
3. Zainstaluj zależności wykorzystywane w notebookach, np. `pip install jupyter pandas numpy matplotlib seaborn scikit-learn nltk networkx beautifulsoup4 requests`. W zależności od scenariusza mogą być potrzebne dodatkowe biblioteki (np. `spacy`).
4. Uruchom Jupyter Lab albo klasyczny interfejs: `jupyter lab` lub `jupyter notebook`.
5. Otwórz wybrany plik `.ipynb` i wykonuj komórki po kolei – każdy notebook został przygotowany tak, by działał samodzielnie.

## Dobre praktyki pracy z notebookami

- Zachowuj kopie robocze – jeśli eksperymentujesz, zapisz duplikat pliku, by móc wrócić do oryginału.
- Dokumentuj zmiany w komórkach tekstowych (Markdown), żeby po kilku dniach wciąż wiedzieć, co i dlaczego zmieniłeś.
- W razie problemów z zależnościami sprawdź wersje bibliotek (komenda `pip list`) i rozważ osobne środowiska dla bardziej wymagających notebooków.

## Jak rozwijać repozytorium

- Dodawaj własne przykłady i rozbudowane ćwiczenia – szczególnie tam, gdzie brakuje danych z Twojej domeny.
- Uzupełnij repozytorium o plik `requirements.txt` lub `environment.yml`, jeśli zestaw pakietów się ustabilizuje.
- Rozważ eksport gotowych analiz do raportów (np. `nbconvert`) i umieszczanie ich w katalogu `reports/`.
- Otwieraj Issues/PR-y, żeby zaproponować poprawki lub rozszerzenia – dzięki temu repozytorium pozostanie żywe i aktualne.

Miłego eksplorowania danych! Jeśli zauważysz literówki lub masz pomysł na nowy notebook, daj znać w sekcji Issues.
# analysis_content
