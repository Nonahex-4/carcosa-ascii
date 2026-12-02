# Carcosa ASCII

Animowana scena ASCII w jednym pliku HTML: Carcosa, Król w Żółci, czarne jezioro Hali, Cthulhu i motywy discordiańskie. Bez zależności, bez zapytań sieciowych.

![Demo](demo.gif)

## Funkcje

| Przycisk | Działanie |
|---|---|
| Zakłóć jezioro | Zakłócenia obrazu i silniejszy ruch macek |
| Żółty Znak | Obracający się symbol nad Królem (7 s) |
| Akt II – Przemiana posągu | Król z kamiennych bloków (`█▓▒`). Odpadające fragmenty odsłaniają falującą szatę (`~S{}`) i pustkę pod kapturem. Pętla 16 s, drugie kliknięcie wyłącza. Po bokach orbitują napisy „ŻADNEJ MASKI!” |
| CTHULHU FHTAGN | Gigant wynurza się z jeziora, ryczy, ekran drży, po 9 s zanurza się |
| Hail Eris | Złote jabłko z napisem KALLISTI, zmiana kolorów, losowe cyfry 2, 3, 5 |
| Fnord | Ukryte napisy FNORD w całej scenie (6 s) |
| Przekleństwo | Kolorowe napisy na całym ekranie (8 s) |

## Uruchomienie

Lokalnie: otwórz `index.html` w przeglądarce.

GitHub Pages: Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`.

## Technika

- Jeden plik, czysty HTML, CSS i JavaScript, bez bibliotek i bez budowania.
- Scena renderowana do elementu `<pre>` na siatce znaków dopasowanej do rozmiaru okna, ok. 15 klatek na sekundę.
- Motyw ciemny i jasny według ustawień systemu.
- Obsługa `prefers-reduced-motion`: scena statyczna, efekty uruchamiane przyciskami.
- Przyciski obsługiwane z klawiatury, stan Aktu II w `aria-pressed`.

## Struktura

```
index.html   aplikacja
README.md    opis
LICENSE      MIT
```

## Źródła

Projekt fanowski, niekomercyjny. Inspiracje: Robert W. Chambers, *The King in Yellow* (1895), H. P. Lovecraft, *Principia Discordia*.

## Licencja

MIT, szczegóły w pliku `LICENSE`.
