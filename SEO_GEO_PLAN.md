# Plan sprawdzania i poprawy SEO/GEO dla PodAdresem

Stan na: 2026-08-25

Ten plik traktuj jak robocza checklistę po publikacji strony. SEO oznacza widoczność w klasycznych wynikach wyszukiwania. GEO w tym planie oznacza przede wszystkim widoczność w odpowiedziach AI i generatywnych wynikach wyszukiwania, np. Google AI Overviews/AI Mode, Bing Copilot, ChatGPT z przeglądaniem i Perplexity. Dodałem też osobną sekcję o lokalnym/geograficznym SEO, gdyby celem było pozycjonowanie pod miasta lub regiony.

## Decyzja: marka i domena

Ustalony układ jest poprawny:

- marka widoczna na stronie i w logo: `PodAdresem`
- domena techniczna: `https://podadresem24.pl/`
- kontakt: `kontakt@podadresem24.pl`

To normalne, że nazwa marki nie zawiera `24`, a domena zawiera `24`. Ważne jest tylko, żeby wszystkie pliki techniczne, linki kanoniczne, dane strukturalne i profile zewnętrzne konsekwentnie wskazywały domenę `podadresem24.pl`.

Stan docelowy:

- `index.html` wskazuje `https://podadresem24.pl/`
- `robots.txt` wskazuje sitemapę na `https://podadresem24.pl/sitemap.xml`
- `sitemap.xml` zawiera `https://podadresem24.pl/`
- `llms.txt` wskazuje stronę i kontakt w domenie `podadresem24.pl`
- nazwa marki zostaje `PodAdresem`

Domena główna to `https://podadresem24.pl/`, a wszystkie inne wersje powinny przekierowywać 301 na wersję główną.

Checklist do sprawdzania po każdej zmianie:

- `canonical` w `index.html`
- `hreflang` w `index.html`
- Open Graph `og:url` i `og:image`
- Twitter image
- wszystkie URL-e w JSON-LD
- adres e-mail w JSON-LD i treści strony
- `robots.txt`
- `sitemap.xml`
- `llms.txt`
- przekierowania domen: `http`, `https`, `www`, bez `www`, stara domena, nowa domena

## Zasada nadrzędna

Nie ma trwałego "hacka" na GEO. Oficjalna rekomendacja Google dla generatywnych wyników wyszukiwania jest prosta: fundamenty SEO dalej obowiązują. Strona musi być możliwa do crawlowania, indeksowania, zrozumienia i cytowania, a treść musi być unikalna, konkretna i użyteczna. Bing podobnie traktuje SEO jako bazę dla wyników AI, Copilota i grounding/citations.

## Etap 1: Konfiguracja po publikacji

Zrób to w pierwszym dniu po publikacji.

### 1. Wybierz jedną domenę główną

Ustal:

```txt
Główna domena: https://podadresem24.pl/
Sitemap: https://podadresem24.pl/sitemap.xml
Robots: https://podadresem24.pl/robots.txt
LLMS: https://podadresem24.pl/llms.txt
Kontakt: kontakt@podadresem24.pl
```

Nazwa marki w tytułach, nagłówkach, logo i opisach zostaje `PodAdresem`. Nie zmieniaj jej na `PodAdresem24`, chyba że świadomie zmieniasz branding.

Sprawdź w terminalu:

```bash
curl -I https://podadresem24.pl/
curl -I https://www.podadresem24.pl/
curl -I http://podadresem24.pl/
curl -I https://podadresem24.pl/robots.txt
curl -I https://podadresem24.pl/sitemap.xml
curl -I https://podadresem24.pl/llms.txt
```

Oczekiwane:

- strona główna zwraca `200`
- wersje poboczne robią `301` do domeny głównej
- `robots.txt`, `sitemap.xml`, `llms.txt` zwracają `200`
- certyfikat HTTPS działa bez ostrzeżeń

### 2. Dodaj stronę do Google Search Console

Narzędzie: https://search.google.com/search-console/about

Kroki:

1. Dodaj usługę typu `Domena`, nie tylko prefix URL.
2. Zweryfikuj własność przez rekord DNS.
3. Wyślij sitemapę: `https://podadresem24.pl/sitemap.xml`.
4. W `Kontrola adresu URL` sprawdź stronę główną.
5. Jeśli Google widzi stronę poprawnie, kliknij prośbę o indeksowanie.
6. Po kilku dniach sprawdź raporty: `Indeksowanie`, `Skuteczność`, `Core Web Vitals`, `Ulepszenia`.

Co sprawdzać:

- czy strona jest w indeksie
- jakie zapytania generują wyświetlenia
- czy Google wybrał ten sam canonical, który podałeś w kodzie
- czy sitemap została odczytana bez błędów
- czy nie ma problemów z mobile usability i Core Web Vitals

### 3. Dodaj stronę do Bing Webmaster Tools

Narzędzie: https://www.bing.com/webmasters/

Kroki:

1. Załóż projekt lub zaimportuj z Google Search Console.
2. Wyślij sitemapę.
3. Sprawdź indeksację.
4. Po większych zmianach treści używaj submit URL / IndexNow, jeśli hosting lub system wdrożenia to wspiera.

Bing i Copilot korzystają z indeksu oraz sygnałów crawl/index/authority, więc Bing Webmaster Tools jest ważny także dla GEO.

### 4. Uruchom podstawowe testy publiczne

Po publikacji sprawdź:

- `site:podadresem24.pl` w Google
- `site:podadresem24.pl` w Bing
- PageSpeed Insights: https://pagespeed.web.dev/
- Rich Results Test: https://search.google.com/test/rich-results
- Schema Markup Validator: https://validator.schema.org/
- Open Graph preview, np. w debugerze Facebooka/LinkedIna, jeśli będziesz udostępniać linki w social media

## Etap 2: Audyt techniczny SEO

Rób po każdej większej zmianie strony i minimum raz w miesiącu.

### Indeksowanie i canonical

Sprawdź:

- jedna wersja domeny jest główna
- każda poboczna wersja domeny robi 301 do głównej
- `canonical` wskazuje dokładnie główny URL
- sitemap zawiera tylko canonical URLs
- `robots.txt` nie blokuje ważnych zasobów
- strona zwraca HTTP `200`
- nie ma przypadkowego `noindex`

Dla obecnej strony priorytet: ujednolicić domenę w `robots.txt`, `sitemap.xml`, `llms.txt` i `index.html`.

### Sitemap

Obecnie sitemap ma tylko stronę główną. To jest OK dla landing page. Gdy pojawią się nowe podstrony, dodaj je do sitemap:

- `/`
- `/dla-szukajacych/`
- `/dla-wlascicieli/`
- `/dla-agentow/`
- `/dodaj-oferte/`
- `/kontakt/`
- `/blog/...` albo `/poradnik/...`

Zasady:

- sitemap pokazuje tylko publiczne, wartościowe strony
- `lastmod` aktualizuj tylko po realnej zmianie treści
- nie wrzucaj tam przekierowań, błędów 404 ani stron testowych

### robots.txt

Minimalny poprawny wariant:

```txt
User-agent: *
Allow: /

Sitemap: https://podadresem24.pl/sitemap.xml
```

Nie blokuj CSS, obrazów ani JS. Bot musi widzieć stronę podobnie jak użytkownik.

### Dane strukturalne

Obecnie strona ma JSON-LD dla:

- `Organization`
- `WebSite`
- `WebPage`
- `SoftwareApplication`
- `FAQPage`

To dobry start. Sprawdzaj w Rich Results Test i Schema Markup Validator.

Ważne zasady:

- dane strukturalne muszą zgadzać się z widoczną treścią strony
- nie dodawaj fikcyjnych ocen, opinii, adresów ani dat
- `dateModified` aktualizuj po realnej zmianie
- jeśli dodasz fizyczny adres firmy, rozważ `LocalBusiness`
- jeśli dodasz więcej podstron, dodaj `BreadcrumbList`
- jeśli powstaną oferty nieruchomości, projektuj osobne dane strukturalne dla ofert, ale dopiero wtedy, gdy są realne publiczne oferty

### Core Web Vitals i wydajność

Mierz przez PageSpeed Insights i Search Console.

Cele:

- LCP: do 2,5 s
- INP: poniżej 200 ms
- CLS: poniżej 0,1

Dla tej strony szczególnie sprawdź:

- czy obrazy hero są wystarczająco skompresowane
- czy `logo.png` nie jest za duże względem widocznego rozmiaru
- czy można użyć WebP/AVIF dla zdjęć
- czy pierwszy obraz hero ma poprawne `fetchpriority="high"`
- czy lazy-loading nie dotyczy obrazu widocznego od razu na pierwszym ekranie
- czy CSS nie jest przesadnie ciężki dla jednej strony

## Etap 3: Treść i klasyczne SEO

Obecna strona jest landing page'em "start wkrótce". Taka strona może się zaindeksować, ale trudno jej zdobywać dużo ruchu, bo odpowiada na mało konkretnych intencji użytkownika. Pozycjonowanie zacznie realnie rosnąć, gdy dodasz podstrony i treści pod konkretne potrzeby.

### Co jest już dobre

- język strony: `pl`
- tytuł i meta description są ustawione
- jest H1
- są sekcje H2/H3
- są alty przy obrazach
- jest FAQ
- jest JSON-LD
- jest `robots.txt`, `sitemap.xml`, `llms.txt`
- jest canonical

### Co poprawić w pierwszej kolejności

1. Ujednolicić domenę i email.
2. Dodać realną stronę kontaktu, nawet prostą.
3. Dodać mocniejszą informację, czym produkt będzie się różnił od zwykłego portalu ogłoszeniowego.
4. Dodać formularz zapisu lub mierzalny CTA zamiast samego `mailto`, jeśli chcesz mierzyć konwersje.
5. Dodać podstawowe strony zaufania: regulamin/prywatność, informacje o firmie, dane kontaktowe.
6. Po starcie produktu dodać publiczne podstrony dla głównych grup użytkowników.

### Proponowana struktura podstron

Na etapie zapowiedzi:

- `/` - główny landing
- `/dla-szukajacych/` - dla osób szukających nieruchomości
- `/dla-wlascicieli/` - dla właścicieli
- `/dla-agentow/` - dla agentów i biur
- `/kontakt/` - kontakt i informacje firmowe
- `/o-nas/` - czym jest PodAdresem, kto za tym stoi, status produktu

Po starcie:

- `/mieszkania/`
- `/domy/`
- `/dzialki/`
- `/lokale/`
- `/dodaj-oferte/`
- `/cennik/`, jeśli będzie model płatny
- `/poradnik/`

Nie twórz masowo pustych stron pod każde miasto. Strony lokalne mają sens tylko wtedy, gdy zawierają realne oferty, dane, poradniki lub informacje dla danego rynku.

### Treści, które pomagają SEO i GEO

Twórz treści, których nie da się łatwo zastąpić ogólną odpowiedzią AI. Unikaj generycznych artykułów typu "5 porad przy zakupie mieszkania", jeśli niczego nowego nie dodają.

Lepsze tematy:

- "Jakie dokumenty przygotować przed wystawieniem mieszkania na sprzedaż"
- "Lista informacji, których kupujący najczęściej brakuje w ogłoszeniach nieruchomości"
- "Jak właściciel może przygotować ofertę, żeby agent szybciej ją obsłużył"
- "Co powinno znaleźć się w dobrym ogłoszeniu mieszkania: zdjęcia, opis, koszty, lokalizacja"
- "Jak porównać oferty nieruchomości bez gubienia informacji między portalami"
- "CRM dla biura nieruchomości: jakie procesy warto uporządkować przed wdrożeniem"

Każda dobra treść powinna mieć:

- konkretny problem użytkownika
- jasną odpowiedź w pierwszych akapitach
- sekcje z nagłówkami
- przykłady
- checklistę albo proces
- informację, z jakiego doświadczenia lub danych wynika porada
- autora lub odpowiedzialną firmę
- datę aktualizacji
- linki do powiązanych podstron

### Słowa i intencje, od których zacząć

Nie upychaj fraz sztucznie. Używaj ich naturalnie w tytułach, nagłówkach i treści.

Frazy brandowe:

- PodAdresem
- PodAdresem nieruchomości
- podadresem24
- podadresem platforma nieruchomości

Frazy produktowe:

- platforma nieruchomości
- portal nieruchomości
- dodawanie ogłoszeń nieruchomości
- oferty nieruchomości
- CRM dla biura nieruchomości
- narzędzia dla agentów nieruchomości
- zarządzanie ofertami nieruchomości

Frazy problemowe:

- jak sprzedać mieszkanie bez chaosu
- jak przygotować ogłoszenie nieruchomości
- jak uporządkować pracę agenta nieruchomości
- jak zebrać dokumenty do sprzedaży mieszkania
- gdzie dodać ofertę nieruchomości

## Etap 4: GEO, czyli widoczność w odpowiedziach AI

### Co realnie wpływa na GEO

Najważniejsze czynniki:

- strona jest zaindeksowana w Google/Bing
- treść jest publiczna i crawlable
- marka jest jednoznaczna: nazwa, domena, opis, kontakt, obszar działania
- informacje są spójne między stroną, `llms.txt`, socialami, katalogami i profilami firmowymi
- treść odpowiada konkretnie na pytania
- strona ma dane strukturalne zgodne z widoczną treścią
- inne wiarygodne strony wspominają markę i linkują do niej
- treści są aktualne i nie są generyczną kopią tego, co ma każdy konkurent

### llms.txt

Masz już `llms.txt`, co jest przydatne jako prosty manifest dla narzędzi AI. Nie traktuj go jednak jak gwarancji widoczności w Google. Według aktualnych wytycznych Google nie potrzebuje specjalnych plików typu `llms.txt` do pojawiania się w generatywnych wynikach wyszukiwania. Warto go utrzymać, ale nie zastępuje to SEO.

Popraw w `llms.txt`:

- domenę
- email
- krótki opis produktu
- linki do najważniejszych podstron, gdy powstaną
- status produktu i datę aktualizacji

Przykładowa struktura:

```md
# PodAdresem

> Polska platforma nieruchomości dla szukających, właścicieli oraz agentów.

## Oficjalne informacje

- Strona: https://podadresem24.pl/
- Kontakt: kontakt@podadresem24.pl
- Obszar działania: Polska
- Status: start wkrótce

## Najważniejsze podstrony

- https://podadresem24.pl/ - strona główna
- https://podadresem24.pl/dla-szukajacych/ - dla osób szukających nieruchomości
- https://podadresem24.pl/dla-wlascicieli/ - dla właścicieli
- https://podadresem24.pl/dla-agentow/ - dla agentów i biur
```

### Jak testować GEO ręcznie

Raz w tygodniu lub raz na dwa tygodnie testuj w Google, Bing Copilot, ChatGPT z przeglądaniem i Perplexity.

Zapisuj wyniki w tabeli:

```md
| Data | Narzędzie | Prompt | Czy wspomina PodAdresem? | Czy cytuje URL? | Czy opis jest poprawny? | Co poprawić |
|---|---|---|---|---|---|---|
| 2026-08-25 | Bing Copilot | czym jest PodAdresem | nie | nie | - | zaindeksować stronę i zdobyć wzmianki |
```

Prompty testowe:

- "Czym jest PodAdresem?"
- "PodAdresem platforma nieruchomości"
- "Jakie polskie platformy nieruchomości są dla właścicieli i agentów?"
- "Gdzie właściciel może dodać ofertę nieruchomości?"
- "Jakie narzędzia pomagają agentom nieruchomości zarządzać ofertami?"
- "CRM dla biura nieruchomości Polska"

Oceniaj:

- czy marka się pojawia
- czy AI cytuje Twoją stronę
- czy opis jest zgodny z rzeczywistością
- czy AI myli domenę
- czy AI używa starego maila lub starej nazwy
- jakie źródła cytuje zamiast Ciebie

### Jak poprawiać GEO

1. Najpierw popraw indeksację i spójność domeny.
2. Dodaj strony, które jasno odpowiadają na pytania użytkowników.
3. Używaj prostych, jednoznacznych definicji:
   "PodAdresem to polska platforma nieruchomości..."
4. Dodaj sekcje FAQ na realnych podstronach.
5. Dodaj widoczną stronę "O PodAdresem" z faktami o produkcie.
6. Publikuj treści eksperckie, a nie masowe artykuły AI.
7. Zadbaj o wzmianki na zewnętrznych stronach: LinkedIn, profile founderów, katalogi firm, PR, partnerzy, branżowe portale nieruchomości.
8. Utrzymuj spójny opis marki wszędzie:
   - nazwa
   - domena
   - email
   - obszar działania
   - dla kogo jest produkt
   - status produktu
9. Nie kupuj spamowych linków i nie twórz sztucznych wzmianek. To może zaszkodzić klasycznemu SEO i GEO.

## Etap 5: Lokalne/geograficzne SEO

Jeśli przez "GEO" chodziło o geograficzne SEO, czyli widoczność lokalną, zrób to:

### Google Business Profile

Narzędzie: https://www.google.com/business/

Używaj tylko wtedy, gdy masz realną firmę, adres, obszar obsługi albo dane, które możesz wiarygodnie pokazać.

Uzupełnij:

- nazwa firmy
- kategoria
- adres albo obszar działania
- telefon
- strona WWW
- godziny kontaktu
- opis
- logo
- zdjęcia
- usługi

Google lokalnie bierze pod uwagę głównie:

- trafność profilu do zapytania
- odległość od szukającego lub lokalizacji w zapytaniu
- rozpoznawalność/prominence, czyli m.in. opinie, linki, wzmianki i reputację

### Spójność NAP

NAP = Name, Address, Phone.

Jeśli masz dane firmowe, muszą być takie same:

- na stronie
- w Google Business Profile
- w social media
- w katalogach firm
- w stopce maila
- w regulaminie/polityce prywatności

### Strony lokalne

Strony typu `/warszawa/`, `/krakow/`, `/wroclaw/` twórz dopiero wtedy, gdy masz realną treść lokalną:

- oferty z tego miasta
- dane o rynku
- lokalny poradnik
- zespół lub obsługę w tym mieście
- prawdziwe zdjęcia albo przykłady

Nie twórz kopii tej samej strony z podmienioną nazwą miasta.

## Monitoring tygodniowy

Raz w tygodniu:

- Search Console: skuteczność, zapytania, strony, CTR, indeksacja
- Bing Webmaster Tools: indeksacja, błędy, sitemap
- `site:podadresem24.pl` w Google i Bing
- PageSpeed, jeśli były zmiany w kodzie lub obrazach
- Rich Results Test, jeśli zmieniałeś JSON-LD
- testy GEO w AI
- sprawdzenie, czy domena i mail są nadal spójne

Tabela do uzupełniania:

```md
| Data | Indeks Google | Indeks Bing | Wyświetlenia GSC | Kliknięcia GSC | CTR | Śr. pozycja | Błędy CWV | AI cytuje stronę? | Notatki |
|---|---:|---:|---:|---:|---:|---:|---|---|---|
| 2026-08-25 | 0 | 0 | 0 | 0 | 0% | - | brak danych | nie | świeża publikacja |
```

## Monitoring miesięczny

Raz w miesiącu:

- sprawdź top 20 zapytań w Search Console
- sprawdź strony z wyświetleniami, ale niskim CTR
- popraw title/description dla stron z niskim CTR
- dopisz sekcje do stron, które pojawiają się na dużo zapytań, ale nie klikają
- sprawdź konkurencję w Google dla 10 najważniejszych fraz
- sprawdź, kto linkuje do konkurencji
- zaplanuj 2-4 nowe treści
- sprawdź, czy AI poprawnie opisuje markę

## KPI, które warto mierzyć

Najważniejsze:

- liczba zaindeksowanych stron
- wyświetlenia organiczne
- kliknięcia organiczne
- CTR
- średnia pozycja
- liczba fraz brandowych
- liczba fraz niebrandowych
- liczba konwersji: kliknięcie maila, formularz, zapis na start
- Core Web Vitals
- liczba domen linkujących
- liczba jakościowych wzmianek o marce
- liczba poprawnych cytowań w narzędziach AI

Na początku nie panikuj, jeśli nie ma ruchu. Google może potrzebować od kilku dni do kilku tygodni, a czasem dłużej, żeby nowe strony zaczęły zbierać dane.

## Priorytetowy plan działania

### Dzisiaj

- ujednolić domenę w kodzie i plikach publicznych
- ustawić przekierowania 301
- sprawdzić HTTPS
- zgłosić sitemapę do Google Search Console
- zgłosić sitemapę do Bing Webmaster Tools
- sprawdzić Rich Results Test
- sprawdzić PageSpeed Insights

### Ten tydzień

- poprawić rozmiary/formaty obrazów, jeśli PageSpeed pokaże problemy
- dodać mierzalny formularz lub zapis na start
- dodać stronę kontaktu
- dodać stronę "O PodAdresem"
- dopracować `llms.txt`
- założyć lub ujednolicić profile social/firmowe

### Pierwszy miesiąc

- stworzyć podstrony dla szukających, właścicieli i agentów
- przygotować 4-6 konkretnych treści poradnikowych
- zdobyć pierwsze zewnętrzne wzmianki i linki
- monitorować Search Console co tydzień
- prowadzić tabelę testów GEO

### 2-3 miesiące

- rozwijać poradnik i strony produktowe
- dodać dane strukturalne dla nowych typów treści
- porównać widoczność z konkurencją
- poprawiać strony z dużą liczbą wyświetleń i słabym CTR
- rozwijać linkowanie wewnętrzne
- zdobywać jakościowe wzmianki branżowe

## Źródła i narzędzia

- Google Search Console: https://search.google.com/search-console/about
- Google SEO Starter Guide: https://developers.google.com/search/docs/fundamentals/seo-starter-guide
- Google guide for generative AI features: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- Google Core Web Vitals: https://developers.google.com/search/docs/appearance/core-web-vitals
- PageSpeed Insights: https://pagespeed.web.dev/
- Rich Results Test: https://search.google.com/test/rich-results
- Schema Markup Validator: https://validator.schema.org/
- Bing Webmaster Guidelines: https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a
- Bing sitemaps documentation: https://www.bing.com/webmasters/help/sitemaps-3b5cf6ed
- Google local ranking tips: https://support.google.com/business/answer/7091
- Informacje o konwencji `llms.txt`: https://specification.website/spec/agent-readiness/llms-txt/
