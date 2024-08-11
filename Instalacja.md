# Wstęp
## Język programu i system operacyjny
Program jest napisany w całości w języku python w wersji 3, jest to język interpretowany, więc ten program w teorii powinien działać na każdym systemie operacyjnym, który posiada interpreter pythona. W praktyce jednak jest on dedykowany na Linux'a, i na tym systemie jest też testowany i tylko dla niego jest instrukcja instalacji. Windows nie za bardzo nadaje się do takiej stacji automatycznej, szczególnie, jeżeli ma ona działać 24/7.

## Sprzęt
Do postawienia stacji na stałe polecam jakiś mały komputer np. Raspberry Pi, albo terminal np. starszy dell Wyse, nie jest bardzo wydajny ale do stacji nie jest potrzebna jakaś ogromna moc obliczeniowa a na plus to, że jest w miarę tani. Ważne aby taki komputer miał kartę dźwiękową.

## Radio i nadawanie
Do komputera przez kabel audio należy podłączyć radio, zrobienie tego zazwyczaj ogranicza się do znalezienia złącza, do którego można podłączyć interfejs, ewentualnie przez konwerter podłączyć się do wejścia mikrofonowego.

Uruchamianie nadajnika w zależności od konkretnego urządzenia zazwyczaj sprowadza się do podania stanu wysokiego bądź niskiego na jeden z pinów. W przypadku Raspberry Pi można to zrobić za pomocą GPIO, w przypadku komputera można skorzystać z sygnału RTS lub CTS portu RS-232 a jeżeli ten takowego nie posiada można użyć konwertera USB-UART, który też ma te sygnały.

## Przed rozpoczęciem
Na wstępie zaznaczam, że instalacji programu jak i jego konfiguracja nie jest graficzna, trzeba operować w konsoli ale nie jest to trudne, a tutaj postaram się opisać instrukcję krok po kroku. W przypadku problemów polecam w pierwszej kolejności skorzystać z wyszukiwarki internetowej, a jeżeli to nie pomoże zawsze można napisać do mnie.

# Instalacja i konfiguracja systemu Linux
Cała instalacja jak i praca może odbyć się w konsoli, tak jest prościej i interfejs graficzny nie będzie konsumował dodatkowych zasobów.

## Instalacja systemu i dostęp do konsoli

Przed instalacją samego programu należy zainstalować system Linux. Jeżeli system jest już wgrany można pominąć ten krok.

### Raspberry Pi

W przypadku Raspberry Pi najlepiej skorzystać z Imagera aby wgrać system na kartę SD, można to zrobić tak, aby nie było potrzeby podłączanie ekranu czy klawiatury czyli aby do urządzenia łączyć się zdalnie za pomocą ssh, jak to zrobić dobrze opisane jest [tutaj](https://medium.com/@bezzam/setting-up-a-raspberry-pi-without-a-monitor-headless-9a3c2337f329). Są jednak drobne zastrzeżenia, przy wybieraniu systemu zdecydowanie polecam wersję  Raspberry Pi OS Lite, czyli taką bez interfejsu graficznego, gdyż nie będzie on potrzebny.
Po ustawieniu hasła WIFI (chyba, że jest opcja podłączenia kabla sieciowego), hasła użytkownika, strefy czasowej itp. można wgrać obraz na kartę.
Teraz można przejść do [Połączenie po SSH](./Instalacja#po%C5%82%C4%85czenie-po-ssh)
***
### Inny komputer

Na każdym innym komputerze polecam zainstalować [debiana](https://www.debian.org/), jest uniwersalny, prosty w instalacji oraz użytkowaniu i dość stabilny. Tutaj jest [instrukcja instalacji](https://wiki.debian.org/DebianInstallPolish), polecam wersję "Network install". Uwaga, dla uproszczenia instalacji najlepiej instalować system na całym dysku co wiąże się z usunięciem wszystkich zapisanych tak wcześniej danych. Podczas instalacji gdy pojawi się pytanie i wybranie dodatkowych składników do zainstalowania polecam zaznaczyć tylko podstawowe narzędzia i SSH

#### Po Instalacji
Gdy instalacja dobiegnie końca a komputer się zresetuje powinien pojawić się komunikat\
`Debian GNU/Linux 12 (nazwa komputera) tty1
(nazwa komputera) login: `
Należy zalogować się tu wpisać nazwę użytkownika oraz hasło jakie zostały ustawione podczas instalacji. Po logowaniu pokarze się komunikat powitalny a niżej tak zwany prompt, do którego będzie można wpisywać komendy.

#### WIFI
Jeżeli komputer nie ma możliwości podłączenia przewodowego do sieci a ma kartę wifi można podłączyć się do internetu używając:
```bash
nmtui
```
Aby sprawdzić czy internet działa można wpisać:
```bash
ping 8.8.8.8
```
po wyświetleniu kilku linijek można zatrzymać test kombinacją Ctrl+C.\
Jeżeli komenda zwróciła mniej więcej takie dane:\
![2024-07-20_12-24](https://github.com/user-attachments/assets/0fdd7025-aeca-49e8-8088-4e1a45f93c9a)\
znaczy to, że internet działa.


#### Konfiguracja ssh

Warto też po instalacji skonfigurować ssh, czyli zdalny dostęp do konsoli, dzięki niemu nie będą potrzebne żadne peryferia po zainstalowaniu i skonfigurowaniu. Jeżeli SSH nie zostało zainstalowane w poprzednim kroku trzeba to zrobić ręcznie.
Aby sprawdzić czy SSH jest zainstalowane można wpisać komendę:
```bash
sudo systemctl status sshd
```
jeżeli pojawi się taki komunikat:
`Unit sshd.service could not be found.`
znaczy to, że ssh nie jest zainstalowane, można to zmienić wpisując:
```bash
sudo apt install openssh-server
```
po potwierdzeniu ssh zostanie zainstalowane.
jeżeli przy wpisywaniu komendy `sudo systemctl status sshd` w polu Active: było coś innego niż `active (running)` należy włączyć usługe SSH, można to zrobić komedną:
```bash
sudo systemctl enable --now sshd.service
```

Ważne jeszcze aby sprawdzić adres ip komputera:
```bash
ip route
```
wyświetli się tekst, podobny do tego:\
![2024-07-20_12-31](https://github.com/user-attachments/assets/c3fedc11-2d35-4337-bfe5-218622f3e265)\
W linijce z początkiem default na końcu jest adres ip, w tym przypadku 192.168.8.103.

## Połączenie po SSH
Teraz gdy system jest zainstalowany są dwie opcje, można albo całą konfiguracje przeprowadzić poprzez ekran i klawiaturę podłączoną do komputera albo skorzystać z ssh i połączenia zdalnego. Tutaj opiszę jak zrobić to z użyciem ssh, użycie konsoli na komputerze jest analogiczne. Do konsoli w przypadku braku interfejsu graficznego można się dostać tak jak w punkcie Po instalacji.

Aby połączyć się przez ssh na komputerze z Windowsem można użyć [PyTTY](https://www.putty.org/), albo komendy ssh w cmd. W przypadku Linuxa można użyć komendy ssh. W przypadku Raspberry Pi można użyć nazwy hosta ustawionej w konfiguracji Imagera, domyślnie *raspberrypi.local*. W przypadku innego komputera należy skożystać z uzywkanego w punkcie **konfiguracja ssh** adresu ip. W PuTTY po wpisaniu adresu i portu 22, po upewnieniu się, że zaznaczone jest SSH można wybrać Open. Otworzy się okno konsoli, w którym należy wpisać skonfigurowaną wcześniej nazwę użytkownika i hasło. Jeżeli wszystko zadziałało powinien pokazać się komunikat powitalny a następnie zielony prompt.

# Instalacja projektu

## Potrzebne pakiety
Przed instalacją projektu należy zainstalować potrzebne pakiety, głównie interpreter python i jego biblioteki.

Najpierw należy wykonać aktualizację:
```bash
sudo apt update && sudo apt upgrade
```

Teraz warto usunąć ewentualne pozostałości po pythonie w wersji 2:
```bash
sudo apt purge -y python2.7-minimal
```

Następnie instalacja potrzebnych narzędzia i programów:
```bash
sudo apt install git ffmpeg python3 python3-pip nano
```

## Pobieranie projektu
Teraz należy przejść do katalogu, w którym ma być zainstalowany projekt, może być to np katalog domowy. będą tu dwa katalogi: `sr0wx/` czyli sam program oraz `logs/` czyli logi programu.

Następnie należy sklonować repozytorium:
```bash
git clone https://github.com/sq2ips/sr0wx.git
```

utworzyć katalog logów:
```bash
mkdir -p logs/pogoda/
```
ustawienia nazw katalogów logów można zmienić tak (TODO).

Teraz należy wejść do wcześniej sklonowanego repozytorium:
```bash
cd sr0wx
```

następnie pobrać pod-moduły:
```bash
git submodule update --init --recursive
```

## Biblioteki pythona

Dalej należy sprawdzić czy apt zarządza bibliotekami pythona:
```
pip3 install --upgrade pip
```

Jeżeli komenda zwróci błąd "error: externally-managed-environment" należy zainstalować biblioteki z apt:
- ```sudo apt install python3-socketio python3-socketio-client python3-websocket python3-websockets python3-urllib3 python3-tqdm python3-tz python3-ephem python3-bs4 python3-pil python3-serial python3-numpy python3-pygame python3-importlib-metadata python3-dotenv python3-coloredlogs```
- W przypadku używania Raspberry Pi i potrzeby użycia PTT przez GPIO należy zainstalować też: ```sudo apt install python3-rpi.gpio```

Jeżeli nie:
- Należy zainstalować potrzebne biblioteki z pliku za pomocą pip: ```pip3 install -r requirements.txt```
- lub w przypadku używania Raspberry Pi i potrzeby użycia PTT przez GPIO: ```pip3 install -r requirements-rpi.txt```

## .env

Do uruchomienia programu potrzebny jest plik .env, w którym znajduje się część konfiguracji, głównie klucze API, można skopiować przykładowy plik komendą:
```bash
cp .env.example .env
```

## pierwsze uruchomienie

Teraz program jest gotowy do testowego uruchomienia, można je wykonać komendą:

```bash
python3 sr0wx.py
```

Jeżeli wszystko zostało zainstalowane poprawnie na początku powinien pojawić się taki komunikat:

![2024-08-03_16-51](https://github.com/user-attachments/assets/aea17842-25ed-44b8-bcf9-6ca88cd48f21)

Oznacza on, że program został uruchomiony, plik konfiguracyjny i moduły zaimportowane i, że rozpocznie się uruchamianie modułów.

Dalej zaczną się uruchamiać moduły, parametr multiprocessing (TODO) powoduje, że uruchomią się wszystkie na raz.

![2024-08-03_16-55](https://github.com/user-attachments/assets/94bab910-f495-4f12-97ac-44fbba6924d6)

Dalej będzie widać jak wszystkie moduły pobierają i przetwarzają dane a gdy skończą wyświetli się taka informacja:

![2024-08-03_16-57](https://github.com/user-attachments/assets/64d6de4a-ce10-4384-b331-471e35600876)

Oznacza ona, które moduły zostały uruchomione poprawnie, a które nie, tutaj widać, że dwa moduły zwróciły błąd, ponieważ nie zostały jeszcze ustawione klucze API w pliku .env. Po nieudanym uruchomieniu jest uruchamiany moduł awaryjny, sygnalizowany napisem `auxilary:`.

Następnie zostaną załadowane do pamięci sample oraz zacznie się ich odtwarzanie:

![2024-08-03_17-01](https://github.com/user-attachments/assets/e22db60a-88df-4353-8f6e-4e58332e38d7)

Teraz w głośniku powinno być słychać komunikat, gdy ten się skończy zostanie wyświetlony komunikat:

![2024-08-03_17-02](https://github.com/user-attachments/assets/fcc19227-6969-4ae0-8d6c-b418ec7deb75)

Następnie program skończy działanie.

# Następnie można przejść do [Konfiguracji](Konfiguracja)