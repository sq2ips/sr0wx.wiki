Moduł [`meteoalert_sq2ips`](../blob/master/modules/meteoalert_sq2ips.py) pobiera dane o zagrożeniach meteorologicznych (meteo) i hydrologicznych (hydro) ze strony [meteo.imgw.pl](https://meteo.imgw.pl/dyn/index.html#osmet=true&oshyd=true&pronieb=false&roadwarn=false&pnzh=false&model=alaro4k0). Informacje dotyczą silnego wiatru, burz, gradu, oblodzenia, suszy hydrologicznej, wezbrania w rzekach i innych, ich lista jest na stronie po wciśnięciu F1. Ostrzerzenia dotyczą poszczególnych powiatów, a w przypadku ostrzeżeń hydro [zlewni](https://pl.wikipedia.org/wiki/Zlewnia).

# Parametry konfiguracji
- `service_url` - adres, z którego pobierane są dane
- `city_id` - lista id miast dla których mają być pobierane ostrzeżenia meteo
- `start_message` - sampel początkowy
- `hydronames` - lista zlewni dla których mają być pobierane ostrzeżenia hydro
- `short_validity` - parametr ustawiający sposób wymowy daty ważności ostrzeżenia

# Konfiguracja regionu
Aby ustawić region ostrzerzeń 