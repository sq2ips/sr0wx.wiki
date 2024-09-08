W pliku .env składowana jest reszta konfiguracji rdzenia czyli początkowy i końcowy komunikat, a także klucze API, do niektórych modułów. Domyślnie w repozytorium  nie ma pliku `.env`, można skorzystać z pliku przykładowego `.env.example`.

Zawartość pliku env wygląda tak:
```
AIRLY_KEY=
OPENWEATHER_KEY=
METEOSTATION_IP=
MAP_CALL=TEST
MAP_LAT=00.0000000
MAP_LON=00.0000000
MAP_INFO="TEST"
MAP_INFO_BALTYK="TEST"
```

- `AIRLY_KEY` - klucz API do modułu airly_sq9atk.py()
- `OPENWEATHER_KEY` - klucz API do modułu openweather_sq9atk.py()
- `METEOSTATION_IP` - lista adresów IP stacji meteo do modułu meteostation_sq2ips.py()
- `MAP_CALL` - znak wysyłany na mapę przez moduł activity_map.py()
- `MAP_LAT`,`MAP_LON` - szerokość i długość geograficzna markeru wysyłanego na mapę przez modułu activity_map.py()
- `MAP_INFO` - dodatkowe informacje wysyłane na mapę przez moduł activity_map.py()
- `MAP_INFO_BALTYK` - tak samo jak `MAP_INFO` tylko w przypadku używania pliku `config_baltyk.py`