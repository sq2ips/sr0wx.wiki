# Wprowadzenie i Historia
SR0WX to projekt rozpoczęty około 2009 roku przez sq6jnx, w [tym repozytorium](https://github.com/sq6jnx/sr0wx.py) jako automatyczna radioamatorska stacja pogodowa na kształt stacji typu [ATIS](https://pl.wikipedia.org/wiki/ATIS), czyli stacji raportujących dane pogodowe za pomocą syntezatora mowy nadającego na falach radiowych. Program był napisany w języku python w wersji 2.7 i działał na zasadzie rdzenia z modułami. Rdzeń uruchamia poszczególne moduły, które pobierają konkretne informacje z danego źródła, zazwyczaj internetu, konwertują je na sample audio, które później są odtwarzane. Projekt był rozwijany w oryginalnym repozytorium do 2016 roku, jednak miał w sumie tylko moduł informujący o danych pogodowych.

Około roku 2019 projekt zaczął dalej rozwijać sq9atk w [tym repozytorium](https://github.com/sq9atk/sr0wx) i robi to do dzisiaj, dodał bardzo wiele modułów pobierających dane ze źródeł internetowych m.in. o informacjach o propagacji, poziomie promieniowania i wschodach i zachodach słońca, zmienił też dużo w głównym skrypcie. Opis jego projektu można znaleźć [tutaj](https://vhf.com.pl/stacja-pogodowa-sr0wx-py), utrzymuje on też [mapę stacji sr0wx](https://wx.vhf.com.pl/)

W okolicy sierpnia 2022 razem z zespołem klubu sp2zie postanowiliśmy reaktywować naszą stację pogodową, która pracowała w roku 2017, była ona zmodyfikowana o moduł pobierający komunikat dla bałtyku, z racji, że stacja pracowała na morzem, okazało się, że stary program z zapisów z tej stacji nie chciał działać na nowym sprzęcie, podjęliśmy decyzję o rozpoczęciu konfiguracji od nowa używając programu sq9atk i niedługo później stacja zaczęła nadawać razem z modułem bałtyckim. W okolicy sierpnia roku 2023 zacząłem pisać pierwszy własny moduł mający wyliczać wschody i zachody słońca za pomocą biblioteki ephem, bez dostępu do internetu. Krótko potem zacząłem tworzyć inne moduły i modyfikować rdzeń aż po jakimś czasie przepisałem z pomocą biblioteki 2to3 cały program na python w wersji 3 i tak do dnia dzisiejszego pisze nowe moduły, modyfikuję stare i dodaje nowe funkcje do rdzenia, a program od niemal dwóch lat pracuje na stacji pogodowej w klubie sp2zie.

# Licencja
Projekt jest na oryginalnej licencji sq6jnx [Apache License 2.0](../blob/master/LICENSE) i zgodnie z artykułem 4 wprowadzone przeze mnie modyfikacje w głównym skrypcie oraz pochodnych można zobaczyć tutaj (TODO), moduły są zakończone znakiem oznaczającym ich autora sq9atk lub sq2ips.

# Słownik pojęć
Oto słownik używanych w tym programie jak i kodzie pojęć
- rdzeń, główny skrypt - program sr0wx.py będący głównym programem uruchamiającym wszystkie moduły a następnie łączącym zwrócony przez nie tekst w jeden komunikat a następnie je odtwarzającym,
- moduł (danych), poszczególny program znajdujący się w katalogu modules/ pobierający dane o wybranym parametrze pobieranym ze źródła zazwyczaj sieciowego, który jest uruchamiany przez rdzeń
- sampel, fraza, słowo - pojedynczy plik dźwiękowy zlokalizowany w module językowym będący jednym słowem czasami ich grupą, z których składają się zwrócony przez moduł komunikat.
- znak - unikalny radioamatorski znak wywoławczy zdobywany po otrzymaniu [amatorskiego pozwolenia radiowego](https://bip.uke.gov.pl/jak-uzyskac-rezerwacje--pozwolenie--zezwolenie-tresc/pozwolenia-amatorskie,6,0.html)

# Pozwolenie
Aby bezobsługowa stacja automatyczna mogła nadawać na paśmie amatorskim, na które przeznaczony jest ten program (chociaż nic nie zabrania używania go na paśmie PMR czy CB) należy posiadać pozwolenie radiowe kategorii 5, punkt *Pozwolenie kategorii 5* w [tym artykule](https://bip.uke.gov.pl/jak-uzyskac-rezerwacje--pozwolenie--zezwolenie-tresc/pozwolenia-amatorskie,6,0.html)

# Pierwsze kroki
Aby postawić własną stację pogodową należy w pierwszej kolejności:
- znaleźć komputer z Linuxem następnie [pobrać i zainstalować](Instalacja) ten projekt,
- [skonfigurować rdzeń](./Konfiguracja:-config.py#rdze%C5%84),
- [skonfigurować moduły](./Konfiguracja:-config.py#modu%C5%82y),
- opcjonalnie skonfigurować cron (TODO) aby program uruchamiał się automatycznie,
- podłączyć radio (TODO)