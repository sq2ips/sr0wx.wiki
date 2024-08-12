[`time_sq2ips`](../blob/master/modules/time_sq2ips.py) to bardzo prosty moduł podający zdefiniowaną listę sampli a następnie aktualną godzinę.

# Parametry konfiguracji modułu:
- `start_message` - lista sampli zwracanych

# Przykładowe użycie:
## Konfiguracja:
```python
start_message = [" _ ", "raport_meteorologiczny", "z_godziny"]
```
## Dane zwracane:
`"_ raport_meteorologiczny z_godziny dwunasta zero-zero"`