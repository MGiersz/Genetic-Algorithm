# Algorytm genetyczny: szukanie najlepszej ścieżki

Program w C++, który za pomocą algorytmu genetycznego szuka ścieżki zbierającej jak najwięcej punktów.

## Na czym polega zadanie

Ścieżka ma 100 kroków. W każdym kroku wybiera się jedne z 5 drzwi. Za niektórymi jest punkt, a za innymi nic. Układ punktów jest losowany przy każdym uruchomieniu.

Program kończy działanie, gdy znajdzie ścieżkę z największą możliwą liczbą punktów. Zwykle zajmuje mu to około 20 pokoleń.

## Jak to działa

1. Losuje 1000 ścieżek.
2. Liczy punkty zebrane przez każdą z nich i sortuje je od najgorszej do najlepszej.
3. Z lepszej połowy losuje pary rodziców. Każdy krok nowej ścieżki pochodzi od jednego z nich.
4. 10 najlepszych ścieżek przechodzi dalej bez zmian.
5. Powtarza kroki 2–4 aż do znalezienia najlepszej ścieżki.

W każdym pokoleniu program wypisuje najlepszy wynik i zaznacza wybraną ścieżkę na czerwono.

Kod mutacji jest w pliku, ale jest wyłączony (zakomentowany).

## Uruchomienie

W Visual Studio 2022 otwórz plik `.sln` z folderu `genetic_algorithm/Path_searching_genetic_algorithm`.

Z kompilatorem g++:

```sh
cd genetic_algorithm/Path_searching_genetic_algorithm/Path_searching_genetic_algorithm
g++ -O2 -o ga Path_searching_genetic_algorithm.cpp
./ga
```

## Parametry

Można je zmienić na początku pliku `.cpp`:

| Nazwa | Znaczenie | Wartość |
|---|---|---|
| `population` | liczba ścieżek w pokoleniu | 1000 |
| `length_of_path` | liczba kroków | 100 |
| `num_of_doors` | liczba drzwi w każdym kroku | 5 |
