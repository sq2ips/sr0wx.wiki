# Moduły
Moduły danych to poszczególne programy znajdujące się w katalogu modules/ pobierające konkretną informację ze źródła, zazwyczaj internetowego, przetwarzające ją i zwracające komunikat jako listę sampli do odtworzenia. Każdy plik modułu zawiera klasę będącą klasą podrzędną klasy `SR0WXModule`, musi zawierać ona także funkcję `get_data()`, poprzez konstruktor przekazywany jest jej moduł językowy (TODO) oraz jej parametry konfiguracyjne takie jak adres url. Klasa ta jest konstruowana przez plik config.py (TODO) a potem importowana przez rdzeń, który uruchamia funkcję `get_data()` i dalej przetwarza otrzymany komunikat.
# format zwrotny
Funkcja get_data() zwraca komunikat w formie hasha:
```python
{
   "message":wiadomość,
   "source":źródło
}
```
gdzie message to komunikat wygenerowany przez moduł a source to źródło danych np. IMGW, które jest odtwarzane na końcu komunikatu o ile zostanie ustawiony parametr `read_sources_msg` w pliku `config.py` (TODO).

# Nazewnictwo
Przyjeło się, że nazwy modułów składają się z dwóch części nazwy i autora. W projekcie znajdują się na razie moduły autorstwa sq9atk i sq2ips.
Nazwa pliku modułu jest pisana małymi literami z `_` jako spacjami np. `time_sq2ips.py`, nazwa klasy modułu używa dużych liter bez spacji np. `TimeSq2ips` natomiast instancje klas w pliku `config.py` (TODO) nazywa się tylko małymi literami np. `timesq2ips`.

# Przykład
Moduł time_sq2ips.py ma zwracać aktualną godzinę w formacie:
"raport_meteorologiczny z_godziny <godzina>"
jego funkcja `get_data()` sprawdza czas używając biblioteki datetime, np. 12:00, następnie konwertuje ją na słowa z użyciem modułu językowego np. dwónasta zero-zero. I tak zwracanym komunikatem modułu jest:
```python
{
   "message":"raport_meteorologiczny z_godziny dwunasta zero-zero",
   "source":""
}
```

lista wszystkich modułów:
* activity_map.py
* airly_sq9atk.py
* air_pollution_sq9atk.py
* baltyk_sq2ips.py
* calendar_sq2ips.py
* calendar_sq9atk.py
* fires_sq2ips.py
* geo_magnetic_sq9atk.py
* imgw_podest_sq2ips.py
* meteoalert_sq2ips.py
* meteo_sq9atk.py
* meteostation_sq2ips.py
* meteo_yr_sq2ips.py
* openweather_sq9atk.py
* propagation_sq2ips.py
* propagation_sq9atk.py
* radioactive_sq2ips.py
* radioactive_sq9atk.py
* spaceweather_sq2ips.py
* time_sq2ips.py
* vhf_tropo_sq9atk.py