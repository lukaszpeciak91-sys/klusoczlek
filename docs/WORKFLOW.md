# WORKFLOW

## Zasada
Jeden main i małe PR-y. Orkiestratorka zatwierdza zakres, implementatorka realizuje, Art Director dostarcza zasoby wg kontraktu. Dokumentacja jest aktualizowana wraz z kodem.

## Budżet
Cel: około 10–15 PR. Limit planistyczny 25; absolutny limit projektu poniżej 50 PR. Nie liczba PR decyduje o jakości: nie pomijamy niezbędnych testów dla sztucznego wyniku.

## Proponowane etapy (12 PR, do rekalkulacji)
01. Minimalny projekt web, ekran START, landscape-only + ekran obrotu, fullscreen z bezpiecznym fallbackiem, responsywny viewport i konfiguracja subpath Pages.
02. Input mobile/desktop, viewport i kamera, poruszanie.
03. Arena, kolizje, spawny.
04. Automatyczne celowanie i podstawowy atak.
05. System HP, obrażeń i krótkiej nietykalności.
06. Trzy zachowania wrogów.
07. Trzy bronie i pickupy z natychmiastową zamianą.
08. Fale, zakończenia i restart.
09. HUD + portret z trzema stanami (na placeholderach).
10. Integracja zatwierdzonych assetów.
11. Audio, feedback, drobny balans i optymalizacja mobile.
12. E2E smoke, stabilizacja, Pages, final review.

Etapy można łączyć, jeśli redukuje to ryzyko i PR jest audytowalny.

## PR contract
Każdy PR zawiera:
- cel, dokładny zakres i wykluczenia;
- istotne pliki;
- testy (automatyczne lub opis manualnego smoke);
- wpływ na wydajność i używanie jednego palca;
- screenshot lub nagranie, jeśli zmienia UI;
- ryzyka, znane braki i aktualizację PROGRESS.md.

## Merge gates
- Brak mergowania bez decyzji użytkownika.
- Na etapie prototypu nie rób deployu na żywo bez zgody.
- Odrzuć zakres wykraczający poza GAME_DESIGN, chyba że wcześniej zapisano decyzję.
- Sprawdź uruchomienie na telefonie, nie tylko desktop.

## Integracja grafik
Art Director pracuje na osobnym torze. Asset manifest i nazwy uzgadnia się przed integracją. Implementacja działa na placeholderach. Brak nieautoryzowanych zmian logiki przez tor artystyczny.

## Efektywne wykorzystanie zasobów (CI, GitHub i agenci AI)

Zasada przenośna do następnych projektów: minimalizujemy koszt niepotrzebnej pracy, nie jakość ani bezpieczeństwo.

- GitHub Actions: ograniczaj zbędne uruchomienia i powielone kompilacje; wykonuj szybkie, adekwatne testy podczas pracy oraz pełną walidację, kiedy wymaga tego ryzyko zmiany. Zachowuj obowiązkowe bramki CI i testy regresji.
- Uploaduj tylko artefakty rzeczywiście potrzebne do wdrożenia, przekazania wersji, przeglądu lub diagnostyki. Nie archiwizuj rutynowo pełnego builda, jeśli nikt go nie pobiera ani nie konsumuje w kolejnym zadaniu.
- Ustal jawne `retention-days` według przeznaczenia: zwykle 1–3 dni dla tymczasowych buildów, 7–14 dni dla diagnostyki. Dłuższy okres uzasadnij konkretną potrzebą. Nie skracaj okna koniecznego dla zatwierdzenia, wdrożenia ani rollbacku.
- Zachowuj finalne wydania i w razie potrzeby dokładne podpisane pliki oraz sumy kontrolne oddzielnie od wygasających artefaktów CI; utrzymuj właściwy poziom prywatności i nie zapisuj kluczy podpisu w repozytorium.
- Nie usuwaj istniejących artefaktów przed sprawdzeniem konsumentów, aktywnych przeglądów, linków i kopii zapasowych. Publikacja i jej bieżący artefakt wdrożeniowy muszą pozostać bezpieczne. Kasowanie wymaga osobnej zgody.
- Sprawdzaj limity rozliczeniowe osobno od bieżącego rozmiaru artefaktów. Nie zakładaj, że publiczne artefakty są rozliczane jak prywatne ani że usunięcie plików cofnie naliczone zużycie.
- Dobieraj najtańszy adekwatny model i poziom rozumowania; zwiększaj effort przy niepewności, złożoności lub wysokim ryzyku. Grupuj powiązane zmiany, unikaj powtórnych audytów bez potrzeby oraz zbędnych podzadań i abstrakcji. Czytaj dokumenty wymagane przez AGENTS.md i tylko dodatkowy kontekst istotny dla zadania. Raporty mają być zwięzłe, oparte na dowodach i odróżniać wykonane testy od niewykonanych.

### Polityka docelowa Kłusoczłeka (audyt 2026-12-19; do wdrożenia)

- Web CI: przestać uploadować `klusoczlek-dist`, zachowując kompilację i weryfikację `dist/index.html` oraz istniejące testy.
- Materiały przeglądowe `act5-chromium-qa`: 7 dni; zachować upload dostępnych zrzutów także po błędzie testów.
- GitHub Pages: pozostawić osobny `github-pages` (1 dzień) i dotychczasowe wdrożenie z `main` bez zmian.
- Przed sprzątaniem historycznych artefaktów zweryfikować pełny inwentarz oraz zależności; zachować potrzebne dowody. Nie inicjować ręcznych buildów ani wdrożeń tylko w celu sprzątania.
