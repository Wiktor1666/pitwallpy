# Etap 1: poznanie danych

Kwalifikacje 70th Anniversary Grand Prix Silverstone

## Sesja i okrążenia
Podczas kwalifikacji przejechano łącznie 270 okrążeń przez 20 kierowców.

Tabela okrążeń ma kolumny 'Time', 'Driver', 'DriverNumber', 'LapTime', 'LapNumber', 'Stint', 'PitOutTime', 'PitInTime', 'Sector1Time', 'Sector2Time', 'Sector3Time', 'Sector1SessionTime', 'Sector2SessionTime', 'Sector3SessionTime', 'SpeedI1', 'SpeedI2', 'SpeedFL', 'SpeedST', 'IsPersonalBest', 'Compound', 'TyreLife', 'FreshTyre', 'Team', 'LapStartTime', 'LapStartDate', 'TrackStatus', 'Position', 'Deleted', 'DeletedReason', 'FastF1Generated', 'IsAccurate' z typem danych string.

Są braki w kolumnach `Position`, `DeletedReason` oraz kolumny zależne od tego, czy okrążenie było wyjazdowe lub zjazdowe, takie jak kolumny o czasach okrążeń, czasach sektorów, czasach w picie. (Na podstawie danych z okrążeń Verstappena).

Flaga IsAccurate oznacza, czy przejechanie danego okrążenia zostało zaliczone (przejechane całe, bez żadnych kar) i na w/w kwalifikacjach 98 okrążeń zaliczono.

Czasy okrązeń są różne, od 1:20+ do nawet 2:40+. Różnice mogą wynikać z paru kwestii, jak na przykład okrążenie wyjazdowe, okreążenie z rozgraniem opon.


## Telemetria jednego okrążenia

## Dystans

## Tor i warunki

## Wydajność

Pobranie sesji trwało minutę 20 sekund, załadowanie z cache trwało milisekundy