Skrypt [`imgw_podest_getid`](../blob/master/scripts/imgw_podest_getid.py) jest używany do wygenerowania id zlewni/wodowskazów do modułu [`imgw_podest_sq2ips`](./Moduły:-imgw_podest_sq2ips). Dane są pobierane z [hydro.imgw.pl](https://hydro.imgw.pl/).

# Parametry
Listę parametrów można wyświetlić podając parametr -h:
```bash
python3 imgw_podest_getid.py -h
```

# Wygenerowanie id
Parametry konfiguracji obejmują zlewnie i wodowskazy. Można podać je jednocześnie, program pobiera dane ze wszystkich wodowskazów w zlewni a następnie z poszczególnych wodowskazów.
## Zlewnia
Aby wygenerować id zlewni należy użyć parametru `-z` (nazwa miasta należy zmienić na nazwę miasta/miejscowości, która leży w danej zlewni):
```bash
python3 imgw_podest_sq2ips.py -z "nazwa miasta"
```
Program zwróci w każdej linii kolejną znalezioną zlewnie w formacie: Nazwa miasta, nazwa powiatu, nazwa zlewni, id zlewni.
Id zlewni należy wpisać do listy `zlewnie` w [konfiguracji modułu imgw_podest_sq2ips](./Modu%C5%82y:-imgw_podest_sq2ips#parametry-konfiguracji), może być ich wiele. Domyślnie są tam zlewnie dla Gdyni, można je usunąć.
## Wodowskaz
Aby wygenerować id pojedynczego wodowskazu należy użyć parametru `-s` (nazwa wodowskazu) lub `-r` (nazwa rzeki/akwenu):
```bash
python3 imgw_podest_sq2ips.py -s "nazwa wodowskazu"
```
lub
```bash
python3 imgw_podest_sq2ips.py -r "nazwa rzeki/akwenu"
```