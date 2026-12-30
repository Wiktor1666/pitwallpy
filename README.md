# pitwallpy
PitwallPy: Automatyczna analiza telemetrii F1 (źródło danych: wyłącznie FastF1) z kwantyfikacją niepewności.

**Cel:** nie rysować porównań (to robią już przykłady z galerii FastF1), tylko automatycznie wskazywać, gdzie i dlaczego jeden kierowca był szybszy od drugiego, i oceniać, na ile można temu ufać.

**Wyróżnik:** wiarygodna delta czasu (wbudowana `fastf1.utils.delta_time` była od wersji 3.0.0 oznaczona jako przestarzała i niedokładna, a w 3.9.0 została usunięta) oraz niepewność w każdym wniosku.

**Wymaganie dotyczące danych:** od FastF1 3.9.0 pobieranie danych wymaga logowania kontem F1TV (Access lub wyższy plan). Projekt używa logowania przez przeglądarkę (`fastf1.set_auth_method("browser")`); token wygasa po ok. 4 dniach. Dane logowania nigdy nie trafiają do kodu ani do repozytorium.