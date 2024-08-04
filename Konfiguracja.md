Cała konfiguracja jest przechowywana w pliku config.py oraz .env, wyróżnia się konfigurację:
- rdzenia, czyli tego jak ma pracować główny skrypt i jakie ma używać moduły
- modułów czyli ustawienia parametrów takich jak współrzędne, id miasta i inne, dla każdego modułu osobno.

Większość konfiguracji rdzenia znajduje się w pliku config.py, dokładny opis wszystkich parametrów jest tutaj().

# .env

W pliku .env składowana jest reszta konfiguracji rdzenia czyli początkowy i końcowy komunikat, a także klucze API, do niektórych modułów. Domyślnie w repozytorium  nie ma pliku `.env`, można skorzystać z pliku przykładowego `.env.example`.

Zawartość pliku env wygląda tak:
```
HELLO_MSG=_,tu_eksperymentalna_automatyczna_stacja_pogodowa,sr0wx
GOODBYE_MSG=_,tu_sr0wx,kolejny_komunikat,_,beep2
GOODBYE_MSG=_,beep2
GOODBYE_MSG_BALTYK=_,tu_sr0wx,beep2

AIRLY_KEY=
OPENWEATHER_KEY=
METEOSTATION_IP=
MAP_CALL=TEST
MAP_LAT=00.0000000
MAP_LON=00.0000000
MAP_INFO="TEST"
MAP_INFO_BALTYK="TEST"
```
- `HELLO_MSG` to sample odtwarzane na początku komunikatu, aby je zmienić należy wygenerować własne sample np. znak. Oddzielane są przecinkiem.
- `GOODBYE_MSG` - podobnie jak `HELLO_MSG` tylko na końcu komunikatu
- `HELLO_MSG_BALTYK` - tak samo jak `HELLO_MSG` tylko w przypadku prognozy dla Bałtyku używającej pliku `config_baltyk.py`
- `GOODBYE_MSG_BALTYK` - tak samo jak `HELLO_MSG_BALTYK` tylko na końcu komunikatu
- `AIRLY_KEY` - klucz API do modułu airly_sq9atk.py()
- `OPENWEATHER_KEY` - klucz API do modułu openweather_sq9atk.py()
- `METEOSTATION_IP` - lista adresów IP stacji meteo do modułu meteostation_sq2ips.py()
- `MAP_CALL` - znak wysyłany na mapę przez moduł activity_map.py()
- `MAP_LAT`,`MAP_LON` - szerokość i długość geograficzna markeru wysyłanego na mapę przez modułu activity_map.py()
- `MAP_INFO` - dodatkowe informacje wysyłane na mapę przez moduł activity_map.py()
- `MAP_INFO_BALTYK` - tak samo jak `MAP_INFO` tylko w przypadku używania pliku `config_baltyk.py`