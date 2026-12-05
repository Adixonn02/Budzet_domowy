# Nasz budżet 🏠

Aplikacja do wspólnego budżetu dla pary. To aplikacja PWA: instaluje się na telefonie jak zwykła aplikacja, działa offline i szyfruje dane hasłem.

## Pliki

- `index.html`: cała aplikacja.
- `manifest.json`, `sw.js`, `icons/`: instalacja na telefonie i tryb offline.
- `supabase/schema.sql`: schemat bazy do synchronizacji (ten sam kod jest w Ustawieniach, z przyciskiem „Kopiuj SQL”).

## Jak zainstalować na telefonie

Aplikacja musi działać pod adresem **https** (np. GitHub Pages albo Netlify). Otwieranie samego pliku z telefonu nie wystarczy, bo szyfrowanie i instalacja wymagają bezpiecznego adresu.

- **Android (Chrome):** wejdź na adres aplikacji → menu (⋮) → **Zainstaluj aplikację**.
- **iPhone (Safari):** wejdź na adres aplikacji → Udostępnij → **Do ekranu początkowego**.

Po instalacji ikona „Budżet” pojawia się na ekranie głównym, a aplikacja działa także bez internetu.

## Hasło do danych

- Przy pierwszym uruchomieniu ustawiacie hasło (min. 8 znaków). Dane na telefonie i w synchronizacji są szyfrowane tym hasłem.
- Hasło pytamy **raz na telefon**. Potem telefon je pamięta i aplikacja otwiera się od razu.
- **Hasła nie da się odzyskać.** Bez niego dane są nie do odczytania. Zapisz je w menedżerze haseł.
- Ustawienia → **Zablokuj aplikację na tym telefonie** wymaga hasła przy następnym otwarciu. Warto użyć tego, gdy oddajesz telefon komuś innemu.
- Gdy wyczyścisz dane przeglądarki, aplikacja poprosi o hasło ponownie.

## Synchronizacja między telefonami (Supabase)

Jednorazowa konfiguracja, ok. 5 minut:

1. Załóż konto na supabase.com i utwórz nowy projekt (darmowy plan wystarczy).
2. W projekcie otwórz **SQL Editor → New query**, wklej zawartość `supabase/schema.sql` i kliknij **Run**.
3. Przejdź do **Project Settings → API** i skopiuj **Project URL** oraz klucz **anon public**. Nigdy nie używaj klucza `service_role`.
4. **Pierwszy telefon:** Ustawienia → Synchronizacja → **Utwórz wspólny budżet**, wpisz adres i klucz. Skopiuj kod połączenia przyciskiem „Kopiuj kod”.
5. **Drugi telefon:** otwórz aplikację, wybierz **Dołączam do budżetu partnera**, wklej kod, wybierz, kim jesteś (Osoba 1 lub Osoba 2), i ustaw **swoje hasło osobiste**. Musi być inne niż hasło partnera.

## Wspólny budżet i dane osobiste

Każda osoba ma na swoim telefonie:

- **Wspólną kasę**: wspólne wydatki (wybierz „Wspólny – z wspólnej kasy”) i wpłaty na kasę. Obie osoby widzą je tak samo.
- **Osobisty budżet**: swoje dochody, wydatki („Mój”), raty i wydarzenia. Partner ich nie widzi.

Dane osobiste szyfruje **Twoje hasło osobiste**, a wspólne klucz z kodu połączenia. Partner ma kod, więc widzi wspólną kasę, ale do Twoich danych osobistych nie ma klucza. To działa tylko wtedy, gdy hasła są różne. Aplikacja nie może tego sprawdzić, więc dbaj o to sam.

Wpłata na kasę (**Wpłać na wspólną kasę**) zmniejsza Twoje „Do dyspozycji” i zwiększa saldo kasy.

**Aktualizacja z poprzedniej wersji:** telefon, który założył budżet, wybiera „Przenieś budżet” i ustawia nowe hasło osobiste. Partner otwiera aplikację, wybiera „Dołącz ponownie” i wkleja nowy kod. Jego dane osobiste są na jego telefonie, więc dołączając ponownie, zapisze je w chmurze.

Jak to działa:

- Zmiany wysyłają się automatycznie po kilku sekundach. Aplikacja odświeża się też co 30 sekund, gdy jest otwarta.
- Gdy oboje edytujecie ten sam rekord naraz, wygrywa późniejsza zmiana. Rekordy edytowane osobno łączą się bez utraty danych.
- Usunięcia też się synchronizują.
- Bez internetu aplikacja działa normalnie. Zmiany wysyłają się po powrocie połączenia.

Ważne:

- **Kod połączenia daje dostęp do wspólnej kasy** (zawiera klucz wspólny). Nie wysyłaj go w publicznym miejscu.
- W Supabase widać tylko zaszyfrowane bloki, bez kwot i opisów.

## Kopia zapasowa

Ustawienia → **Eksportuj do pliku** tworzy kopię zaszyfrowaną osobnym hasłem, które podajesz przy eksporcie (może być inne niż hasło do danych). Import łączy dane z pliku z obecnymi i nic nie kasuje. Na drugim telefonie importujesz plik i podajesz hasło do kopii.

Przechowuj kopie w bezpiecznym miejscu. Nawet zaszyfrowana kopia jest bezwartościowa bez hasła, więc zapisz i je.

## Zdjęcia zakupów

- Przy wydatku kliknij **📷** i dodaj zdjęcie paragonu albo produktów (do 10 zdjęć na wydatek).
- Zdjęcia są zmniejszane do ok. 1600 px i szyfrowane tym samym kluczem co dane. Na telefonie są w IndexedDB, nie w zwykłych danych.
- Synchronizacja: zdjęcie wysyła się do Supabase raz (osobna tabela `budget_photos`). Drugi telefon pobiera je, gdy zobaczy wydatek. Usunięcie zdjęcia lub wydatku usuwa je na obu telefonach.
- Kopia zapasowa (plik eksportu) **nie zawiera zdjęć**. Na nowym telefonie zdjęcia pojawią się po synchronizacji.
- **Jeśli Supabase skonfigurowaliście wcześniej,** uruchomcie ponownie cały `supabase/schema.sql` w SQL Editor. Nowe funkcje zdjęć nie zmieniają istniejących tabel.

## Produkty z paragonu (odczyt ze zdjęcia)

- W oknie zdjęć wydatku kliknij **🔍 Odczytaj produkty**. Aplikacja rozpoznaje tekst na zdjęciu i pokazuje listę: nazwa i cena.
- **Sprawdź i popraw** każdą pozycję. Dopiero kliknięcie **Zapisz produkty** dodaje je do wydatku. Ponowny odczyt tego samego zdjęcia zastępuje poprzednie produkty.
- Aplikacja porównuje sumę produktów z kwotą wydatku i pokazuje różnicę.
- Odczyt działa **w telefonie**: zdjęcie nigdzie nie jest wysyłane. Silnik OCR (Tesseract) i polski model języka są w katalogu `vendor/tesseract/`, więc działają też bez internetu.
- Pierwszy odczyt ładuje silnik (ok. 11 MB, zapamiętywane w pamięci podręcznej przeglądarki). Kolejne są szybsze.
- Dokładność zależy od zdjęcia: płaski paragon, dobre światło i ostre litery dają najlepsze wyniki. Zawsze sprawdzaj wynik.
- Produkty synchronizują się między telefonami jak reszta danych.

## Zakładki

Na górze każdego ekranu są dwa okna. Wybierasz je przyciskiem:

- **Moje wydatki**: Twoje dochody, Twoje wydatki, wpłaty do wspólnej kasy, „Do dyspozycji”, wykres Twoich wydatków i Twoje kategorie.
- **Wspólne wydatki**: saldo wspólnej kasy, wspólne wydatki, wpłaty obu osób, wykres wspólnych wydatków i wspólne kategorie.

Każde okno pokazuje tylko swoje wydatki i wydarzenia, także w Budżecie, Wykresach, Raporcie i Kalendarzu. Wybór okna zapamiętuje się na tym telefonie. Ustawienia są wspólne dla obu okien.

- **Przegląd** (ekran startowy): karta „Najbliższe 14 dni” z wydarzeniami i sumą, kwota „Do dyspozycji”, dochody, wydatki, rezerwa na wydarzenia, wspólna kasa z wpłatami i budżet w miesiącu.
- **Budżet**: dochody, kategorie z ikonami, kolorami i limitami oraz lista wydatków. Przy każdym wydatku możesz od razu zmienić kategorię. Filtr pokazuje np. tylko „Bez kategorii”.
- **Cykliczne z kalendarza** (w Budżecie): każdy wydatek cykliczny (co miesiąc albo co rok) przypisujesz do kategorii. Kategoria pokazuje, ile wynosi co miesiąc (roczne dzielone przez 12).
- **Wykresy**: wykres kołowy (na co poszły pieniądze), wydane kwoty w porównaniu z limitami i trend z ostatnich 6 miesięcy.
- **Kalendarz**: wydarzenia (urodziny, prezenty, wyjazdy). Kliknij dzień, żeby zobaczyć wszystkie jego wydarzenia. Przy wybranym wydarzeniu kliknij **Opłać**, a wydatek trafi do budżetu. Jednego dnia możesz mieć kilka wydarzeń. Wydarzenia cykliczne przesuwają się same na kolejny termin.
- **Ustawienia**: imiona, synchronizacja, kopia zapasowa, blokada i dane przykładowe. Jeśli zostały zobowiązania z poprzedniej wersji, pojawi się przycisk, który zamienia je na cykliczne wydarzenia w kalendarzu.

## Kategorie

- Każde okno ma własną listę kategorii. Dodawanie, zmiana i usuwanie w jednym oknie nie zmienia drugiego.
- **Moje wydatki**: Twoje kategorie. Każda osoba ma własne, nazwy i limity może zmieniać po swojemu, a partner ich nie widzi.
- **Wspólne wydatki**: wspólne kategorie. Zmiany widzi partner, bo wspólne wydatki opisujecie wspólnymi kategoriami.
- Podpowiedź kategorii: wpisując opis wydatku (np. „Lidl”), aplikacja sama wybiera kategorię na podstawie historii i słów kluczowych. Ręczny wybór nie jest nadpisywany.
- Usunięcie kategorii nie kasuje wydatków. Trafiają do „Bez kategorii”, a w Budżecie pojawia się licznik „Do skategoryzowania”.

## Jak liczone są wartości

- **Do dyspozycji** (tylko Twoje pieniądze) = Twoje dochody − wpłaty do kasy − Twoje wydatki w miesiącu − rezerwa na Twoje wydarzenia. Limity kategorii nie wchodzą w to wyliczenie.
- **Rezerwa na wydarzenie** = kwota ÷ liczba miesięcy do terminu (minimum 1). Wydarzenie wspólne rezerwuje z kasy, nie z Twojego budżetu.
- **Wspólna kasa**: saldo = wszystkie wpłaty − wspólne wydatki. Wspólne raty nie są jeszcze liczone w saldzie kasy.
- **Raty**: rata to cykliczne wydarzenie miesięczne. Po opłaceniu termin przesuwa się na kolejny miesiąc. Gdy rat ma już nie być, usuń wydarzenie w kalendarzu.
- **Limit 0** oznacza brak limitu.
