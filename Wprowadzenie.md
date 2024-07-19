# Wprowadzenie i Historia
SR0WX to projekt rozpoczęty około 2009 roku przez sq6jnx, w [tym repozytorium](https://github.com/sq6jnx/sr0wx.py) jako automatyczna radioamatorska stacja pogodowa na kształt stacji typu [ATIS](https://pl.wikipedia.org/wiki/ATIS), czyli stacji raportujących dane pogodowe za pomocą syntezatora mowy nadającego na falach radiowych. Program był napisany w języku python w wersji 2.7 i działał na zasadzie rdzenia z modułami. Rdzeń uruchamia poszczególne moduły, które pobierają konkretne informacje z danego źródła, zazwyczaj internetu, konwertują je na sample audio, które później są odtwarzane. Projekt był rozwijany w oryginalnym repozytorium do 2016 roku, jednak miał w sumie tylko moduł informujący o danych pogodowych.

Około roku 2019 projekt zaczął dalej rozwijać sq9atk w [tym repozytorium](https://github.com/sq9atk/sr0wx) i robi to do dzisiaj, dodał bardzo wiele modułów pobierających dane ze źródeł internetowych m.in. o informacjach o propagacji, poziomie promieniowania i wschodach i zachodach słońca, zmienił też dużo w głównym skrypcie.

W okolicy sierpnia 2022 razem z zespołem klubu sp2zie postanowiliśmy reaktywować naszą stację pogodową, która pracowała w roku 2017, była ona zmodyfikowana o moduł pobierający komunikat dla bałtyku, z racji, że stacja pracowała na morzem, okazało się, że stary program z zapisów z tej stacji nie chciał działać na nowym sprzęcie, podjęliśmy decyzję o rozpoczęciu konfiguracji od nowa używając programu sq9atk i niedługo później stacja zaczęła nadawać razem z modułem bałtyckim. W okolicy sierpnia roku 2023 zacząłem pisać pierwszy własny moduł mający wyliczać wschody i zachody słońca za pomocą biblioteki ephem, bez dostępu do internetu. Krótko potem zacząłem tworzyć inne moduły i modyfikować rdzeń aż po jakimś czasie przepisałem z pomocą biblioteki 2to3 cały program na python w wersji 3 i tak do dnia dzisiejszego pisze nowe moduły, modyfikuję stare i dodaje nowe funkcje do rdzenia, a program od niemal dwóch lat pracuje na stacji pogodowej w klubie sp2zie.

# Licencja
Projekt jest na oryginalnej licencji sq6jnx [Apache License 2.0](../blob/master/LICENSE) i zgodnie z artykułem 4 wprowadzone przeze mnie modyfikacje w głównym skrypcie oraz pochodnych można zobaczyć tutaj (TODO), moduły są zakończone znakiem oznaczającym ich autora sq9atk lub sq2ips.

# Pierwsze kroki
Aby postawić własną stację pogodową należy w pierwszej kolejności:
- pobrać i zainstalować ten projekt (TODO),
- skonfigurować rdzeń (TODO),
- skonfigurować moduły (TODO),
- opcjonalnie skonfigurować cron (TODO) aby program uruchamiał się automatycznie,
- podłączyć radio (TODO)