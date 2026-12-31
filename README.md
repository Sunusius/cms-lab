# Sklep PrestaShop 9 – Ziarno i Kawa

Sklep internetowy oparty na PrestaShop 9 w środowisku Docker / GitHub Codespaces.

## Dane dostępowe:
- **Panel admin:** /admin857moskbgtrzive5jet/
- **Login:** demo@ziarnoikawa.pl
- **Hasło:** kawa1234
- **Baza danych:** prestashop (użytkownik: ps / ps123456, root: root1234)
- **Projekt MP3:** znajduje się w branch `mp3`

# L08 audyt OWASP, prawo

## B3. Publikacja na HTTPS i securityheaders.com

Udostępniłem tymczasowo port 8080 w GitHub Codespaces jako Public, sprawdziłem certyfikat TLS oraz wykonałem skan nagłówków na securityheaders.com, a następnie przywróciłem widoczność portu na Private.

#### Certyfikat TLS
- Wystawiony dla: app.github.dev (Microsoft Corporation)
- Wystawiony przez: DigiCert Global G2 TLS RSA SHA256 2020 CA1 (DigiCert Inc)
- Okres ważności: 11 grudnia 2026 – 22 marca 2027

#### Wynik skanu securityheaders.com
- Adres: https://congenial-zebra-q7jjrprgwj5rf466x-8080.app.github.dev/
- Data skanu: 31 Dec 2026 13:43:16 UTC
- Ocena: D
- Obecny nagłówek: X-Content-Type-Options
- Brakujące nagłówki: Strict-Transport-Security, Content-Security-Policy, X-Frame-Options, Referrer-Policy, Permissions-Policy

Uwagagi: w odpowiedzi Raw Headers widnieje server: Kestrel oraz cookies Tunnels.Relay.WebForwarding.Cookies. Skaner prawdopodobnie odebrał odpowiedź warstwy pośredniczącej tunelu GitHub Codespaces, a nie bezpośrednio nagłówki z pliku htaccess serwera Apache wewnątrz kontenera.

#### Pliki
- screenshoots mp3/L08-B3-certyfikat.png
- screenshoots mp3/L08-B3-securityheaders.png
##### Użycie AI
- Zredagowanie mojego raportu w Readme.

### B2. Od CSP Report-Only do egzekwowania

Zebrałem naruszenia z konsoli przeglądarki. Podczas przeklikania 4 widoków: strony głównej, kategorii, strony produktu oraz checkoutu - koszyka.

#### Zebrane naruszenia
- script-src unsafe-eval, wbudowane skrypty PrestaShop 9 bottom-*.js, jQuery Migrate 3.5.2 zgłaszały naruszenie dyrektywy script-src self unsafe-inline z powodu braku unsafe-eval.
- connect-src (fallback default-src self) moduł blockreassurance próbował łączyć się z błędnymi adresami https (brak nazwy domeny w URL, dodatkowo błąd ERR_NAME_NOT_RESOLVED.

#### Wprowadzona zmiana
W pliku /var/www/html/.htaccess linia 145, dyrektywa Header always set usunąłem ogólne https: z img-src i przełączyłem nagłówek z Content-Security-Policy-Report-Only na Content-Security-Policy

Content-Security-Policy: default-src 'self'; img-src 'self' data:; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; frame-ancestors 'self'
#### Czego nie udało się usunąć i dlaczego
- unsafe-inline w script-src i style-src jest wymagane przez domyślne szablony i moduły PrestaShop 9. Usunięcie tej dyrektywy bez przebudowy szablonu zepsułoby działanie sklepu.
- unsafe-eval celowo nie zostało dodane, aby nie osłabiać ochrony przed atakami XSS.


### B1. Test kontroli dostępu (A01) na dwóch kontach

Przeprowadziłem test IDOR oraz dostępu do zasobów chronionych na dwóch kontach klientów w PrestaShop 9:
- **Zamówienie klienta B Pawel klientB:** złożyłem zamówienie NCGOXCRZJ 65,81 zł i zanotowałem jego adres.
- **Próba podglądu z konta klienta A Testowe Testowy:** po wklejeniu tego samego adresu sklep nie pokazał cudzego zamówienia i przekierował na stronę 404 – „Szukana strona nie została odnaleziona.”).
- **Panel administratora:** próba wejścia jako zwykły klient kończy się przekierowaniem do logowania panelu admina.
- **Endpointy API bez klucza:** /api/orders oraz /api/customers zwróciły HTTP/1.1 401 Unauthorized.

**Wniosek:** kontrola pozytywna.

#### Pliki i dowody
- screenshoots mp3/L08-B1-zam.test1.png
- screenshoots mp3/L08-B1-zam.test2.png
- screenshoots mp3/L08-B1-endpoint.png




### G4. Szkielet raportu z audytu

Przygotowałem raport z audytu bezpieczeństwa sklepu **PrestaShop 9** na podstawie szablonu

#### Pliki
- raport-l08/raport-audytu.html
- raport-l08/Raport z audytu bezpieczeństwa sklepu PrestaShop 9.pdf




### G3. Przegląd OWASP Top 10 i RODO

Sprawdziłem ręcznie najważniejsze rzeczy z listy kontrolnej w swoim sklepie PrestaShop 9 (opierając się też na tym, co zrobiłem w L07 oraz wynikach z G1 i G2).

#### 1. Checklista OWASP Top 10
| Co sprawdzałem | Jak testowałem | Wynik |
| :--- | :--- | :--- |
| **A01 – Broken Access Control** | Założyłem testowe konto klienta (Testowe Testowy) i spróbowałem wejść na bezpośredni link do panelu admina (/admin857moskbgtrzive5jet/). | Sklep nie wpuścił do panelu i od razu przekierował na stronę logowania. |
| **Injection i XSS** | Wpisałem w wyszukiwarkę sklepu <script>alert(1)</script>. | Nie wyskoczył żaden alert, sklep potraktował to jak zwykły tekst i pokazał wyniki. |
| **Security Misconfiguration** | Debug, folder /install, listowanie katalogów, nagłówki HTTP. | (zrobione w L07 i G2) – debug wyłączony, /install usunięty, listowanie zablokowane, nagłówki bezpieczeństwa dodane. Do zrobienia - ukrycie wersji Apache/2.4.71. |
| **Podatne komponenty** | Wynik pasywnego skanu ZAP z zadania G1. | Do obserwacji – PASS: 53, WARN-NEW: 15, FAIL-NEW: 0 (głównie ostrzeżenia typu brak tokenów Anti-CSRF 10202, brak SRI 90003 i COEP 90004, część na 404). |

#### 2. RODO w sklepie
- **Polityka prywatności i regulamin:** **OK** – linki są widoczne na dole w stopce sklepu.
- **Baner cookies:** **Do wdrożenia** – PrestaShop 9 nie ma takiego banera od razu po instalacji, trzeba by dołożyć osobny moduł (na razie w środowisku testowym i tak nie ma zewnętrznych trackerów reklamowych).
- **Eksport i usuwanie danych:** **OK** – w katalogu modules jest moduł psgdpr (sprawdzone przez docker compose exec shop ls modules | grep -i gdpr).
- **Dostawcy do umów powierzenia**
  - hosting / serwer (teraz Docker w Codespaces)
  - operator płatności (np. PayU / Przelewy24 / Stripe)
  - firma kurierska (np. InPost / DPD)
  - poczta e-mail (SMTP do wysyłania powiadomień)

#### 3. Szkic rejestru czynności przetwarzania
| Czynność | Po co | Jakie dane | Kto ma dostęp | Jak długo trzymamy |
| :--- | :--- | :--- | :--- | :--- |
| **Zamówienie** | Sprzedaż, wysyłka, reklamacje | Imię, nazwisko, adres, e-mail, telefon, historia zakupów | Kurier, operator płatności, księgowość | 5 lat (faktury) / do przedawnienia roszczeń |
| **Konto klienta** | Szybsze zakupy i podgląd zamówień | Imię, nazwisko, e-mail, zahaszowane hasło, adresy | Hosting | Do usunięcia konta przez klienta |
| **Formularz kontaktowy** | Odpowiedź na wiadomość | Imię, e-mail, treść wiadomości | Hosting, dostawca poczty | Do 12 miesięcy od zakończenia sprawy |

#### 4. Licencje
- **Silnik:** PrestaShop 9 (OSL 3.0).
- **Zdjęcia:** przykładowe z dema PrestaShop / własne lub darmowe z licencją komercyjną.
- **Fonty:** systemowe i domyślne z motywu (OFL).

#### Pliki i dowody
- screenshoots mp3/L08-G3-konto testowe.jpeg
- screenshoots mp3/L08-G3-test-z-kontatest-do-admina.png
- screenshoots mp3/L08-G3-script-alert.png
- screenshoots mp3/L08-G3-gdpr-modul.png

#### Użycie AI
- Pomoc w opisaniu wyników testów do README.
- Pomoc przy stworzeniu szkicu tabeli







### G2. Nagłówki bezpieczeństwa i HTTPS

Sprawdziłem nagłówki HTTP zwracane przez sklep. Przed zmianą brakowało nagłówków bezpieczeństwa, a serwer ujawniał swoją wersję Apache/2.4.71 (Debian). Moduł mod_headers w kontenerze shop był już włączony.

Po restarcie kontenera dopisałem zestaw nagłówków bezpieczeństwa:
- Strict-Transport-Security: max-age=31536000; includeSubDomains
- X-Content-Type-Options: nosniff
- Referrer-Policy: strict-origin-when-cross-origin
- X-Frame-Options: SAMEORIGIN
- Permissions-Policy: camera=(), microphone=(), geolocation=()
- Content-Security-Policy-Report-Only

Ponowny test curl -sI potwierdził, że wszystkie 6 nagłówków jest wysyłanych.

#### Pliki
- screenshoots mp3/L08-G2-naglowki-przed.png
- screenshoots mp3/L08-G2-naglowki-po.png

#### Użycie AI
- Pomoc w opisaniu wyników testu „przed” i „po” do README.




## L08 G1 Skan własnego sklepu.
- Przeskanowałem swój sklep Prestashop w Codespaces za pomocą OWASP ZAP baseline w dockerze.
- **Podsumowanie wyniku:**
  - PASS: 53
  - WARN-NEW: 15
  - FAIL-NEW: 0

**Przykładowe ostrzeżenia do analizy w raporcie (G4):**
  - Brak tokenów Anti-CSRF 10202
  - Brak atrybutu Subresource Integrity 90003
  - Brak nagłówka Cross-Origin-Embedder-Policy 90004
  - Identyfikacja odpowiedzi zarządzania sesją 10112
  - Wykrycie nowoczesnej aplikacji webowej 10109

  #### Pliki i dowody
- `raport-l08/zap-wynik.txt`
- `raport-l08/zap-raport.html`
- `screenshoots mp3/L08-G1-skan-sklepu.png`

### Uzycie AI
- Pomoc przy poleceniach w terminalu dla OWASP ZAP baseline
- Podsumowanie wyników i wyjaśnienie.



## B1. Kopia 3-2-1 i test odtworzenia

Zrobiłem kopię zapasową sklepu PrestaShop 9 (baza danych + najważniejsze pliki) zgodnie z regułą 3-2-1, a potem przetestowałem jej odtworzenie, żeby sprawdzić, czy faktycznie działa i ile to zajmuje.

### Plan kopii 3-2-1

| Co | Jak często | Gdzie (3 kopie / 2 nośniki / 1 offsite) | Retencja | Kto odpowiada |
| :--- | :--- | :--- | :--- | :--- |
| **Baza danych** (zrzut SQL ps_*) | Raz dziennie i przed większymi zmianami | 1. Codespaces (backup/)<br>2. Dysk lokalny (pobrany plik)<br>3. Prywatna chmura (offsite) | 7 dni lokalnie, 30 dni w chmurze | Administrator sklepu |
| **Pliki sklepu** (parameters.php, img, upload, themes, modules, .htaccess) | Raz w tygodniu i przed aktualizacjami | 1. Codespaces (backup/)<br>2. Dysk lokalny (pobrany plik)<br>3. Prywatna chmura (offsite) | 4 tygodnie lokalnie, 3 miesiące w chmurze | Administrator sklepu |

### Wykonanie kopii i test odtworzenia
- **Zrobione pliki:**
  - backup/db-20261230-1104.sql (1.2 MB — sprawdzone grepem, że to tabele ps_* PrestaShopu)
  - backup/ps-files-20261230-1104.tar.gz (52 MB)
- **Jak testowałem:** żeby nie zepsuć działającego sklepu, odtworzyłem bazę do nowej, pustej bazy prestashop_restore_test w kontenerze db (zaimportowały się 294 tabele + nagłówek, razem 295 linii z SHOW TABLES). Archiwum z plikami rozpakowałem do pustego katalogu /tmp/ps_restore_test — wszystkie foldery (app, img, modules, themes, upload) i .htaccess były na miejscu. Po teście bazę testową i folder tymczasowy usunąłem.
- **RTO (czas odtworzenia):** **105 s** (przy ręcznym wklejaniu poleceń w terminalu).
- **RPO (ile danych można stracić):** maks. 24 h dla bazy (przy codziennej kopii) i 7 dni dla plików, a przy kopii robionej tuż przed zmianą 0.

#### Dowody
- screenshoots mp3/L07-B1-Kopia-zapasowa.png
- screenshoots mp3/L07-B1-test odtworzenia i pomiar.png

##### Użycie Ai
- Pomoc w przygotowaniu bezpiecznego testu z pomiarem RTO oraz sformatowanie tabeli pod plan 3-2-1 w README.

## L07 G4
- `screenshoots mp3/L07-G4-blokada-dostepu.png`
- `screenshoots mp3/L07-G4-blokada-httaccess.png`
- `screenshoots mp3/L07-G4-Blokada-PHP.png`
- `screenshoots mp3/L07-G4-uprawnienia-katalogi.png`



## L07 G3
  *Tryb debugowania* - wyłączony

  *Katalog panelu admina* - zmieniony z domyślnego `/admin` na losową nazwę

  *Katalog instalacyjny* `/install` usunięty

  *Dane dostępowe* przechowywane w plikach konfiguracyjnych po stronie serwera nie w repozytorium.

- `screenshoots mp3/L07-G3-katalog-panelu-admina.png`
- `screenshoots mp3/L07-G2-Tryb-debug-folder-install.png`


## L07 G2. Konta, role, 2FA i limit logowań

### Macierz ról i uprawnień (zasada najmniejszych uprawnień)

| Rola (Profil) | Co może (zakres uprawnień) | Czego nie może (ograniczenia) | Kto ją ma (konto) |
| :--- | :--- | :--- | :--- |
| **Administrator** | Pełny dostęp: sklep, zamówienia, katalog, moduły, konfiguracja, zespół i uprawnienia. | — | `demo@ziarnoikawa.pl` (John Doe) |
| **Kierownik sklepu** | Pulpit, zamówienia (wraz z fakturami, zwrotami, listami przewozowymi i koszykami — bez usuwania historii), katalog (produkty, kategorie, rabaty, magazyn), klienci (bez usuwania), obsługa klienta i statystyki. | Brak dostępu do modułów, wyglądu, płatności, wysyłki oraz ustawień zaawansowanych (zespół, uprawnienia, baza danych, API). | `kierownik@ziarnoikawa.pl` (Adam Kierownik) |
| **Redaktor (blog)** | Pulpit, podgląd produktów i kategorii oraz dostęp do sekcji **Ulepszanie → Wygląd** (strony CMS). | Brak dostępu do zamówień, danych klientów, płatności, modułów, statystyk i ustawień zaawansowanych. | `Redaktor@ziarnoikawa.pl` (Tomek Redaktor) |

### Weryfikacja dostępu
- Utworzono dwa nowe profile (`Kierownik sklepu`, `Redaktor (blog)`) i przypisano im testowe konta pracowników z silnymi hasłami.
- Poprawność ograniczeń zweryfikowano logując się na oba konta przez panel administracyjny w oknie incognito — menu boczne zawiera wyłącznie sekcje przypisane do danej roli (udokumentowane zrzutami ekranu).

### 2FA (TOTP) i limit prób logowania
- Wskazana w instrukcji wtyczka *Two-Factor* (`wordpress.org`) oraz narzędzia do blokady po błędnych hasłach dotyczą platformy WordPress.
- PrestaShop 9.0.3 nie posiada natywnego modułu 2FA (TOTP) ani wbudowanego limitu prób logowania w panelu (a moduł *Marketplace* został wcześniej usunięty w ramach ograniczania powierzchni ataku w **G1**). Przywróciłem go, aby sprawdzić, czy są darmowe moduły F2A.

#### Użycie AI
Pomoc w dobraniu uprawnień dla ról pracowników oraz przygotowaniu macierzy ról do dokumentacji.




## L07 G1 Inwentaryzacja i aktualizacje

- **Core:** PrestaShop `9.0.3` (dystrybucja `classic 3.0`)
- **Motywy:** `Classic 3.0.5` (aktywny), `Hummingbird 1.0.1` (zapasowy)
- **Auto-update:** brak natywnej opcji w PrestaShop 9 — aktualizacje wykonuje się ręcznie po backupie.

<details>
## L07 G1 Inwentaryzacja i aktualizacje

| Komponent | Typ / kategoria | Wersja | Źródło | Status aktualizacji |
| :--- | :--- | :--- | :--- | :--- |
| PrestaShop | Core | `9.0.3` (dystr. `classic 3.0`) | prestashop.com / Docker | Aktualny |
| Classic | Motyw (aktywny) | `3.0.5` | PrestaShop SA and Contributors | Aktualny |
| Hummingbird | Motyw (zapasowy) | `1.0.1` | PrestaShop Team | Aktualny |
| Pulpit Produktów | Moduł (Administration) | `v2.2.1` | PrestaShop | Aktualny |
| Blok Ochrona danych osobowych | Moduł (Administration) | `v2.1.1` | PrestaShop | Aktualny |
| Zasoby API PrestaShop | Moduł (Administration) | `v0.3.0` | PrestaShop | **Dostępna aktualizacja** |
| Szczegóły produktu | Moduł (Administration) | `v2.1.4` | PrestaShop | Aktualny |
| Pulpit Trendów | Moduł (Administration) | `v2.1.3` | PrestaShop | Aktualny |
| Panel statystyk | Moduł (Administration) | `v2.1.0` | PrestaShop | Aktualny |
| PrestaShop Classic Edition | Moduł (Administration) | `v1.0.2` | PrestaShop | Aktualny |
| Sprzedaż i zamówienia | Moduł (Administration) | `v2.1.1` | PrestaShop | Aktualny |
| Dostępne ilości | Moduł (Administration) | `v2.0.2` | PrestaShop | Aktualny |
| Ocena katalogu | Moduł (Administration) | `v2.0.4` | PrestaShop | Aktualny |
| Wykresy NVD3 | Moduł (Administration) | `v2.0.3` | PrestaShop | Aktualny |
| Wyświetlanie prostej tabeli HTML | Moduł (Administration) | `v2.0.3` | PrestaShop | Aktualny |
| Najlepsi klienci | Moduł (Administration) | `v2.1.0` | PrestaShop | Aktualny |
| Najlepsi dostawcy | Moduł (Administration) | `v2.0.3` | PrestaShop | Aktualny |
| Google Analytics | Moduł (Administration) | `v5.0.3` | PrestaShop | **Dostępna aktualizacja** |
| Najlepsze produkty | Moduł (Administration) | `v2.1.0` | PrestaShop | **Dostępna aktualizacja** |
| Informacje o zarejestrowanych klientach | Moduł (Administration) | `v2.1.0` | PrestaShop | Aktualny |
| Powiadomienia poczty | Moduł (Administration) | `v3.0.1` | PrestaShop | Aktualny |
| Rozkład sposobu dostawy | Moduł (Administration) | `v2.1.0` | PrestaShop | Aktualny |
| Konta klientów | Moduł (Administration) | `v2.1.0` | PrestaShop | Aktualny |
| Konto PrestaShop | Moduł (Administration) | `v8.0.9` | PrestaShop | **Dostępna aktualizacja** |
| Najlepsze bony rabatowe | Moduł (Administration) | `v2.1.0` | PrestaShop | Aktualny |
| Mapa strony Google | Moduł (Administration) | `v5.0.0` | PrestaShop | Aktualny |
| Newsletter | Moduł (Administration) | `v2.1.0` | PrestaShop | Aktualny |
| Kopalnia danych dla statystyk | Moduł (Administration) | `v2.1.2` | PrestaShop | Aktualny |
| PrestaShop Marketplace in your Back Office | Moduł (Administration) | `v5.2.2` | PrestaShop | **Dostępna aktualizacja** |
| Pulpit Celów | Moduł (Administration) | `v2.0.4` | PrestaShop | **Dostępna aktualizacja** |
| Statystyki katalogu | Moduł (Administration) | `v2.0.5` | PrestaShop | Aktualny |
| Pokaż powiadomienia o nowych zamówieniach | Moduł (Administration) | `v2.1.4` | PrestaShop | Aktualny |
| Pulpit Aktywności | Moduł (Administration) | `v2.1.1` | PrestaShop | **Dostępna aktualizacja** |
| Najlepsze marki | Moduł (Administration) | `v2.0.4` | PrestaShop | Aktualny |
| Strony nie znalezione | Moduł (Administration) | `v3.0.0` | PrestaShop | **Dostępna aktualizacja** |
| Wyszukiwarka sklepu | Moduł (Administration) | `v2.1.0` | PrestaShop | **Dostępna aktualizacja** |
| Najlepsze kategorie | Moduł (Administration) | `v2.1.0` | PrestaShop | Aktualny |
| PrestaShop EventBus | Moduł (Administration) | `v4.0.13` | PrestaShop | **Dostępna aktualizacja** |
| Update Assistant | Moduł (Administration) | `v7.6.7` | PrestaShop | Niezainstalowany |
| Lista dostawców | Moduł (Design & Navigation) | `v1.0.7` | PrestaShop | Aktualny |
| Blok - ostatnio przeglądane produkty | Moduł (Design & Navigation) | `v1.2.5` | PrestaShop | **Dostępna aktualizacja** |
| Lista marek | Moduł (Design & Navigation) | `v1.0.5` | PrestaShop | Aktualny |
| Theme Customization | Moduł (Design & Navigation) | `v1.2.5` | PrestaShop | Aktualny |
| Sprzedaż łączona | Moduł (Promotions & Marketing) | `v2.0.3` | PrestaShop | Aktualny |
| PS Social with Facebook and Instagram | Moduł (Promotions & Marketing) | `v1.38.17` | PrestaShop | **Dostępna aktualizacja** |
| Produkty tej samej kategorii | Moduł (Promotions & Marketing) | `v1.0.8` | PrestaShop | **Dostępna aktualizacja** |
| Marketing with Google | Moduł (Promotions & Marketing) | `v1.75.5` | PrestaShop | **Dostępna aktualizacja** |
| Płatności elektroniczne | Moduł (Payment) | `v2.2.1` | PrestaShop | **Dostępna aktualizacja** |
| PrestaShop Checkout | Moduł (Payment) | `v9.4.3.3` | PrestaShop | **Dostępna aktualizacja** |
| Czek | Moduł (Payment) | `v2.1.0` | PrestaShop | Aktualny |
| Płatność przy odbiorze | Moduł (Payment) | `v2.0.1` | PrestaShop | **Dostępna aktualizacja** |
| PrestaShop Shipping | Moduł (Shipping & Logistics) | `v2.0.9` | PrestaShop | Aktualny |
| Klient dystrybucji API | Moduł (Traffic & Marketplaces) | `v2.1.1` | PrestaShop | Aktualny |
| Lista linków | Moduł (Theme modules) | `v7.0.1` | PrestaShop | Aktualny |
| Łącze klienta „Zaloguj się” | Moduł (Theme modules) | `v2.0.5` | PrestaShop | Aktualny |
| Odnośniki do mediów społecznościowych | Moduł (Theme modules) | `v2.3.3` | PrestaShop | **Dostępna aktualizacja** |
| Baner | Moduł (Theme modules) | `v2.1.2` | PrestaShop | **Dostępna aktualizacja** |
| Blok nowych produktów | Moduł (Theme modules) | `v1.0.5` | PrestaShop | **Dostępna aktualizacja** |
| Blok najczęściej kupowanych | Moduł (Theme modules) | `v1.0.7` | PrestaShop | **Dostępna aktualizacja** |
| Formularz kontaktowy | Moduł (Theme modules) | `v4.4.3` | PrestaShop | **Dostępna aktualizacja** |
| Oficjalna zgodność z RODO | Moduł (Theme modules) | `v1.4.3` | PrestaShop | **Dostępna aktualizacja** |
| Menu główne | Moduł (Theme modules) | `v2.3.6` | PrestaShop | Aktualny |
| Produkty polecane | Moduł (Theme modules) | `v2.1.6` | PrestaShop | **Dostępna aktualizacja** |
| Slider zdjęć | Moduł (Theme modules) | `v3.2.2` | PrestaShop | Aktualny |
| Blok walut | Moduł (Theme modules) | `v2.1.1` | PrestaShop | Aktualny |
| Informacje kontaktowe | Moduł (Theme modules) | `v3.3.3` | PrestaShop | **Dostępna aktualizacja** |
| Bezpieczeństwo Klienta | Moduł (Theme modules) | `v5.1.4` | PrestaShop | **Dostępna aktualizacja** |
| Subskrypcja biuletynu | Moduł (Theme modules) | `v2.8.3` | PrestaShop | **Dostępna aktualizacja** |
| Łącza drzewa kategorii | Moduł (Theme modules) | `v3.0.2` | PrestaShop | Aktualny |
| Blok wyboru języka | Moduł (Theme modules) | `v2.1.3` | PrestaShop | Aktualny |
| Komentarze produktu | Moduł (Theme modules) | `v8.0.0` | PrestaShop | **Dostępna aktualizacja** |
| Nawigacja fasetowa | Moduł (Theme modules) | `v4.0.3` | PrestaShop | **Dostępna aktualizacja** |
| Moje konto - blok | Moduł (Theme modules) | `v3.2.0` | PrestaShop | Aktualny |
| Niestandardowy blok tekstowy | Moduł (Theme modules) | `v4.2.2` | PrestaShop | Aktualny |
| Koszyk | Moduł (Theme modules) | `v3.0.0` | PrestaShop | Aktualny |
| Przyciski udostępniania w mediach społecznościowych | Moduł (Theme modules) | `v2.1.3` | PrestaShop | Aktualny |
| Pasek Szukania | Moduł (Theme modules) | `v2.1.4` | PrestaShop | Aktualny |
| Blok promocji | Moduł (Theme modules) | `v1.0.3` | PrestaShop | **Dostępna aktualizacja** |
| Lista życzeń | Moduł (Theme modules) | `v3.0.2` | PrestaShop | **Dostępna aktualizacja** |
</details>

### Podsumowanie (G1)
- **Usunięte nieużywane moduły:** *PS Social with Facebook and Instagram*, *Marketing with Google*, *Update Assistant* — zostawiono tylko moduły potrzebne do działania sklepu.
- **Zaktualizowane moduły:** w zakładce *Moduły* zaktualizowano aktywne moduły: *Oficjalna zgodność z RODO*, *Formularz kontaktowy*, *Nawigacja fasetowa*, *Płatności elektroniczne*, *Płatność przy odbiorze*.
- **Motywy:** zostawiono aktywny `Classic 3.0.5` oraz jeden zapasowy `Hummingbird 1.0.1`.
- **Auto-update:** PrestaShop 9 nie ma wbudowanego mechanizmu automatycznych aktualizacji — aktualizacje core i modułów wykonuje się ręcznie po wcześniejszym wykonaniu kopii zapasowej, żeby uniknąć awarii sklepu.

#### Użycie AI
Pomoc w wygenerowaniu tabeli wszystkich dostępnych modułów w sklepie na podstawie zrzutu ekranu z panelu administracyjnego.

## L06 B3 Dostępność checkoutu
# Wybór sposobu dostawy z klawiatury 2.4.7 Widoczny fokus (AA)
- Na początku wydawało się, że nie da się przełączyć kuriera klawiszem `Tab`, ale po wejściu do grupy opcji dostawy zmiana działa poprawnie strzałkami (`↑`/`↓`). Jedyny problem to słabo widoczny fokus na wybranej opcji, więc łatwo przeoczyć, że jest już aktywna.
Poprawa: Dodanie wyraźniejszego `outline` na `:focus-visible` dla kontrolek i etykiet dostawy w CSS.
# checkbox WCAG 2.2: 2.1.1 Klawiatura A
- Brak mozliwości zaznaczenia checkboxa w celu zfinalizowania zakupów. `Tab` podświetla jedynie link do regulaminu a nie do pola checkbox
  Poprawa: Nalezy sprawić, żeby checkbox nie był ukryty przez `display: none`(bo wtedy Tab go pomija) tylko schowany wizualnie w CSS aby dalej działał dla klawiatury.
# Okno modalne regulaminu WCAG 2.2: 2.4.3 Kolejność fokusu, A
- Po otwarciu linku *warunkami świadczenia usług* klawiszem `Enter` wyskakuje okienko z regulaminem, ale fokus nie przenosi się do środka okna. Żeby go zamknąć klawiaturą, trzeba przeklikać `Tabem` całą stronę od początku, żeby w końcu trafić na przycisk `×`.
Poprawa: Po otwarciu okna modalnego fokus powinien automatycznie przeskakiwać na przycisk zamykania `×` (albo do wnętrza okna), a po zamknięciu wracać do linku, który je otworzył. Dodatkowo warto obsłużyć zamykanie klawiszem `Esc`.

## L06 B2 Tabela porównawcza

<table>
  <caption>WooCommerce vs PrestaShop 9 - porównanie (MP3)</caption>
  <thead>
    <tr><th scope="col">Kryterium</th><th scope="col">WooCommerce</th>
      <th scope="col">PrestaShop 9</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">Architektura</th><td>Wtyczka WordPressa</td>
      <td>Samodzielna aplikacja</td></tr>
    <tr><th scope="row">Środowisko lab</th><td>Playground</td>
      <td>Codespaces + Docker</td></tr>
    <tr><th scope="row">Warianty produktu</th><td>Atrybuty i wariacje ustawiane w produkcie np cena i stan dla każdego</td>
      <td>Kombinacje generowane z atrybutów i wartości w panelu produktu</td></tr>
    <tr><th scope="row">Motyw / checkout</th><td>Motywy WP i checkout blokowy albo ze shortcode</td>
      <td>Motyw Hummingbird/Classic z gotowym checkoutem i linkami prawnymi w stopce</td></tr>
    <tr><th scope="row">API</th><td>REST API plus Store API pod koszyk i checkout</td>
      <td>Webservice API XML/JSON i nowe Admin API</td></tr>
    <tr><th scope="row">Rozszerzenia i koszty</th><td>Sam plugin darmowy, sporo darmowych wtyczek, ale lepsze dodatki są płatne</td>
      <td>Silnik darmowy, ale sporo podstawowych modułów np Omnibus, płatności, trzeba dokupić</td></tr>
    <tr><th scope="row">Treści / blog</th><td>Pełny CMS i blog z WordPressa od razu</td>
      <td>Tylko proste strony CMS typu regulamin, polityka prywatności, bez bloga w standardzie</td></tr>
    <tr><th scope="row">Wymagania serwera</th><td>Zwykły hosting PHP + MySQL i MariaDB, lżejszy na start</td>
      <td>PHP + MariaDB i MySQL, większe zużycie zasobów i trudniejsza konfiguracja</td></tr>
  </tbody>
</table>


Małej firmie z blogiem poleciłbym WooCommerce, bo to wtyczka do WordPressa i od razu ma się wygodny blog oraz edytor treści, a przy małej liczbie produktów łatwiej to utrzymać. Do sklepu na ok. 5000 produktów lepszy będzie PrestaShop 9. Jest stworzony pod e-commerce, ma lepiej poukładany katalog, kombinacje, ceny specyficzne i reguły koszyka, więc łatwiej zarządzać większym asortymentem.





## L06 B1 - Kupon, promocja i dyrektywa Omnibus

### Kupon rabatowy i cena promocyjna
- **Kupon `KAWA10`:** rabat -10% na kategorię z kawą ziarnistą, limit 1 na klienta (100 sztuk łącznie).
- **Cena promocyjna na produkcie:** na kawie *Brazylia Santos 100% Arabica (250g)* ustawiona czasowa ze zniżka -10% (od 28.12.2026 do 30.01.2027). Cena spadła z 55,35 zł na 49,82 zł brutto.

### Jak liczy się VAT po rabacie
PrestaShop przelicza VAT automatycznie od ceny po obniżce:
- Po samej promocji na produkcie: **49,82 zł brutto** w tym 9,32 zł VAT.
- Po dodaniu kuponu `KAWA10` (-4,98 zł): **44,84 zł brutto** (w tym **8,39 zł VAT**).

### Dyrektywa Omnibus
PrestaShop 9 w standardzie nie zapisuje historii cen i nie wyświetla najniższej ceny z ostatnich 30 dni przed obniżką, widać tylko przekreśloną cenę początkową i zniżkę -10%. Żeby spełnić wymóg Omnibusa, trzeba dograć osobny moduł - wtyczkę, który zapisuje zmiany cen w bazie i pokazuje ten komunikat na karcie produktu.

### Zrzuty ekranu
*(dopasuj nazwy plików, jeśli zapisałeś je inaczej)*

- **Karta produktu w promocji (brak informacji Omnibus)**
  ![Promocja na produkcie](screenshoots%20mp3/b1-produkt-promocja.png)

- **Koszyk przed użyciem kuponu `KAWA10`**
  ![Koszyk przed kuponem](screenshoots%20mp3/b1-koszyk-przed-kuponem.png)

- **Koszyk po użyciu kuponu (nowa kwota i VAT)**
  ![Koszyk po kuponie](screenshoots%20mp3/b1-koszyk-po-kuponie-vat.png)


## L06 G5 – Strony prawne i zamówienia testowe

### Strony prawne (CMS)
Utworzono 3 polskie strony prawne w wersji edukacyjnej i wyłączono widoczność domyślnych stron angielskich:
- **Regulamin** (`regulamin`)
- **Polityka prywatności** `polityka-prywatnosci`
- **Prawo odstąpienia od umowy** `prawo-odstapienia-od-umowy`, wraz ze wzorem formularza

### Integracja w sklepie
- **Stopka:** wszystkie 3 strony podpięte w bloku *INFORMACJE*.
- **Checkout:** włączone **Warunki korzystania z usługi** w **Ustawieniach zamówień** i powiązane ze stroną **Regulamin** (obowiązkowy checkbox akceptacji przed złożeniem zamówienia).

### Zamówienia testowe
- YADMKDKZZ: Brazylia Santos 250g (1 szt.), 55,35 zł brutto (VAT 10,35 zł), odbiór osobisty, płatność przy odbiorze.
- XUNDAYDUF: Espresso Tradizionale (1 szt.) + filtry V60 (2 szt.), 110,88 zł brutto (VAT 14,88 zł), kurier 15,99 zł, przelew testowy.

### Zrzuty ekranu (`screenshoots mp3/`)
- `Stopka-i-regulamin.png` – stopka i strona Regulaminu
- `g5-Regulamin.png` - strona Regulaminu otwarta z linku
- `g5-koszyk.png` – koszyk z produktami i cenami brutto
- `g5-checkout-wybórkuriera.png` – checkout (wybór kuriera)
- `g5-checkboxRegulaminu.png` – checkout (Hummingbird) z akceptacją warunków
- `g5-zamówienie1.png` – potwierdzenie zamówieniaz danymi do przelewu testowego
- `g5-zamówienie2.png` – potwierdzenie zamówienia odbiór osobisty


## L06 G4
- dodano strefę wysyłki z  dwiema metodami kurier oraz odbiór osobisty.
- włączono płatności

## Test w koszyku - zrzuty ekranu

### Dostawa i próg darmowej wysyłki (powyżej 150 zł)
![Metody dostawy w koszyku](screenshoots%20mp3/PShop%20koszyk%201.png)

### Potwierdzenie zamówienia testowego
![Potwierdzenie zamówienia](screenshoots%20mp3/Pshop%20koszyk%202.png)

### Dane do przelewu testowego
![Płatność przelewem testowym](screenshoots%20mp3/Pshop%20koszyk%203.png)


## L06 G2 G3
## Zakres konfiguracji
- Lokalizacja i waluta: Język polski, waluta PLN.
- Podatki VAT: Reguły podatkowe 23%, 8% oraz 5% zweryfikowane w koszyku.
- *Katalog produktów:*
  - Produkty proste (*Kawa mielona Espresso Tradizionale*, *Zestaw filtrów papierowych V60*, *Poradnik domowego baristy*).
  - Produkty z kombinacjami: *Kawa ziarnista Brazylia Santos 100% Arabica* (atrybut **Gramatura**: `250g`, `500g`, `1000g`) oraz *Kubek termiczny stalowy Barista* (atrybut **Kolor**: `Czarny`, `Biały`, `Srebrny`).
## Użycie AI
- Generowanie nazw produktów, zdjęć, indeksów i cen.


> **Nawigacja po repozytorium:**
> - Gałąź `mp2` — ukończony projekt MP2 (WordPress: motywy `mf-child` i `ziarno-i-kawa`).
> - Gałąź `main` — kontynuacja prac: projekt MP3 (PrestaShop, L06–L07).


## Karta Projektu MP2 - Ziarno&Kawa

## MP2 — Podsumowanie własnych motywów (mf-child i ziarno-i-kawa L04–L05)
W ramach laboratoriów L04–L05 przygotowałem dwa motywy w wp-content/themes/ : motyw potomny mf-child (na bazie Twenty Twenty-One) oraz motyw blokowy ziarno-i-kawa.

### Struktura motywu potomnego (wp-content/themes/mf-child/)
- style.css — nagłówek motywu potomnego (Template: twentytwentyone) i style dla wariantów bloków (mf-cien, mf-karta).
- functions.php — ładowanie stylów rodzica i potomka (funkcje z prefiksem mf_), rejestracja stylów bloków (register_block_style) i dynamicznego bloku (register_block_type).
- page-o-nas.php — własny szablon strony „O nas”.
- languages/ — katalog na pliki tłumaczeń motywu.
- blocks/info-firmy/ (block.json, index.asset.php, index.js, render.php) — dynamiczny blok wyświetlający nazwę firmy i klikalny numer telefonu.

### Struktura motywu blokowego (wp-content/themes/ziarno-i-kawa/)
- theme.json — ustawienia kolorów, czcionek i stylów dla strony Ziarno&Kawa.
- templates/ (index.html, archive.html, 404.html, single.html, page.html) — szablony stron.
- parts/ (header.html, footer.html) — nagłówek i stopka.
- patterns/ — własne wzorce bloków dla sekcji kawiarni i palarni.
- styles/ (ciemny.json, sezonowy.json) — dodatkowe warianty kolorystyczne motywu.

### Decyzje projektowe i zmiany względem motywu bazowego oraz MP1
- Motyw potomny zamiast edycji oryginału (L04): Zamiast grzebać w plikach Twenty Twenty-One, zrobiłem motyw potomny mf-child z prefiksem mf_, żeby aktualizacje motywu nie nadpisały moich zmian.
- Zmiany względem MP1 (L04-L05): W MP1 strona Ziarno&Kawa działała na domyślnym motywie blokowym Twenty Twenty-Five. W MP2 dodałem własny kod — szablon page-o-nas.php, katalog languages/ oraz dwa style bloków (mf-cien i mf-karta) z poprawionym kontrastem pod WCAG 2.2.
- Motyw blokowy FSE (L05): Przy pomocy wtyczki Create Block Theme stworzyłem osobny motyw ziarno-i-kawa z własnym theme.json, szablonami (index, archive, 404), częściami header i footer, wzorcami w patterns/ oraz dwoma wariantami stylów (ciemny.json, sezonowy.json).
- Dynamiczny blok bez npm (L05 B1-B3): Blok mf-child/info-firmy działa bez budowania przez Node/npm — używa block.json, ServerSideRender w index.js i renderowania w render.php z esc_html() oraz esc_url(). Dzięki temu zmiana nazwy lub telefonu aktualizuje się od razu na stronie „O nas” i w stopce.

# L04
# Zad G1 utworzono szkielet motywu. Motyw zgodnie z instrukcją widoczny jest w zakładce motywy.

# zad G2
  Po dodaniu templates/index.html witryna wyswietla treść bez urwanego tekstu. Strona ładuje pełną treść z sekcji Hero oraz reszty sekcji. Obrazy załadowały się poprawnie.

# Typy widoku szablonów każdej witryny:

  -Strona główna, używany szablon page.html
  -Podstrony (O nas, Oferta, Kontakt Polityka prywatności) używaja widoku page.html
  -Podstrona Aktualności (wpisy blogowe) widok szablonu index.html
  -Wpisy na stronie Aktualności widok szablonu single.html
  -Kategorie wpisów widok archive.html
  -Szablon 404 po sprawdzeniu w szablonach/Templates wyswietla widok 404.html

# Uzycie Ai
-Pomoc przy wyjaśnieniu hierarchi szablonów motywów blokowych i pomoc w przygotowaniu plików HTML szablonów.

- Wkład własny: utworzenie i konfiguracja plików w Codespace, dostosowanie treści, weryfikacja każdego widoku w edytorze Wordpress


# zad G3
  - Zmodyfikowano część szablonu w header. Ciemnozielone tło oraz tytuł- kolor marki zmieniono na kremowy z czarnego.
  - Użyłem wtyczki Create Block Theme żeby przenieść zmiany bezpośrednio do pliuków motywu w repozytorium.
  - Zweryfikowałem zmiany poleceniem git status i git diff
  - Dodałem reguły ignorowania paczek zip/
  - wyexportowałem motyw do zip ziarno i kawa zip za pomoca wtyczki.
  - W playground zainstalowałem i aktywowałem paczkę zip w czystym playground co potwierdziło zmianę palety kolorów.

# B1 Warianty stylu.
  - Utworzono katalog styles w motywie ziarno-i-kawa i zapisano dwa warianty ciemny.json i sezonowy.json z zachowaniem 5 slugów z theme.json.
  - Raport z Wave potwierdza kontrast ratio minimum 4.5:1.
  - Przykładowo wariant ciemny.json. Kalkulator contrastu Wave pokazuje zestawienie kolorów dla tekst #F5EFE6 i tła #16110E wynik 16.39:1 - pass
  - Dla wariantu sezonowy.json. Kontrast tekstu #241711 i tło #FDF8F3 wynik 16.5:1 pass

# Uzycie Ai dla B1
 - Wygenerował propozycje dla palet kolorystycznych. Kody # dla wariantu ciemnego i sezonowego dopasowanych do istniejących slugów w theme.json

 # Poprawki ai
 - Wyliczał mi wstępnie przykładowy kontrast dla wariantów. Więc po sprawdzeniu w kalkulatorze Wave wyniki były różne.

  # L05 G1 
  - Stworzono folder mf-child z plikami style.css i functions.css.
  - aktywowano motyw potomny.
  - Kolory i krój nagłówków zmienione zgodnie z ziarno-i-kawa/theme.json
  # Użycie AI dla L05 G1
  - Wygenerowanie kodu CSS do zmiany kroju nagłówków oraz koloru linków w pliku style.css, motywu potomnego mf-child.
  - Poprawki: ręczne dopasowanie koloru akcentu #8C4A27 oraz tła #FAF6F0 i tekstu #2C1E16 do dokładnych wartości z pliku ziarno-i-kawa/theme.json z MP1.
## L05 G2
- Utworzono szablon page-o-nas.php w motywie potomnym mf-child dla strony o slugu o-nan.
- Zastosowano klasę .mf-o-nas oraz bezpieczne wyświetlanie danych esc_html, esc_url i tłumaczenia text-domain: mf-child dla sekcji z danymi palarni i godzinami otwarcia.
- Dodano dedykowane style CSS dla klasy .mf-o-nas i ramki kontaktowej .mf-company-box w pliku style.css

### Użycie AI dla L05 G2
- Wygenerowanie struktury szablonu `page-o-nas.php` z poprawną pętlą WordPress, funkcjami escapowania, internacjonalizacji oraz dedykowanych stylów CSS dla klasy .mf-o-nas.
- Poprawki: ręczne poprawianie paragrafów <p> w page-o-nas.php

## L05 G3
- Dodano w functions.php akcję after_setup_theme (mf_child_setup) ładującą tłumaczenia motywu z katalogu /languages (load_child_theme_textdomain).
- Dodano filtr excerpt_length skracający automatyczne zajawki wpisów do 22 słów.
- Dodano filtr the_content (mf_add_note) wyświetlający pod pojedynczym wpisem rzetłumaczalną i bezpieczną notkę .mf-note.
- Ostylowano klasę .mf-note w style.css zgodnie z paletą MP1.

### Użycie AI dla L05 G3
- Wygenerowanie kodu filtrów mf_excerpt_length i mf_add_note w functions.php wraz ze stylami CSS dla .mf-note.
- Poprawki: dopasowanie treści notki kontaktowej oraz stylów ramki aby pasowała wizualnie do projektu Ziarno&Kawa.

## L05 G4 ![Własne style bloków Karta i Z cieniem oraz weryfikacja kontrastu WCAG](g4-style-blokow.png)
- Zarejestrowano styl "z cieniem" dla bloku core/button oraz styl karta dla core/group.
- Sprawdzono kontrast tekstu dla grupy na stronie oferta, który wynosi 13.22 zgodnie z wymogami WCAG.

# użycie AI 
- Pomgół w wygenerowaniu kodu dla funkcji mf_register_block_styles() dla stylu mf-karta dla bloku core/group oraz stylu mf-cień dla core/button.
- Poprawki: dobór kolorów z palety MP1 #EFE8DD #2C1E16 #8C4A27 spełniających normę kontrastu WCAG 2.2 oraz weryfikacja w edytorze i DevTools

## L05 B1–B3 Zadania dodatkowe

  # Utworzono katalog blocks/info-firmy oraz pliki:
   - block.json, który zarejestrowano w functions.php przez funkcje register_block_type() 
   - index.js i i index.asset.php. Dzięki temu skrypt index.js ładuje się po bibliotekach wordpressa i korzysta z globalnych obiektów
     window.wp i ServerSideRender do podglądu na żywo w edytorze.
   - render.php wypisujący nazwe witryny oraz klilalny numer telefonu z ucieczką danych. Blok wstawiono na stronie O nas oraz do stópki w obszarze widżetów

  # Dlaczego blok jest dynamiczny a nie statyczny?
  - Blok nie zapisuje gotowego kodu HTML w bazie danych save() zwraca null, lecz przy każdym wyświetleniu strony generuje go na żywo na serwerze w pliku render.php. Dzięki temu zmiana nazwy firmy lub numeru telefonu w jednym miejscu od razu aktualizuje się wszędzie (na stronie „O nas” i w stopce), bez ręcznego poprawiania każdej podstrony.


### Użycie AI dla L05 B1–B3
- Pomoc we wdrożeniu gotowej struktury plików block.json, index.asset.php, index.js, render.php z instrukcji zadania dla bloku mf-child/info-firmy oraz rejestracji w functions.php.
- Poprawki: dostosowanie numeru telefonu do projektu Ziarno&Kawa, weryfikacja escapingu esc_html`, `esc_url oraz osadzenie bloku na stronie „O nas” i w stopce.






Karta projektu MP1 - Ziarno&Kawa
**info**
# Wersja projektu MP1 znajduje się w gałęzi mp1. Dalej na gałęzi Main rozwijane są zadania do MP2

## Podgląd projektu przez link (WordPress Playground)
https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/Sunusius/cms-lab/main/blueprint.json


### 1. Fikcyjna firma

Nazwa: Kawiarnia Ziarno&Kawa

Czym się zajmuje:
Lokalna kawiarnia. Na miejscu kawa parzona, domowe ciasta, sprzedaż paczkowanej kawy ziarnistej oraz warsztaty parzenia kawy.

Klienci: Studenci, freelancerzy szukający miejsca do pracy z laptopem oraz osoby z okolicy lubiące kawe.

### 2. Persony

Persona 1: Mateusz (24 lata, student)

Cel: Chce wpaść na parę godzin popracować, napić się dobrej kawy i coś zjeść.

Problem: Nie wie, czy w lokalu jest stabilne Wi-Fi, gniazdka przy stolikach i czy można siedzieć z laptopem.

Urządzenie: Smartfon (sprawdza knajpę w drodze).

CTA: Zobacz menu i lokal

Persona 2: Kamila (32 lata, lubi kawe)

Cel: Chce kupić świeżą paczkę ziaren i dowiedzieć się, kiedy są wolne terminy na warsztaty z parzenia kawy.

Problem: W marketach brakuje ziaren z dobrych palarni, a na social mediach kawiarni ciężko znaleźć aktualny cennik i terminy warsztatów.
         
Urządzenie: Komputer/laptop w domu.

CTA: Kup kawę online/Zapisz się na warsztaty

### 3. Mapa strony

1. Strona główna
2. O nas
3. Oferta
  - Kawiarnia i menu
  - Ziarna na wynos
  - Warsztaty
4. Aktualności
5. Kontakt
6. Polityka prywatności

### 4. Dlaczego Wordpress?
Wordpress dlatego, że jest najpopularniejszy na świecie według danych z W3Techs. Udział przekraczający 63% wśród systemów zarządzania treścią. Dzięki temu jest dostępnych wiele darmowych wtyczek oraz motywów.
Nie wymaga płacenia miesięcznych subskrypcji ani prowizji od sprzedaży towarów za używanie silnika cms. Jest prostszy w użyciu niż np Drupal.
Pracownicy kawiarni mogą samodzielnie aktualizować menu na stronie bez potrzeby angażowania w to programisty dlatego, że wordpress posiada intuicyjny edytor blokowy.

### Sekcja Użycia AI
1 Występowały problemy z przekierowaniem podstron w wordpress do localhost. Ai zasugerowało utworzenie wtyczki fix-codespaces.php w katalogu wp-content/mu-plugins.

2 Konfiguracja przyjaznych adresów permalink. Pomimo ustawienia permalink na post name.
Podstrony wyrzucały błąd 404. Ai pomogło właczyć moduł mod_rewrite w serwerze Apache oraz obsługa pliku .htaccess. Serwer wyszukiwał wewnatrz kontenera plików wordpress typu podstron oferta itp nie znajdywał ich i wyrzucał błąd.
Ai wygenerowało plik w katalogu z nowymi regułami przypisywania tych zapytań. Wordpress dopiero na podstawie tych ścieżek pobierał odpowiednią treść podstrony z bazy danych.

3. Ai pomogło w wygenrowaniu kodu do podstron - układu sekcji na podstronach w oparciu o znaczniki sekcji bloków w wordpresie.

# POPRAWKI : Musiałem nanieść poprawki składniowe - Poprawa nawiasów w odpowiednich miejscach

4 Tworzenie treści graficznych jak i tekstowych.
- Ai wygenerowało obrazy.
  
# POPRAWKI: Opisy grafiki wymagały lekkiej poprawy spójności tego co jest na grafice.
- Jako że nie znam się na kawie, opisy do wpisów w blogu/ Aktualności też wygenerowało AI. 

# MP1 L03 G1
- Weryfikacja kontrastu przez DevTools zgodnie z WCAG AA
treść główna - tekst #191919 tło #FAF7F2 kontrast 16.45:1 wynik ok
linki - tekst #5C3A21 tło #FAF7F2 kontrast 9,43:1 wynik ok 
przyciski CTA tekst #FAF7F2 tło #5C3A21 kontrast 9.43:1 wynik ok
Elementy akcentujące tekst #8C4a27 tło #FAF7F2 kontrast 6.38:1 wynik ok
Nagłówek na zdjęciu Hero tekst #FFFFFF tło #1E1A17 Kontrast 17.28:1 wynik ok

# MP1 l03 G2
- Wstawiłem dodatkowy CSS zgodnie z WCAG 2.2 : focus klawiatury - weryfikacja klawiszem tab, odstep przewijania, minimalne cele dotykowe, płynna typografia nagłówka H1
- Weryfikacja RWD na szerokosci 375 px w DevTools - poprawiony pionowy odstęp między kolumnami na ekranach mobilnych i wysokość okładek.

# Użycie AI L03 G1 G2
- Przygotowanie struktur i propozycji reguł CSS w dodatkowy css
# Poprawiono
 - Weryfikacja kontrastów ręczna
 - Testy focusu i widoku mobilnego
 - Korekta CSS na urządzenia mobilne - poprawiono braki w odstępach kolumn w sekcji Dlaczego Ziarno&Kawa oraz zbyt wysokie bloki okładek. Ręcznie poprawiłem kod marginesu dolnego i zmniejszyłem wysokość

 # MP1 L03 G3
  Użycie AI
  Wygenerował regułe aditional css. Dodaliśmy bazowy kolor tła background #1E1A17 dla bloków wp-block-cover. Zbezpieczył kontrast dla białego tekstu w razie nie załadowania obrazu w tle.

  DO L03 praca własna - zdjęcia przeprowadzonego audytu w folderze zdjęcia audytu.

  # MP1 L03 G4
  ## Źródła i licencje (G4)

Wszystkie zasoby graficzne, typograficzne, wtyczki oraz oprogramowanie użyte w projekcie **Ziarno & Kawa** pochodzą z legalnych źródeł otwartego oprogramowania lub wolnych licencji:

| Kategoria | Zasób / Plik | Autor | Licencja | Link źródłowy |
| :--- | :--- | :--- | :--- | :--- |
| **System CMS** | WordPress | Społeczność WordPress | GNU GPLv2+ | https://wordpress.org/ |
| **Motyw** | Twenty Twenty-Five | WordPress.org | GNU GPLv2+ | https://wordpress.org/themes/twentytwentyfive/ |
| **Wtyczka** | Akismet Anti-spam (`wp-content/plugins/akismet`) | Automattic | GNU GPLv2+ | https://wordpress.org/plugins/akismet/ |
| **Wtyczka** | Hello Dolly (`wp-content/plugins/hello.php`) | Matt Mullenweg | GNU GPLv2+ | https://wordpress.org/plugins/hello-dolly/ |
| **Font (lokalny)** | **Lora** (`Lora-VariableFont_wght.ttf`, `Lora-Italic-VariableFont_wght.ttf`) | Cyreal (Olga Umpeleva, Alexei Vanyashin) | SIL Open Font License 1.1 (OFL) | https://fonts.google.com/specimen/Lora |
| **Font (motyw)** | **Manrope** | Mikhail Sharanda | SIL Open Font License 1.1 (OFL) | https://fonts.google.com/specimen/Manrope |
| **Font (motyw)** | **Fira Code** | Nikita Prokopov | SIL Open Font License 1.1 (OFL) | https://fonts.google.com/specimen/Fira+Code |
| **Zdjęcie 1 (Hero / Baner)** | `1fb41f88-fbfa-432e-a740-4475babdb41e.webp` | Autor z Unsplash / Openverse | Unsplash License / CC0 | https://unsplash.com/ |
| **Zdjęcie 2 (Sekcja / O nas)** | `adc6a64b-f5d8-4050-8b82-989eb6aedacc.webp` | Autor z Unsplash / Openverse | Unsplash License / CC0 | https://unsplash.com/ |
| **Zdjęcie 3 (Karta 1)** | `swieze-palenie-kawy-kolumna-1.webp` (Świeże palenie kawy) | Autor z Unsplash / Openverse | Unsplash License / CC0 | https://unsplash.com/ |
| **Zdjęcie 4 (Karta 2)** | `kolumna-2.webp` (Oferta / Kawa) | Autor z Unsplash / Openverse | Unsplash License / CC0 | https://unsplash.com/ |
| **Zdjęcie 5 (Karta 3)** | `kolumna-3.webp` (Oferta / Parzenie) | Autor z Unsplash / Openverse | Unsplash License / CC0 | https://unsplash.com/ |
| **Ikony** | Wbudowane ikony bloków WordPress (SVG) | Społeczność WordPress | GNU GPLv2+ | https://wordpress.org/ |

## Użycie AI

Narzędzia AI zostały wykorzystane pomocniczo przy weryfikacji źródeł oraz zestawieniu licencji dla użytych motywów, wtyczek, lokalnych fontów i zdjęć.

# Zadanie rozszerzone B1 L03 Formularz kontaktowy
  Formularz kontaktowy na podstronie Kontakt zrobiłem przy pomocy wtyczki Contact form 7.
  Nad samym formularzem dodałem nagłówek "Napisz do nas!", żeby cała sekcja była lepiej uporządkowana i łatwiejsza do znalezienia podczas poruszania się po nagłówkach.

  Formularz zawiera:
  - Widoczne etykiety <label> Każde pole (imie naziwsko email wiadomosć oraz RODO) ma swoją widoczną etykietę.
  Dzięki temu wiadomo od razu co wpisać. Kliknięcie w tekst etykiety aktywuje pole danej etykiety.

  - Podpowiedzi autocomplete w polach na imie i nazwisko, adres email dodałem atrybuty aoutcomplete:name oraz autocomplete:email żeby przeglądarka mogła automatycznie podpowiadać zapisane dane uzytkownika.

  - Oznaczenie wymaganych pól i komunikaty. Przy każdym wymaganym polu w tekscie etykiety dopisałem (wymagane). Zamieniłem domyslne komunikaty po angielsku na tekst po polsku.

  - Zgoda RODO, Checkbox jest domyślnie odznaczony co wymusza na użytkowniku zaznaczenie go samodzielnie.
  
  # Kryteria WCAG2.2AA Accessible Authentication

  W formularzu zrobiłęm ukryte pole pułapkę, które jest schowane poza ekranem za pomocą CSS oraz ukryte przed czytnikami ekranu. Zwykły uzytkownik tego pola nie widzi i pomija je przy przechodzeniu klawiszem TAB, natomiast bot spamujący je wypełni.

  # WCAG 2.5.8 Target Size

  Sprawdziłem wszystkie klikalne elementy w formularzu. Mają rozmiar minimum 24x24px.
  - rozmiar przycisku Wyślij wiadomość 157x06x44px
  - pola tekstowe wysokość ponad 40px - trzeba było zmienić bo przeglądarka domyślnie ustawiła na 21px. Dla pól email i imie nazwisko.

  # Test formularza
  Klawiatura - przeklikałem cały formularz przez TAB.
  axe DevTools: Przeskanowałem podstronę Kontakt wtyczką axe DevTools, która nie zgłosiła błędów.

  # B2 L03 Preferencje użytkownika
  - W sekcji Additional Css dodałem obsługę systemowych preferencji dostępności oraz linku szybkiego przejścia do treści.
  - Wyłączyłem płynne przewijanie ruchu. Skróciłem czas trwania animacji i przejść do minimum.
  - Przy systemowym trybie wysokiego kontrastu dodałem wyraźne obramowanie dla przycisków blokowych.
  - skip link znajduje się na stałe w lewym górnym rogu.
  # Testy
  - Nawigacja klawiaturą TAB  - skip link pojawia się jako pierwszy interaktywny element po wejściu na stronę i po kliknięciu ENTER przenosi bezpośrednio na główną sekcje treści.
  - Test Emulacja w DevTools. Włączyłem opcje rendering. Animacje zostały wyłączone a przyciski zachowały obramowanie.
  - Test czytnika ekranu. Nagłówki oraz etykiety pól są czytane poprawnie.



