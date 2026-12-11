# Electro Statistic

Przeglądarkowa gra zręcznościowa z trzema trybami: **Węgorze**, **Cells** i **Tanks**. Projekt działa w HTML, CSS i JavaScript z wykorzystaniem Canvas — bez instalowania dodatkowych bibliotek.

## Uruchomienie

1. Otwórz folder gry.
2. Uruchom plik `index.html` w aktualnej przeglądarce.
3. Wpisz nick, wybierz kolor i tryb, a następnie kliknij **Graj**.

Folder `assets` musi pozostać obok pliku `index.html`, ponieważ zawiera grafiki używane w grze.

## Tryby gry

### Węgorze

Steruj węgorzem kursorem. Zbieraj jedzenie i bonusy, unikaj skał oraz innych węgorzy. Przyspieszenie zużywa długość; bliski impuls poraża przeciwnika. Zbieranie jedzenia rozwija węgorza i realizuje cel rundy.

### Cells

Zbieraj plankton i rośnij. Unikaj większych komórek, a mniejsze możesz pochłaniać. Rozdziel komórkę, żeby wykonać szybki manewr, lub wyrzuć masę w kierunku kursora. Po rozdzieleniu interfejs pokazuje czas do ponownego łączenia.

### Tanks

Poruszaj się po arenie, strzelaj do przeciwników i kryształów oraz rozwijaj czołg. Osłony blokują pociski, beczki wybuchają, baterie wzmacniają czołg, a burze zmieniają sytuację na mapie. Zadanie ze skrzynką daje dodatkową ewolucję.

## Sterowanie

| Tryb | Sterowanie |
| --- | --- |
| Węgorze | Mysz lub dotyk — ruch; przytrzymaj kliknięcie albo **Spację**, by przyspieszyć i uruchomić impuls. |
| Cells | Mysz lub dotyk — ruch; **Spacja** — rozdzielenie; **W** — wyrzucenie masy. |
| Tanks | Mysz lub dotyk — ruch; kliknięcie lub przytrzymanie przycisku strzału — strzał; **E** — klasa czołgu; **Q** — rodzaj pocisku. |
| Wszystkie | **Esc** lub przycisk pauzy — pauza. Zmiana trybu w trakcie rundy wymaga potwierdzenia. |

Gra działa też na ekranach dotykowych. Rekordy są zapisywane lokalnie w przeglądarce; logowanie i ranking online zależą od dostępnego serwera gry.

## Nowości w tej wersji

- System kariery: po każdej zakończonej rundzie zdobywasz XP i rozwijasz poziom profilu.
- Misja dnia zmienia tryb i cel; ukończenie daje dodatkowe 40 XP.
- Cztery nowe kolory gracza odblokowują się na poziomach 2, 3, 4 i 6. Wybrany kolor oraz postęp zapisują się w przeglądarce.

## Zmiany w tej wersji

- Stałe tempo symulacji, poprawione prędkości i kamera ograniczona granicami map.
- Większe areny z dopasowaną liczbą obiektów i przeciwników.
- Pociski Tanks sprawdzają kolizję ze ścianą na całej przebytej drodze.
- Czytelniejszy panel ewolucji, licznik łączenia w Cells, celownik oraz pauza.
- Spokojniejszy interfejs bez dymków botów i tekstowego alarmu burzy.
