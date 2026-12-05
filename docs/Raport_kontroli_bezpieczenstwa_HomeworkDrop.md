# Raport z kontroli bezpieczeństwa (SAST i SCA) – HomeworkDrop

**Data przeprowadzenia analizy:** 2026-12-05  
**Projekt:** HomeworkDrop (Platforma do przesyłania prac studenckich)  
**Etap:** Etap 5 – Skanowanie kodu (SAST), analiza zależności (SCA) oraz integracja z CI

---

## 1. Zakres i wykorzystane narzędzia

Kontrola bezpieczeństwa objęła cały kod źródłowy backendu (`app/`, `run.py`), zadeklarowane zależności backendowe (`requirements.txt`, `requirements-security.txt`) oraz zależności frontendowe (`frontend/package.json`, `frontend/package-lock.json`).

| Narzędzie | Wersja | Typ analizy | Cel sprawdzenia |
| :--- | :--- | :--- | :--- |
| **Bandit** | `1.9.4` | Linter bezpieczeństwa (SAST) | Wykrywanie niebezpiecznych konstrukcji, zakodowanych haseł, słabej kryptografii i błędów konfiguracji w Pythonie |
| **Ruff** | `0.17.6` | Linter bezpieczeństwa i jakości (SAST) | Reguły bezpieczeństwa `flake8-bandit` (`S`), błędy logiczne/składniowe (`F`) oraz ostrzeżenia (`W`) |
| **pip-audit** | `2.10.1` | Analiza zależności (SCA) | Identyfikacja znanych podatności (CVE / GHSA) w bibliotekach Pythona |
| **npm audit** | wbudowane w `npm 10.9.3` | Analiza zależności (SCA) | Identyfikacja znanych podatności w paczkach Node.js / Next.js |

---

## 2. Zestawienie wykrytych zgłoszeń i podjętych działań

Poniższa tabela przedstawia wszystkie zgłoszenia wykryte podczas wstępnego skanowania aktualnego kodu oraz podjęte decyzje naprawcze i weryfikacyjne.

| Narzędzie | Identyfikator | Miejsce występowania | Opis ryzyka | Podjęta decyzja | Sposób weryfikacji rozwiązania |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bandit** | `B105` (`hardcoded_password_string`) | `app/config.py:7` (`DEFAULT_SECRET_KEY`) | Wykrycie stałej przypominającej zakodowany sekret w kodzie źródłowym (`CWE-259`). | **Uzasadniony fałszywy alarm** – wyciszono pojedynczą linię (`# nosec B105`). Jest to wyłącznie wartość strażnicza (*sentinel*), którą walidator `validate_security_settings()` celowo blokuje przy starcie w trybie produkcyjnym (`APP_ENV=production`), a jej obecność weryfikują testy bezpieczeństwa. | Ponowne uruchomienie `python -m bandit -r app run.py` (0 zgłoszeń) oraz test `test_insecure_configuration_refused` w `pytest` (zaliczony). |
| **Ruff** | `S105` (`hardcoded-password-string`) | `app/config.py:7` (`DEFAULT_SECRET_KEY`) | Reguła `flake8-bandit` ostrzegająca przed przypisaniem potencjalnego sekretu do stałej w kodzie. | **Uzasadniony fałszywy alarm** – wyciszono pojedynczą linię (`# noqa: S105`) z tego samego powodu co powyżej (wartość strażnicza blokowana na produkcji). | Ponowne uruchomienie `python -m ruff check app run.py --select S,F,W` (`All checks passed!`). |
| **Bandit** | `B105` (`hardcoded_password_string`) | `app/services/auth_service.py:78` (`DEMO_USERS` – hasło studenta) | Zakodowane jawnie w kodzie źródłowym hasło konta demonstracyjnego (`HasloStudenta123!`, `CWE-259`). | **Poprawka w kodzie** – usunięto hasło z kodu Pythona i przeniesiono je do zmiennej środowiskowej `DEMO_STUDENT_PASSWORD` w `app/config.py` oraz `.env.example` / `.env`. | Ponowne uruchomienie `python -m bandit -r app run.py` (problem ustąpił bez wyciszania) oraz zaliczenie testów `tests/test_auth.py`. |
| **Bandit** | `B105` (`hardcoded_password_string`) | `app/services/auth_service.py:84` (`DEMO_USERS` – hasło prowadzącego) | Zakodowane jawnie w kodzie źródłowym hasło konta demonstracyjnego (`HasloProwadzacego123!`, `CWE-259`). | **Poprawka w kodzie** – usunięto hasło z kodu Pythona i przeniesiono je do zmiennej środowiskowej `DEMO_TEACHER_PASSWORD` w `app/config.py` oraz `.env.example` / `.env`. | Ponowne uruchomienie `python -m bandit -r app run.py` (problem ustąpił bez wyciszania) oraz zaliczenie testów `tests/test_auth.py`. |
| **npm audit** | `GHSA-f82v-jwr5-mffw`, `GHSA-p293-qw3h-jr36`, `GHSA-3h52-269p-cp9r`, `GHSA-4342-x723-ch2f` i powiązane (Critical / High) | `frontend/package.json`: biblioteka `next` w wersji `14.2.23` (`node_modules/next`) | Krytyczne i wysokie podatności w starszej linii Next.js (m.in. ominięcie autoryzacji w middleware, SSRF w przekierowaniach i rewrite'ach, DoS w Server Components, RCE w Image Optimization oraz wyciek w serwerze deweloperskim). | **Aktualizacja biblioteki** – zaktualizowano zależność `next` z wersji `14.2.23` do bezpiecznej wersji `16.5.0` oraz usunięto przestarzałe opcje ignorujące błędy z `frontend/next.config.js`. | Ponowne uruchomienie `npm audit --audit-level=moderate` (`found 0 vulnerabilities`) oraz pełne budowanie `npm run build` wraz ze sprawdzaniem typów TypeScript (sukces). |
| **npm audit** | `GHSA-qx2v-qp2m-jg93`, `GHSA-6g55-p6wh-862q`, `GHSA-fxqj-rqcc-2cmp`, `GHSA-r28c-9q8g-f849` (High) | `node_modules/next/node_modules/postcss` (`<= 8.5.22`) | Podatności typu XSS przy generowaniu CSS oraz Path Traversal / nieautoryzowany odczyt plików `.map` przez `sourceMappingURL`. | **Aktualizacja biblioteki** – aktualizacja pakietu nadrzędnego `next` do `16.5.0` zaktualizowała zagnieżdżoną zależność `postcss` do wersji wolnej od luk. | Ponowne uruchomienie `npm audit --audit-level=moderate` (`found 0 vulnerabilities`) i pomyślne budowanie `npm run build`. |
| **pip-audit** | Brak zgłoszeń (0 CVE) | `requirements.txt` (14 pakietów) oraz `requirements-security.txt` (3 pakiety) | Skanowanie zależności backendowych nie wykazało żadnych znanych podatności. | **Brak koniecznych zmian** – wszystkie pakiety Pythona są w bezpiecznych wersjach. | Ponowne uruchomienie `python -m pip_audit -r requirements.txt -r requirements-security.txt` (`No known vulnerabilities found`). |

---

## 3. Uzasadnienie pojedynczego wyciszenia (`app/config.py:7`)

Zgodnie z zasadą unikania masowego wyciszania ostrzeżeń, w całym projekcie zastosowano wyłącznie **jedno** wyciszenie pojedynczej linii w [`app/config.py`](../app/config.py#L7):

```python
DEFAULT_SECRET_KEY = "homeworkdrop-super-secure-production-secret-key-change-in-prod"  # nosec B105 # noqa: S105
```

Stała `DEFAULT_SECRET_KEY` nie jest używana jako klucz produkcyjny — służy wyłącznie jako wartość wzorcowa (*sentinel*) sprawdzana przez walidator `validate_security_settings()`, który uniemożliwia uruchomienie aplikacji w trybie `APP_ENV=production` z domyślnym kluczem. Usunięcie tej stałej z kodu uniemożliwiłoby wykrycie niezamienionego klucza oraz zepsuło testy bezpieczeństwa w `tests/security/test_jwt_attacks.py`.

---

## 4. Wynik końcowy po wprowadzeniu poprawek i integracji z CI

Po wdrożeniu powyższych zmian wszystkie skanery oraz testy automatyczne przechodzą bez błędów i są uruchamiane automatycznie w potoku CI ([`.github/workflows/ci.yml`](../.github/workflows/ci.yml)) przy każdym `push` i `pull_request`:

* **`python -m bandit -r app run.py`:** `No issues identified.` (1359 linii kodu, 0 błędów; 1 uzasadnione wyciszenie na `DEFAULT_SECRET_KEY`)
* **`python -m ruff check app run.py --select S,F,W`:** `All checks passed!`
* **`python -m pip_audit -r requirements.txt -r requirements-security.txt`:** `No known vulnerabilities found`
* **`cd frontend && npm audit --audit-level=moderate`:** `found 0 vulnerabilities`
* **`cd frontend && npm run build`:** kompilacja oraz weryfikacja TypeScript zakończone sukcesem (0 błędów)
* **`python -m pytest -q`:** `511 passed` (0 błędów)
