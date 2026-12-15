<div align="center">

<img src="assets/brand/baner.png" width="100%" alt="Osobowość na celowniku — gra dydaktyczna do psychologii osobowości, z maskotką Freuda" />

<br><br>

# 🧠 Osobowość na celowniku

**Interaktywna gra zespołowa do zajęć z psychologii osobowości**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=202020)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
![Offline](https://img.shields.io/badge/Offline-tak-40856A?style=flat-square)
![Version](https://img.shields.io/badge/Wersja-2.4-7042BC?style=flat-square)

### [▶ Uruchom grę](https://xeraoo.github.io/osobowosc-na-celowniku/) · [Galeria](#-zobacz-grę) · [Instrukcja](#-jak-grać) · [Publikacja](#-github-pages)

*Adres gry zacznie działać po opublikowaniu repozytorium o nazwie `osobowosc-na-celowniku` na koncie `xeraoo`.*

</div>

---

## ✨ O projekcie

**Osobowość na celowniku** to przeglądarkowa pomoc dydaktyczna łącząca zasady gry w statki z pracą w zespołach i pytaniami z **psychologii osobowości**. Prowadzący zna rozmieszczenie statków zapisane na własnej kartce. Studenci podają współrzędne, a prowadzący oznacza trafienia i pudła, przydziela pytania oraz punktuje odpowiedzi.

Aplikacja **nie losuje ani nie ukrywa statków automatycznie** i **nie zawiera bazy pytań**. Całą rozgrywką steruje prowadzący, dzięki czemu można ją dostosować do tematu i poziomu grupy.

## 🎮 Najważniejsze możliwości

| Element | Funkcjonalność |
|:--|:--|
| **Plansza 10 × 10** | Współrzędne A–J oraz 1–10, oznaczanie pudła i trafienia, cofnięcie i wyczyszczenie planszy. |
| **Grupy** | Punktacja dla **2–8 zespołów**, edycja nazw i ręczne przyznawanie **+½ / +1 / −½ pkt**. |
| **Timer** | Ustawiany czas odpowiedzi, start/pauza/reset, pasek postępu. |
| **Dźwięki konkursowe** | Krótkie sygnały przy **3, 2, 1 sekundzie** oraz alarm końcowy; regulacja głośności i test odliczania. |
| **Wyświetlanie** | Jasny i ciemny motyw, pełny ekran, układ dopasowany do rzutnika i urządzeń mobilnych. |
| **Zapis lokalny** | Oznaczenia planszy, punkty i ustawienia są zapisywane lokalnie w przeglądarce. |
| **Praca offline** | Do uruchomienia wystarczy sam plik `index.html`; bez logowania, zewnętrznych bibliotek i serwera. |

## 📸 Zobacz grę

<div align="center">

**Motyw jasny — plansza i punktacja**

<img src="assets/screenshots/01-motyw-jasny.png" width="95%" alt="Osobowość na celowniku: plansza w jasnym motywie" />

<br><br>

**Motyw ciemny — ten sam układ, większy kontrast**

<img src="assets/screenshots/02-motyw-ciemny.png" width="95%" alt="Osobowość na celowniku: plansza w ciemnym motywie" />

<br><br>

**Wersja mobilna**

<img src="assets/screenshots/03-telefon.png" width="340" alt="Interfejs gry na telefonie" />

</div>

> **Własne screeny?** Zamień pliki PNG w `assets/screenshots/`, zachowując ich nazwy. Możesz także dodawać kolejne obrazy w tej sekcji README.

## 🎯 Jak grać?

1. **Przygotuj układ statków** na kartce, poza aplikacją, oraz zestaw pytań do zajęć.
2. **Wybierz liczbę grup** (2–8) i w razie potrzeby wpisz ich nazwy.
3. **Przyjmij strzał studentów** — np. `D5` — i zaznacz wynik na planszy.
4. **Po trafieniu przydziel pytanie**. Włącz timer, gdy grupa zaczyna odpowiadać.
5. **Przyznaj punkty** za odpowiedź i kontynuuj rozgrywkę.

### Obsługa planszy

| Działanie | Efekt |
|:--|:--|
| Pojedyncze kliknięcie pola | **Żółte pudło** |
| Dwa szybkie kliknięcia pola | **Czerwone trafienie** |
| Ponowne takie samo oznaczenie | Usuwa oznaczenie |
| **Cofnij ruch** | Przywraca poprzedni stan pola |
| `Enter` na wybranym polu | Pudło |
| `Shift + Enter` | Trafienie |

### Jak brzmi timer?

Po włączeniu dźwięku przeglądarka odtwarza krótkie tyknięcia w ostatnich **trzech sekundach** i wyraźny sygnał końca czasu przy `00:00`. W panelu timera dostępne są **regulacja głośności** i przycisk **„Sprawdź odliczanie”**, który warto nacisnąć przed zajęciami.

## 🚀 Uruchomienie lokalne

Pobierz lub sklonuj repozytorium, a następnie otwórz plik **`index.html`** w dowolnej aktualnej przeglądarce. Nie trzeba instalować Node.js, serwera ani dodatkowych pakietów.

## 🌐 GitHub Pages

1. Utwórz na GitHubie publiczne repozytorium o nazwie **`osobowosc-na-celowniku`**.
2. Wgraj **zawartość** tego pakietu do **głównego katalogu repozytorium** — tak, aby `index.html` był w katalogu głównym.
3. W repozytorium wejdź do **Settings → Pages**.
4. W sekcji **Build and deployment** ustaw `Deploy from a branch`, gałąź `main` i katalog `/(root)`.
5. Zapisz ustawienia. Po opublikowaniu strona będzie dostępna pod adresem:

```text
https://xeraoo.github.io/osobowosc-na-celowniku/
```

**Aktualizacje:** każda nowa wersja `index.html` na gałęzi `main` zostanie opublikowana pod tym samym adresem po wdrożeniu. Jeśli wybierzesz inną nazwę repozytorium lub konto, popraw także link w nagłówku README.

## 📁 Struktura projektu

```text
osobowosc-na-celowniku/
├── index.html
├── README.md
├── INSTRUKCJA.md
├── .gitignore
├── .nojekyll
└── assets/
    ├── brand/
    │   ├── baner.png
    │   └── favicon.png
    └── screenshots/
        ├── 01-motyw-jasny.png
        ├── 02-motyw-ciemny.png
        └── 03-telefon.png
```

## 🛠️ Technologie i architektura

**HTML5 + CSS3 + JavaScript** — bez frameworków i zewnętrznych zależności. Aplikacja działa po stronie klienta; grafikę maskotki i dźwięki generowane przez przeglądarkę obsługuje sam plik HTML.

Zapis lokalny korzysta z `localStorage` przeglądarki. Dane **nie synchronizują się między urządzeniami**; usunięcie danych przeglądarki może skasować stan gry.

## 👥 Autorzy

| | |
|:--|:--|
| **Prowadzenie zajęć** | mgr. Katarzyna Jurasz |
| **Wykonanie strony** | mgr inż. Tymoteusz Maj |

---

<div align="center">

**🧠 Osobowość na celowniku**  
*Psychologia osobowości w formule zespołowej rozgrywki.*

<sub>Pomoc dydaktyczna, nie narzędzie diagnostyczne.</sub>

</div>
