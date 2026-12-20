# LLaVA using camera

Skrypt `01.py` łączy kamerę internetową z lokalnym modelem multimodalnym LLaVA uruchomionym przez Ollama. Co około 10 sekund pobiera klatkę z kamery, wysyła ją do modelu i wyświetla opis sceny w terminalu. Domyślny prompt prosi model o narrację w stylu polskiego filmu przyrodniczego.

## Wymagania

- Python 3.12 (wersję określa plik `Pipfile`)
- Ollama z uruchomionym lokalnym API
- model Ollama `llava:latest`
- kamera internetowa dostępna jako urządzenie nr 0
- połączenie z internetem przy pierwszym pobieraniu modelu i zależności

Biblioteki Pythona: `opencv-python` i `requests`. Są zapisane w `Pipfile` oraz `Pipfile.lock`.

## Instalacja Ollama i modelu

Zainstaluj Ollama dla swojego systemu z [oficjalnej strony](https://ollama.com/download). Następnie pobierz model:

```bash
ollama pull llava:latest
```

Sprawdź, czy model jest dostępny:

```bash
ollama list
```

Ollama zwykle uruchamia lokalny serwer API razem z aplikacją. Jeśli serwer nie działa, uruchom go w osobnym terminalu:

```bash
ollama serve
```

Skrypt łączy się z adresem `http://127.0.0.1:11434/api/generate`. Jeśli serwer Ollama działa na innym porcie lub hoście, zmień adres `url` w funkcji `analyze_image()` w pliku `01.py`.

## Instalacja zależności Pythona

### Z Pipenv

Zainstaluj Pipenv, jeśli nie jest jeszcze dostępny:

```bash
python -m pip install --user pipenv
```

W katalogu repozytorium zainstaluj zależności i uruchom skrypt:

```bash
pipenv install
pipenv run python 01.py
```

### Z venv i pip

Utwórz środowisko wirtualne i zainstaluj biblioteki ręcznie.

macOS / Linux:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install opencv-python requests
python 01.py
```

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install opencv-python requests
python 01.py
```

## Uruchamianie

1. Upewnij się, że Ollama działa i model `llava:latest` jest pobrany.
2. Uruchom `01.py` jedną z metod opisanych wyżej.
3. Zezwól systemowi na dostęp do kamery, jeśli pojawi się pytanie.
4. Opisy scen będą wypisywane w terminalu, a obraz z kamery pojawi się w oknie OpenCV.
5. Naciśnij `q`, aby zakończyć.

Skrypt korzysta z pierwszej kamery systemu (`VideoCapture(0)`). Do działania okna OpenCV potrzebna jest sesja graficzna.

## Jak działa skrypt

- Odczytuje klatkę z kamery.
- Koduje ją jako JPEG i Base64.
- Wysyła klatkę do lokalnego API Ollama wraz z promptem.
- Wypisuje strumieniowaną odpowiedź modelu.
- Pokazuje klatkę w oknie `Kamera` i po około 10 sekundach rozpoczyna kolejną iterację.

Domyślny prompt można zmienić w polu `prompt` funkcji `analyze_image()`. W kodzie są też przykłady alternatywnych promptów, obecnie zakomentowane.

## Rozwiązywanie problemów

- **Nie można połączyć się z Ollama** — uruchom aplikację Ollama lub polecenie `ollama serve`; sprawdź port 11434 i adres w `01.py`.
- **Model nie został znaleziony** — wykonaj `ollama pull llava:latest`.
- **Nie można otworzyć kamery** — sprawdź uprawnienia systemowe i czy kamera jest dostępna jako urządzenie nr 0.
- **Brak okna z obrazem** — uruchom program w środowisku z interfejsem graficznym; OpenCV w trybie headless nie wyświetli okna.

## Prywatność i ograniczenia

Klatki z kamery są wysyłane do lokalnego API Ollama pod adresem loopback. Skrypt nie wysyła ich do usługi chmurowej. Zadbaj jednak o to, by kamera obejmowała wyłącznie obraz, który chcesz analizować.

Model i inferencja mogą obciążać pamięć oraz procesor/GPU. Czas odpowiedzi zależy od sprzętu i wariantu modelu.

## Licencja

Repozytorium zawiera licencję GNU GPL v3.0. Szczegóły znajdują się w pliku [LICENSE](LICENSE).

Autor: **Chris Kępiński**
