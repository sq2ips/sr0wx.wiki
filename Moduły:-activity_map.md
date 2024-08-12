Moduł [`activity_map`](../blob/master/modules/activity_map.py) nie pobiera żadnych danych, wysyła jedynie marker na mapę stacji pod adresem wx.vhf.com.pl.
![2024-07-26_14-30](https://github.com/user-attachments/assets/91a377b2-5ccb-48af-8d90-fb734e0952fb)
Parametry konfiguracji modułu:
- `service_url` - storna, na którą mają być wysłane dane
- `callsign` - znak stacji [ustawiany w pliku .env](./Konfiguracja#env)
- `lattitude` - szerokość geograficzna markera [ustawiany w pliku .env](./Konfiguracja#env)
- `longitude` - długość geograficzna markera [ustawiany w pliku .env](./Konfiguracja#env)
- `above_sea_level` - wysokość na poziomem morza (w metrach)
- `above_ground_level` - wysokość nad poziomem gruntu (w metrach)
- `station_range` - promień zasięgu (w kilometrach)
- `additional_info` - dodatkowe informacje wysyłane na mapę [ustawiane w pliku .env](./Konfiguracja#env)