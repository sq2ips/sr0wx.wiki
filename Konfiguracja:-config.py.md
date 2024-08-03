Plik config.py jest głównym plikiem konfiguracyjnym całego programu, składowane są tu ustawienia rdzenia jak i wszystkich modułów.

# Sekcje
Plik składa się z sekcji konfigurujących poszczególne elementy
## Rdzeń
Tutaj składowana jest konfiguracja rdzenia
### Logger
Konfiguracja loggera składa się ze zmiennej `dict_log_config`, która zawiera konfigurację loggera w postaci hasha, która jest czytana przez funkcję `logging.config.dictConfig` w funkcji `setup_logging` w pliku `sr0wx.py`.
### .env
W tej sekcji nie ustawia się żadnych parametrów, importuje ona je natomiast z pliku .env (TODO)
### Konfiguracja ogólna
Tutaj znajduje się główna konfiguracja rdzenia, tutaj jest lista parametrów wraz z ich znaczeniem:
Parametr | typ | funkcja
--- | --- | ---
`ctcss_tone` | float | częstotliwość nadawanego tonu CTCSS np. `67.0`, w przypadku `None` jest wyłączony
`ctcss_volume` | int | głośność tonu CTCSS
`serial_port` | string | Port szeregowy używany do PTT np. `/dev/ttyUSB0`, w przypadku `None` PTT przez port szeregowy jest wyłączone
`serial_baud_rate` | int | baudrate portu szeregowego
`serial_signal` | string | sygnał używany do uruchomienia PTT, wspierane opcje to `DTR` lub `DTR`
`rpi_pin` | string | pi używany do załączania PTT w przypadku Raspberry Pi, w przypadku `None` PTT przez GPIO jest wyłączone
