Moduł [`imgw_podest_sq2ips`](../blob/master/modules/imgw_podest_sq2ips.py) pobiera dane o przekroczeniach stanów rzek z [hydro.imgw.pl](https://hydro.imgw.pl/). Obsługiwane stany rzek to stany ostrzegawcze, stany alarmowe oraz stany poniżej minimum okresowego. Dane dotyczą pojedynczych wodowskazów lub takich z poszczegulnych [zlewni](https://pl.wikipedia.org/wiki/Zlewnia).

# Parametry konfiguracji
- `service_url` - adres, z którego pobierane są dane
- `wodowskazy` - lista używanych wodowskazów
- `zlewnie` - lista zlewni
- `use_outdated` - czy przetwarzać również wodowskazy ze zdezaktualizowanymi danymi
- `read_level` - czy dodawać dane o aktualnym poziomie rzeki
- `read_diff_level` - czy dodawać dane o wartości przekroczenia danego poziomu
- `custom_rivers` - nieregularne nazwy rzek
- `custom_names` - nieregularne nazwy wodowskazów

# Konfiguracja wodowskazów
Aby ustawić zlewnie należy skorzystać ze skryptu [`imgw_podest_getid.py`](./Skrypty%3A-imgw_podest_getid)

Z powodu bardzo dużej ilości wodowskazów, ich nazwy nie są domyślne w słowniku, trzeba je wygenerować z użyciem skryptu [`imgw_podest_get_samples.py`](Skrypty%3A-imgw_podest_get_samples).