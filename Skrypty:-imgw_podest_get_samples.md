Skrypt [`imgw_podest_get_samples.py`](../blob/master/scripts/imgw_podest_get_samples.py) jest używany do generowania nazw wodowskazów i rzek do modułu [`imgw_podest_sq2ips`](./Moduły:-imgw_podest_sq2ips). Dane są pobierane z [hydro.imgw.pl](https://hydro.imgw.pl/).

# Parametry
Listę parametrów można wyświetlić podając parametr -h:
```bash
python3 imgw_podest_getsamples.py -h
```

# Pobieranie sampli
Z powodu bardzo dużej ilości wodowskazów, ich nazwy nie są domyślne w słowniku dlatego też należy je pobrać w zależności od pożądanych wodowskazów.
Aby to zrobić w przypadku całej zlewni należy użyć:
```bash
python3 imgw_podest_getsamples.py -c -u -z <id zlewni>
```
lub dla pojedynczego wodowskazu:
```bash
python3 imgw_podest_getsamples.py -c -u -w <id wodowskazu>
```
Program można uruchomić kilka razy dla kilu zlewni/wodowskazów.
Podczas jednego uruchomienia można wpisać kilka zlewni/wodowskazów oddzielonych przecinkami.
## Id
Jako id zlewni/wodowskazu należy wpisać id używanie w konfiguracji wygenerowane za pomocą skryptu.
# Generowanie sampli
Po pobraniu sampli gdy zostaną zapisane do słownika(TODO), należy je wygeneroważ za pomocą skryptu audiogenerator.py (TODO).