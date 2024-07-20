# Wstęp
## Język programu i system operacyjny
Program jest napisany w całości w języku python w wersji 3, jest to język interpretowany, więc ten program w teorii powinien działać na każdym systemie operacyjnym, który posiada interpreter pythona. W praktyce jednak jest on dedykowany na Linux'a, i na tym systemie jest też testowany i tylko dla niego jest instrukcja instalacji. Windows nie za bardzo nadaje się do takiej stacji automatycznej, szczególnie, jeżeli ma ona działać 24/7.

## Sprzęt
Do postawienia stacji na stałe polecam jakiś mały komputer np. Raspberry Pi, albo terminal np. starszy dell Wyse, nie jest bardzo wydajny ale do stacji nie jest potrzebna jakaś ogromna moc obliczeniowa a na plus to, że jest w miarę tani. Ważne aby taki komputer miał kartę dźwiękową. Dla komputerów innych niż Raspberry Pi polecam zainstalować [debiana](https://www.debian.org/), jest uniwersalny, prosty w instalacji i użytkowaniu i dość stabilny.

## Radio i nadawanie
Do komputera przez kabel audio należy podłączyć radio, zrobienie tego zazwyczaj ogranicza się do znalezioenia złącza, do którego można podłączyć interfejs, ewentualnie przez konwerter podłączyć się do wejścia mikrofonowego.

Uruchamianie nadajnika w zależności od konkretnego urządzenia zazwyczaj sprowadza się do podania stanu wysokiego bądź niskiego na jeden z pinów. W przypadku Raspberry Pi można to zrobić za pomocą GPIO, w przypadku komputera można skorzystać z sygnału RTS lub CTS portu RS-232 a jeżeli ten takowego nie posiada można użyć konwertera USB-UART, który też ma te sygnały.

## Przed rozpoczęciem
Na wstępie zaznaczam, że instalacji programu jak i jego konfiguracja nie jest graficzna, trzeba operować w konsoli ale nie jest to trudne, a tutaj postaram się opisać instrukcję krok po kroku. W przypadku problemów polecam w pierwszej kolejności skorzystać z wyszukiwarki internetowej, a jeżeli to nie pomoże zawsze można napisać do mnie.

# Instalacja
Cała instalacja jak i praca może odbyć się w konsoli, tak jest prościej i interfejs graficzny nie będzie konsumował dodatkowych zasobów.

## Instalacja systemu i dostęp do konsoli

Przed instalacją samego programu należy zainstalować system Linux. Jeżeli system jest już wgrany można pominąć ten krok.

### Raspberry Pi

W przypadku Raspberry Pi najlepiej skorzystać z Imagera aby wgrać system na kartę SD, można to zrobić tak, aby nie było potrzeby podłączanie ekranu czy klawiatury czyli aby do urządzenia łączyć się zdalnie za pomocą ssh, jak to zrobić dobrze opisane jest [tutaj](https://medium.com/@bezzam/setting-up-a-raspberry-pi-without-a-monitor-headless-9a3c2337f329). Są jednak drobne zastrzeżenia, przy wybieraniu systemu zdecydowanie polecam wersję  Raspberry Pi OS Lite, czyli taką bez interfejsu graficznego, gdyż nie będzie on potrzebny.
Po ustawieniu hasła WIFI (chyba, że jest opcja podłączenia kabla sieciowego), hasła użytkownika, strefy czasowej itp. można wgrać obraz na kartę.
Ważne aby komputer, z którego będziemy chcieli się łączyć był podłączony do tej samej sieci co Raspberry Pi.
Teraz trzeba się połączyć przez ssh, aby to zrobić w komputerze z Windowsem można użyć [PyTTY](https://www.putty.org/), albo komendy ssh w cmd. W przypadku Linuxa mozna użyć komendy ssh. Można użyć nazwy hosta ustawionej w konfiguracji, domyślnie *raspberrypi.local*. W PuTTY po wpisaniu adresu i portu 22, po upewnieniu się, że zaznaczone jest SSH można wybrać Open. Otworzy się okno konsoli, w którym należy wpisać nazwę urzytkownika i hasło z konfiguracji. Jeżeli wszystko zadziałało powinien pokazać się komunikat powitalny a następnie zielony prompt.

### Inny komputer

