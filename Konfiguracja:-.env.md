W pliku .env składowana jest reszta konfiguracji rdzenia czyli początkowy i końcowy komunikat, a także klucze API, do niektórych modułów. Domyślnie w repozytorium  nie ma pliku `.env`, można skorzystać z pliku przykładowego `.env.example`.

Zawartość pliku env wygląda tak:
```
AIRLY_KEY=
OPENWEATHER_KEY=
METEOSTATION_IP=
```

- `AIRLY_KEY` - klucz API do modułu airly_sq9atk.py()
- `OPENWEATHER_KEY` - klucz API do modułu openweather_sq9atk.py()
- `METEOSTATION_IP` - lista adresów IP stacji meteo do modułu meteostation_sq2ips.py()