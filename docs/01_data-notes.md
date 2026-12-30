# Etap 1: poznanie danych

Dane zostały zebrane podczas kwalifikacji Grand Prix Wielkiej Brytanii.

## Sesja i okrążenia

Podczas kwalifikacji przejechano łącznie 295 okrążeń przez 20 kierowców.

Tabela okrążeń zawiera następujące kolumny:

- `Time` (`timedelta64[us]`) — czas od startu sesji,
- `Driver` (`str`) — trzyliterowy skrót nazwiska kierowcy,
- `DriverNumber` (`str`) — numer kierowcy,
- `LapTime` (`timedelta64[us]`) — czas okrążenia,
- `LapNumber` (`float`) — numer okrążenia,
- `Stint` (`float`) — odcinek jazdy kierowcy na torze między postojami w alei serwisowej,
- `PitOutTime` (`timedelta64[us]`) — czas sesji w momencie wyjazdu samochodu z alei serwisowej,
- `PitInTime` (`timedelta64[us]`) — czas sesji w momencie wjazdu samochodu do alei serwisowej,
- `Sector1Time` (`timedelta64[us]`) — czas zarejestrowany w sektorze 1,
- `Sector2Time` (`timedelta64[us]`) — czas zarejestrowany w sektorze 2,
- `Sector3Time` (`timedelta64[us]`) — czas zarejestrowany w sektorze 3,
- `Sector1SessionTime` (`timedelta64[us]`) — czas sesji, w którym zarejestrowano sektor 1,
- `Sector2SessionTime` (`timedelta64[us]`) — czas sesji, w którym zarejestrowano sektor 2,
- `Sector3SessionTime` (`timedelta64[us]`) — czas sesji, w którym zarejestrowano sektor 3,
- `SpeedI1` (`float`) — pomiar prędkości w sektorze 1 [km/h] (brak danych podczas czerwonej flagi),
- `SpeedI2` (`float`) — pomiar prędkości w sektorze 2 [km/h] (brak danych podczas czerwonej flagi),
- `SpeedFL` (`float`) — pomiar prędkości na linii mety [km/h] (brak danych podczas czerwonej flagi oraz na okrążeniach, podczas których kierowca zjeżdża do alei serwisowej),
- `SpeedST` (`float`) — pomiar prędkości na najdłuższej prostej lub w innym miejscu o dużej prędkości, zależnie od toru [km/h] (brak danych podczas czerwonej flagi),
- `IsPersonalBest` (`bool`) — flaga wskazująca, czy dane okrążenie jest dotychczasowym najlepszym wynikiem kierowcy. Jeśli następne okrążenie jest szybsze od tego oznaczonego jako najlepsze, prawdopodobnie zostanie ono uznane za nieważne,
- `Compound` (`str`) — nazwa mieszanki opon używanej podczas wydarzenia: SOFT (miękka), MEDIUM (średnia), HARD (twarda), INTERMEDIATE (przejściowa), WET (deszczowa), TEST_UNKNOWN (testowa — nieznana) lub UNKNOWN (nieznana). Poszczególne mieszanki bazowe oznaczone symbolami C1–C5 nie są rozróżniane. Mieszanki typu TEST_UNKNOWN mogą pojawiać się w danych podczas testów przedsezonowych oraz testów opon Pirelli przeprowadzanych w trakcie sezonu,
- `TyreLife` (`float`) — liczba okrążeń przejechanych na danej oponie, w tym okrążeń z innych sesji, jeśli kierowca używa tego samego kompletu,
- `FreshTyre` (`bool`) — na początku stintu opona ma `TyreLife=0`, co oznacza, że jest nowa,
- `Team` (`str`) — nazwa zespołu,
- `LapStartTime` (`timedelta64[us]`) — czas sesji na początku okrążenia,
- `LapStartDate` (`datetime64[us]`) — znacznik czasu na początku okrążenia,
- `TrackStatus` (`str`) — ciąg znaków zawierający numery statusów toru, które wystąpiły w trakcie danego okrążenia,
- `Position` (`float`) — pozycja kierowcy na koniec okrążenia. Wartość przyjmuje postać `NaN` podczas sesji FP1, FP2, FP3, Sprint Shootout i kwalifikacji oraz na okrążeniach, podczas których doszło do wypadku,
- `Deleted` (`optional[bool]`) — wskazuje, że okrążenie zostało anulowane przez sędziów, na przykład z powodu przekroczenia limitów toru. Dane te są dostępne tylko wtedy, gdy wczytano komunikaty dyrekcji wyścigu,
- `DeletedReason` (`str`) — podaje powód anulowania czasu okrążenia. Dane te są dostępne tylko wtedy, gdy wczytano komunikaty dyrekcji wyścigu,
- `FastF1Generated` (`bool`) — oznacza, że okrążenie zostało dodane przez FastF1. W takim przypadku dostępnych jest zazwyczaj bardzo niewiele informacji, a istniejące dane są częściowo interpolowane lub oparte na uzasadnionych założeniach. Mechanizm ten jest stosowany na przykład podczas dodawania niepełnego ostatniego okrążenia dla kierowców, którzy wycofali się z rywalizacji na torze,
- `IsAccurate` (`bool`) — wskazuje, czy czas rozpoczęcia i zakończenia okrążenia jest poprawnie zsynchronizowany z pozostałymi okrążeniami. Nie należy mylić tego z dokładnością samego czasu okrążenia lub czasów poszczególnych sektorów — zakłada się, że istniejące dane pomiarowe są dokładne. Wartość `True` oznacza, że okrążenie przeszło podstawową weryfikację poprawności danych pomiarowych, ale nie gwarantuje ich dokładności. Okrążenia oznaczone jako niedokładne należy traktować ze szczególną ostrożnością, ponieważ mogą zawierać trudne do wykrycia błędy. Aby okrążenie zostało uznane za dokładne, musi spełniać następujące kryteria:
  1. nie jest ani okrążeniem zjazdowym, ani wyjazdowym,
  2. odbywa się w warunkach zielonej lub żółtej flagi (API może mieć problemy z danymi dotyczącymi okrążeń przejechanych za samochodem bezpieczeństwa lub podczas działania wirtualnego samochodu bezpieczeństwa),
   3. nie jest pierwszym okrążeniem po okresie neutralizacji (na pierwszym okrążeniu po zakończeniu neutralizacji wciąż mogą występować problemy związane z samochodem bezpieczeństwa lub wirtualnym samochodem bezpieczeństwa),
  4. ma wartość czasu okrążenia oraz wszystkie czasy sektorów,
  5. suma czasów sektorów zgadza się z czasem okrążenia (jeśli wystąpi błąd spójności danych, zostanie on odnotowany osobno; zazwyczaj nie trzeba się tym przejmować).

Źródło: [Lap Timing Data](https://docs.fastf1.dev/api_reference/timing_data.html)

Podczas kwalifikacji kolumna `Position` jest pusta dla wszystkich kierowców, a `DeletedReason` jest pusta, gdy okrążenie nie zostało anulowane. Braki w danych czasowych wynikają z okrążeń wyjazdowych i zjazdowych.

Braki danych:

| Kolumna | Liczba braków | Przyczyna |
| --- | --- | --- |
| `LapTime` | 104 | np. okrążenie wyjazdowe, zjazdowe, anulowane |
| `PitOutTime` | 204 | kierowca nie był w alei serwisowej |
| `PitInTime` | 204 | kierowca nie był w alei serwisowej |
| `Sector1Time` | 94 | np. okrążenie wyjazdowe, zjazdowe, anulowane |
| `Sector2Time` | 14 | np. okrążenie wyjazdowe, zjazdowe, anulowane |
| `Sector3Time` | 16 | np. okrążenie wyjazdowe, zjazdowe, anulowane |
| `Sector1SessionTime` | 94 | np. okrążenie wyjazdowe, zjazdowe, anulowane |
| `Sector2SessionTime` | 14 | np. okrążenie wyjazdowe, zjazdowe, anulowane |
| `Sector3SessionTime` | 16 | np. okrążenie wyjazdowe, zjazdowe, anulowane |
| `SpeedI1` | 4 | np. okrążenie wyjazdowe, zjazdowe |
| `SpeedI2` | 13 | np. okrążenie wyjazdowe, zjazdowe |
| `SpeedFL` | 91 | np. okrążenie wyjazdowe, zjazdowe |
| `SpeedST` | 13 | np. okrążenie wyjazdowe, zjazdowe |
| `Position` | 295 | w trakcie kwalifikacji kolumna `Position` jest pusta |


Przykładowe dane z kwalifikacji Grand Prix Wielkiej Brytanii:
- 115 okrążeń spełnia kryteria `IsAccurate` (nie są wyjazdowymi ani zjazdowymi i mają komplet czasów itd.),
- Czasy okrążeń są zróżnicowane — od 1:24.303 do 2:33.247.

![alt text](fastest_slowest_comparison.png)

Nie udało się ustalić jednoznacznej przyczyny różnicy. Przeanalizowałem telemetrię najszybszego i najwolniejszego okrążenia oraz wiadomości dyrekcji z okresu rozpoczęcia i zakończenia najwolniejszego okrążenia, ale nie odnotowano żadnego incydentu. Pogoda tego dnia również była dobra. Możliwe wyjaśnienia to okrążenie rozgrzewające — trzecie okrążenie tego kierowcy w sesji — lub większe zagęszczenie ruchu na torze. Nie udało się potwierdzić żadnej z tych hipotez.

> Hamilton jechał kolejno 1:26.431, 2:33.247, 1:25.900. Wolne okrążenie między dwoma szybkimi pasuje do chłodzenia opon lub ładowania baterii, choć to nadal hipoteza.

## Telemetria jednego okrążenia

Wybrałem najszybsze okrążenie z tej sesji: Hamilton, 1:24.303.

Dane telemetryczne składają się z następujących kolumn:

- `Date` (`datetime`) — pełna data i godzina utworzenia tej próbki,
- `SessionTime` (`timedelta`) — czas, który upłynął od rozpoczęcia sesji,
- `DriverAhead` — informacja o kierowcy znajdującym się przed,
- `DistanceToDriverAhead` — dystans do następnego kierowcy,
- `Time` (`timedelta`) — czas,
- `RPM` (`float`) — obroty silnika,
- `Speed` (`float`) — prędkość w km/h,
- `nGear` (`int`) — bieg (od 1 do 8, 0 w przypadku pobytu w pitstopie z wyłączonym silnikiem),
- `Throttle` (`float`) — naciśnięcie pedału gazu w zakresie 0,0–100,0,
- `Brake` (`bool`) — informacja o tym, czy hamulec jest wciśnięty (`false`–`true`),
- `DRS` (`int`) — wskaźnik DRS,
- `Source` (`str`) — informacja o sposobie utworzenia próbki (`car`, `pos`, `interpolation`),
- `Distance` (`float`) — pokonany dystans,
- `RelativeDistance` — względny dystans,
- `Status` (`str`) — flaga informująca, czy samochód znajduje się na torze, czy poza nim,
- `X`, `Y`, `Z` — położenie kierowcy na torze.

| Parametr | Wartość | Car data | Pos data |
| --- | --- | --- | --- |
| Liczba próbek | 735 | 348 | 385 |
| Odstępy | 734 | 347 | 384 |
| Minimalna różnica czasu między próbkami | 1 ms | 200 ms | 201 ms |
| Maksymalna różnica czasu między próbkami | 220 ms | 400 ms | 220 ms |
| Częstotliwość próbkowania | 8,7 Hz | 4,13 Hz | 4,56 Hz |

Przy prędkości 300 km/h (około 83 m/s) częstotliwość 4,13 Hz oznacza około 20 m między próbkami danych samochodu. Maksymalny odstęp 400 ms odpowiada natomiast około 33 m. Z tego powodu bardziej uzasadnione jest zastosowanie siatki co 5–10 m niż co 1 m oraz ostrożne traktowanie wniosków typu „hamował 12 m wcześniej”.

348 próbek źródła `car` i 385 próbek źródła `pos` daje 733 próbki. Łącznie znajduje się ich 735, a brakujące dwie próbki zostały uzupełnione metodą `interpolation`.

Histogram odstępów między próbkami

![alt text](time_interval_hist.png)

## Dystans

W bibliotece FastF1 dystans nie pochodzi bezpośrednio z surowego strumienia danych FIA, lecz jest obliczany numerycznie poprzez całkowanie prędkości w czasie — w metrach od początku wybranego fragmentu lub okrążenia.

Kolumnę `Distance` (wyrażoną w metrach) generuje się za pomocą metody `.add_distance()` (lub automatycznie przy wywołaniu `.get_telemetry()`). Biblioteka przelicza prędkość z km/h na m/s, mnoży ją przez różnicę czasu (Δt) między kolejnymi próbkami telemetrycznymi i sumuje narastająco otrzymane przyrosty drogi.

Na podstawie najszybszych okrążeń Bottasa i Latifiego

![Dystans najszybszych okrążeń Bottasa i Latifiego](fastest_laps_comparison.png)

Bottas przejechał 5844.00 metrów.

Latifi przejechał 5832.61 metrów.

Bottas przejechał o 11.38 metrów więcej niż Latifi.

Długość pełnego okrążenia toru Silverstone w Formule 1 wynosi 5891 metrów (źródło: [Silverstone Circuit](https://pl.wikipedia.org/wiki/Silverstone_Circuit)).

Bottas przejechał o 47 m (około 0,8%), a Latifi o 58 m (około 1,0%) mniej niż wynosi oficjalna długość. Oficjalna długość jest mierzona wzdłuż osi toru, natomiast bolid porusza się po krótszej linii. Dlatego nie cała różnica wynika z błędu całkowania.

Na podstawie pięciu wybranych, zaliczonych okrążeń Bottasa z tej sesji (dane pobrane metodą `get_car_data()`):
- na 2. okrążeniu — 5832,86 m, czyli o 58,14 m mniej niż długość okrążenia (-0,99%),
- na 3. okrążeniu — 5819,06 m, czyli o 71,94 m mniej (-1,22%),
- na 4. okrążeniu — 5839,97 m, czyli o 51,03 m mniej (-0,87%),
- na 7. okrążeniu — 5831,26 m, czyli o 59,74 m mniej (-1,01%),
- na 10. okrążeniu — 5837,07 m, czyli o 53,93 m mniej (-0,92%).

Rozrzut wyników Bottasa w danych `car` wynosi około 21 m.

Na podstawie tych samych okrążeń obliczyłem również ich długości z połączonych danych telemetrycznych pobranych metodą `get_telemetry()`:
- na 2. okrążeniu — 5850,52 m, czyli o 40,48 m mniej niż długość okrążenia (-0,69%),
- na 3. okrążeniu — 5828,94 m, czyli o 62,06 m mniej (-1,05%),
- na 4. okrążeniu — 5843,26 m, czyli o 47,74 m mniej (-0,81%),
- na 7. okrążeniu — 5836,73 m, czyli o 54,27 m mniej (-0,92%),
- na 10. okrążeniu — 5843,49 m, czyli o 47,51 m mniej (-0,81%).


## Tor i warunki

Sesja posiada również informacje o torze, takie jak:

- położenie (`X`, `Y`, `float`),
- numer zakrętu (`Number`, `int`),
- kąt zakrętu (`Angle`, `float`),
- miejsce zakrętu na dystansie okrążenia (`Distance`, `float`).

Dostępne są również informacje o warunkach pogodowych w trakcie sesji:

- `Time` (`timedelta64[us]`) — czas od startu sesji,
- `AirTemp` (`float`) — temperatura powietrza,
- `Humidity` (`float`) — wilgotność,
- `Pressure` (`float`) — ciśnienie,
- `Rainfall` (`bool`) — opady,
- `TrackTemp` (`float`) — temperatura toru,
- `WindDirection` (`int`) — kierunek wiatru,
- `WindSpeed` (`float`) — prędkość wiatru.

## Wydajność

Podczas wielokrotnego ładowania tego samego zbioru danych ponowne załadowanie zajmuje średnio 1,3 s z marginesem 0,2 s.

Pobranie nowej sesji bez logowania zajmuje 18,13 s (Hiszpania 2021). Ponowne załadowanie tych samych danych trwa 1,3 s.

Token wygasa po kilku dniach. Następnie należy zalogować się do konta F1 TV, połączyć konto z biblioteką FastF1 i dopiero wtedy można rozpocząć pobieranie danych do pamięci podręcznej.
