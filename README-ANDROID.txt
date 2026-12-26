ELDORIA – wersja PWA (instalowana z przeglądarki)

WAŻNE:
- To paczka gotowa do opublikowania jako strona HTTPS i dodania do ekranu głównego.
- Samo pobranie ZIP nie instaluje aplikacji. PWA wymaga adresu HTTPS (albo localhost).
- Ten prototyp nadal działa jednoosobowo; multiplayer online nie jest jeszcze wdrożony.
- Scena 3D pobiera bibliotekę Three.js z CDN, więc pierwsze uruchomienie wymaga internetu.
- Service worker zapisuje podstawowe pliki aplikacji w pamięci podręcznej, ale nie gwarantuje
  pełnej gry offline, ponieważ biblioteka 3D jest pobierana z zewnętrznego CDN.

Publikacja wyłącznie telefonem:
1. Zaloguj się do GitHub w przeglądarce telefonu i utwórz nowe repozytorium (np. eldoria).
2. Wgraj zawartość tego ZIP-a do głównego katalogu repozytorium (nie sam ZIP).
3. W repozytorium otwórz Settings → Pages.
4. W sekcji Build and deployment wybierz Deploy from a branch, branch main i folder /(root), potem Save.
5. Poczekaj na publikację i otwórz podany adres HTTPS strony.
6. W Chrome na Androidzie wybierz menu ⋮ → „Zainstaluj aplikację” lub „Dodaj do ekranu głównego”.

Sterowanie:
- PC: WASD, prawy przycisk myszy + ruch myszy, Spacja, lewy przycisk myszy.
- Telefon: joystick po lewej, przeciąganie prawej części ekranu obraca kamerę,
  przyciski SKOK i ATAK.
