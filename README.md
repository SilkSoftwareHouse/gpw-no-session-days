# Dni bez sesji GPW

Lista dat kalendarzowych, w których Giełda Papierów Wartościowych w Warszawie nie prowadzi sesji (święta i inne dni wolne od handlu).

## Pliki

| Plik | Opis |
|------|------|
| `gpw-no-session-days.txt` | Jedna data w formacie `YYYY-MM-DD` na linię |
| `index.html` | Prosta strona wczytująca listę i wyświetlająca ją po polsku |

## Podgląd strony

Przeglądarki blokują `fetch()` do lokalnych plików przy otwarciu HTML jako `file://`. Uruchom w katalogu projektu serwer HTTP, np.:

```bash
python3 -m http.server 8080
```

Następnie otwórz w przeglądarce: [http://localhost:8080/](http://localhost:8080/).

W nagłówku strony jest link do surowego pliku `gpw-no-session-days.txt`.
