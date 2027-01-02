# crypto

Biblioteka w języku [Sowa](https://github.com/sowalang/sowa): SHA-256, SHA-512, HMAC, szyfrowanie, base64, podpisy i tokeny JWT. Ma tylko algorytmy, które według dzisiejszej wiedzy oprą się komputerom kwantowym. Sprawdza też kody z aplikacji takich jak Google Authenticator i hasła bcrypt z baz innych aplikacji.

**Wersje 0.x są próbne.** Funkcje i typy mogą się zmienić w każdej wersji. Kod zgadza się z oficjalnymi wektorami testowymi, ale nie przeszedł niezależnego audytu.

```sh
sowa add https://github.com/sowalang/crypto
```

## Jak użyć

Strona wydaje token po zalogowaniu i potem sama go sprawdza. Wystarczy do tego jeden klucz, 32 losowe bajty w pliku poza gitem:

```sh
openssl rand 32 > keys/jwt.key
```

```toml
[resources]
keys = { type = "Files", dir = "keys" }
clock = { type = "Clock" }
```

Program czyta klucz na początku, a zły albo brakujący plik od razu go kończy:

```
key = keys.read_bytes("jwt.key") as crypto.SharedKey or return terminal.exit(1)
```

Rekord z danymi tokenu musi mieć `aud`, czyli dla kogo jest token, i `exp`, czyli do kiedy jest ważny:

```
type Session
  aud: String
  exp: Int
  sub: String

fn session_token(login: String, key: crypto.SharedKey, clock: Clock) -> String | crypto.BadClaims
  return crypto.shared_jwt(to_json(Session(aud: "sklep", exp: seconds(clock.now()) + 3600, sub: login)), key)

fn who(token: String, key: crypto.SharedKey, clock: Clock) -> String | crypto.JwtError
  claims = try crypto.read_shared_jwt(token, key, "sklep", seconds(clock.now()))
  session = claims as Session or return crypto.BadJwt
  return session.sub
```

Czas w tokenie to sekundy od początku 1970 roku w UTC. `clock.now()` daje datę i godzinę w strefie komputera, więc uruchom program z `TZ=UTC` i przelicz ją:

```
// Lata liczone od marca, bo dzień przestępny wypada wtedy na końcu roku.
fn seconds(t: DateTime) -> Int
  month = (t.month + 9) % 12
  year = t.year - month / 10
  days = year * 365 + year / 4 - year / 100 + year / 400 + (month * 306 + 5) / 10 + t.day - 719469
  return ((days * 24 + t.hour) * 60 + t.minute) * 60 + t.second
```

Wszystkie funkcje opisuje [src/crypto.sowa](src/crypto.sowa).

| Chcę | Funkcja |
|---|---|
| token, który wydaje i sprawdza ten sam program | `shared_jwt`, `read_shared_jwt` |
| token, który sprawdzają inne programy | `public_jwt`, `read_public_jwt` |
| zaszyfrować dane, np. w bazie albo w pliku | `encrypt`, `decrypt` |
| podpisać dane, żeby każdy mógł to sprawdzić | `sign`, `is_signed` |
| sprawdzić, że dane przysłał ktoś z tym samym kluczem, np. webhook | `hmac` albo `hmac_sha512`, zależnie od nadawcy, a wynik porównać przez `same` |
| nowy klucz i klucz publiczny do niego | `new_key`, `public_key` |
| skrót pliku albo tekstu | `sha256`, a gdy wymaga tego cudzy system, `sha384` albo `sha512` |
| bajty jako tekst | `base64`, a do adresów `base64url` |
| klucz z hasła, gdy wymaga tego protokół | `pbkdf2` |
| sprawdzić przy logowaniu 6 cyfr z aplikacji w telefonie | `totp_step` |
| sprawdzić hasło z bazy innej aplikacji | `bcrypt_matches` |

Hasła użytkowników zapisuj przez wbudowane `password_hash`, a nie przez `sha256`.

### Szyfrowanie danych

Klucz to 32 losowe bajty w pliku poza gitem, tak jak przy tokenach, ale osobny: `openssl rand 32 > keys/data.key`. Program czyta go na początku jako `crypto.PrivateKey`.

```
fn hidden_phone(phone: String, id: Int, key: crypto.PrivateKey, random: Random) -> Bytes
  return crypto.encrypt(to_bytes(phone), "telefon klienta " + to_json(id), key, random.token())

fn phone(data: Bytes, id: Int, key: crypto.PrivateKey) -> String | crypto.CannotDecrypt
  bytes = try crypto.decrypt(data, "telefon klienta " + to_json(id), key)
  return to_text(bytes) as String or crypto.CannotDecrypt
```

- **`about` mówi, czego dotyczą dane.** Odczyt udaje się tylko z takim samym `about`, więc kto umie zmieniać bazę, ale nie ma klucza, nie przeniesie telefonu jednego klienta do drugiego. `about` nie jest tajne i nie zapisuje się w wyniku.
- **Każda zmiana danych daje `CannotDecrypt`.** Podmiany na starszą wersję tej samej wartości `decrypt` nie wykryje.
- **Zgubionego klucza nie da się odtworzyć.** Trzymaj jego kopię osobno od kopii bazy.
- **Długość danych widać**, bo wynik jest od nich zawsze o 40 bajtów dłuższy.
- **Te same dane za każdym razem wyglądają inaczej**, więc po zaszyfrowanej kolumnie nie da się szukać.
- **Dane muszą się zmieścić w pamięci.** Jeden rdzeń szyfruje ok. 20 MB na sekundę, a krótki tekst zajmuje ok. 0,04 ms (Apple Silicon, program z `sowa build`).

### Kod z aplikacji w telefonie

Przy logowaniu dwuetapowym człowiek po haśle wpisuje 6 cyfr z aplikacji, np. Google Authenticator. Aplikacja liczy je z sekretu, który dostała od twojego programu. Dla każdego konta zapisz sekret i numer ostatniego użytego kodu:

```
type TwoFactor
  secret: crypto.TotpSecret
  last_step: Int(value >= 0)

fn new_secret(random: Random) -> crypto.TotpSecret
  return upper(random.token())

fn setup_link(login: String, secret: crypto.TotpSecret) -> String
  return "otpauth://totp/Sklep:" + login + "?secret=" + secret + "&issuer=Sklep"

fn is_code_right(login: String, code: String, db: Db, clock: Clock) -> Bool
  saved = db.get<TwoFactor>("two_factor", key: login) as TwoFactor or return false
  step = crypto.totp_step(code, saved.secret, saved.last_step, seconds(clock.utc())) as Int or return false
  db.save("two_factor", key: login, value: saved with last_step: step)
  return true
```

Wynik `setup_link` pokaż jako kod QR, a aplikacja w telefonie przeczyta z niego sekret. Nowy sekret ma `last_step: 0`. Funkcja `seconds` jest [wyżej](#jak-użyć).

- **Każdy kod działa raz**, o ile zapiszesz wynik `totp_step`. W PostgreSQL przez bibliotekę `postgres` dwa logowania z tym samym kodem mogą przyjść naraz. Zapisz go wtedy przez `update two_factor set last_step = $1 where login = $2 and last_step < $1` i wpuść człowieka tylko wtedy, gdy zmienił się jeden wiersz.
- **Ogranicz liczbę prób**, np. do 5 złych kodów na 15 minut dla jednego konta. W każdej chwili pasują 3 kody z miliona, więc bez limitu program obcej osoby w końcu trafi.
- **Zaszyfruj sekret w bazie przez `encrypt`.** Kto go zna, ten sam policzy kody. W przykładzie jest jawny, żeby był krótszy.
- **Włącz kody na koncie dopiero, gdy pierwszy się zgadza.** Inaczej człowiek, któremu nie udało się zeskanować QR, już się nie zaloguje.

### Hasła z bazy innej aplikacji

Rails (`has_secure_password`), PHP i wiele innych programów zapisuje hasła jako `$2a$12$…`, `$2b$12$…` albo `$2y$12$…`. To bcrypt. `bcrypt_matches` sprawdza takie hasło, więc ludzie logują się po staremu:

```
fn can_log_in(email: String, password: String, db: DbRead, threads: Threads) -> Bool
  // Gdy nie ma konta, liczy się ten skrót. Nikt nie zna hasła do niego.
  hash = stored_hash(email, db) as String or "$2a$12$TCKRIjXxXYrKDlX1nMZsVusvtDFD.Ryc/q2PlO3y4DFwrDu/sfig2"
  return at(threads.map([hash], h => crypto.bcrypt_matches(password, h)), 0)
```

`stored_hash` to twoja funkcja, która czyta skrót z bazy.

- **Licz przez `threads.map`.** Koszt 12 to ok. 0,3 s, a serwer obsługuje w tym czasie inne zapytania. Działa to tylko w programie z `sowa build`. `sowa run` liczy na miejscu i wtedy pozostałe zapytania czekają.
- **Gdy nie ma konta, podaj stały skrót o takim samym koszcie jak w bazie**, a nie pusty tekst. Dla pustego tekstu odpowiedź przychodzi od razu, więc po jej czasie widać, które konta istnieją.
- **Każdy następny koszt podwaja czas.** Koszt powyżej 14 (ok. 1,1 s) daje `false`, żeby jeden wiersz w bazie nie zajął rdzenia na długo.
- **Liczą się pierwsze 72 bajty hasła**, tak jak w innych programach z bcrypt. Polska litera ze znakiem to 2 bajty.
- **Nowe hasła zapisuj przez `password_hash`.** Biblioteka nie tworzy skrótów bcrypt. Gdy stara aplikacja już nie działa, możesz po udanym logowaniu od razu zapisać hasło na nowo. Dopóki działa, nie rób tego, bo ona nowego zapisu nie przeczyta.

## Dlaczego te algorytmy

Duży komputer kwantowy złamie RSA i krzywe eliptyczne, czyli większość dzisiejszych podpisów. [NIST](https://csrc.nist.gov/projects/crypto-transitions/timelines) uznał P-256 i Ed25519 za przestarzałe, a po 2027 roku nie dopuszcza nowych podpisów tymi krzywymi. Dlatego biblioteka ma tylko:

- **SHA-256 i HMAC-SHA-256** z kluczem od 16 bajtów, a w JWT od 32. NIST nadal je dopuszcza, bez daty końcowej.
- **AES-256-GCM** ([FIPS 197](https://csrc.nist.gov/pubs/fips/197/final), [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final)) do szyfrowania. NIST [nie planuje z niego rezygnować](https://csrc.nist.gov/pubs/ir/8547/final) z powodu komputerów kwantowych. Każda wiadomość ma własny klucz, policzony według [XAES-256-GCM](https://c2sp.org/XAES-256-GCM). Sam AES-256-GCM pozwala zaszyfrować jednym kluczem ok. 4 mld wiadomości, bo losowa liczba dołączana do każdej (`nonce`) nie może się powtórzyć, a tu tego limitu w praktyce nie ma.
- **ML-DSA-65** ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)) do podpisów. Ten zestaw parametrów NIST zaleca jako domyślny. W JWT zapis jest zgodny z [RFC 9964](https://www.rfc-editor.org/rfc/rfc9964).
- **SHA-384, SHA-512 i HMAC-SHA-512** dla cudzych systemów, które ich wymagają. We własnym programie wystarczy SHA-256.
- **TOTP** ([RFC 6238](https://www.rfc-editor.org/rfc/rfc6238)), czyli kody z telefonu. Liczą się przez SHA-1, bo to domyślny skrót w tej normie i w aplikacjach. NIST [wycofuje SHA-1 do końca 2030 roku](https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm), ale znane ataki, czyli dwa różne teksty z tym samym skrótem, nie pomagają zgadnąć kodu. Samego SHA-1 biblioteka nie udostępnia.
- **bcrypt** tylko do sprawdzania haseł, które już są w bazie. [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) zaleca go tylko w starych systemach.

Algorytm wybiera funkcja, którą wołasz, a nie token. Token z innym algorytmem w nagłówku, także `none`, daje `BadJwt`.

## Co warto wiedzieć

- **Podpis ML-DSA-65 ma 3309 bajtów**, a token z nim ponad 4400 znaków, więc nie zmieści się w ciasteczku. Gdy token wydaje i sprawdza jeden program, użyj `shared_jwt`.
- **Kto ma klucz do `shared_jwt`, ten może wydać dowolny token.** Nie dawaj go programom, które mają tokeny tylko sprawdzać. Dla nich jest `public_jwt`.
- **Tokenu nie da się odwołać przed terminem.** Ustaw krótki `exp` albo trzymaj sesje w bazie.
- **Dane w tokenie są jawne.** Podpis chroni je przed zmianą, a nie przed odczytaniem.
- **Zegary muszą być zgodne.** Token przestaje działać dokładnie w sekundzie `exp`. Biblioteka nie dolicza zapasu.
- **Losowość podaje aplikacja**, bo biblioteka nie ma do niej dostępu. `new_key` bierze `random.token() + random.token()`, a `encrypt`, `sign` i `public_jwt` jeden `random.token()`. Przy `new_key` `sowa check` pokaże uwagę, że nie wiadomo, czy tekst pasuje, bo kompilator nie zna jeszcze długości `random.token()`.
- **Czas szyfrowania nie zależy od klucza ani od danych, tylko od ich długości.** W pomiarach na Apple Silicon liczba instrukcji dla różnych kluczy różniła się o mniej niż 0,1%. Kompilator tego nie gwarantuje.
- **Czas podpisywania może zależeć od klucza prywatnego.** Sowa nie gwarantuje, że te same działania trwają zawsze tyle samo. Nie podpisuj na komputerze, na którym ktoś obcy może uruchamiać swoje programy i dokładnie mierzyć czas.

## Czego nie ma

- **RS256, ES256 i EdDSA**, więc biblioteka nie sprawdzi podpisu w tokenach z Google i wielu innych usług. Do logowania przez Google nie jest on konieczny, gdy twój serwer sam pobiera token od Google przez HTTPS ([OpenID Connect, 3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html#IDTokenValidation)). Sprawdź wtedy `iss`, `aud`, `exp` i `nonce`, jeśli był wysłany. Tokenu, który przyszedł z przeglądarki, bez sprawdzenia podpisu nie przyjmuj.
- Wyboru klucza po `kid` i kluczy w formacie JWK.
- Uzgadniania kluczy (ML-KEM), czyli szyfrowania do kogoś, z kim nie masz wspólnego klucza.
- Szyfrowania pliku po kawałku.
- ML-DSA-87, czyli dłuższych podpisów.
- Kodów TOTP z innymi ustawieniami niż domyślne, czyli 6 cyfr, 30 sekund i SHA-1.
- Tworzenia skrótów bcrypt i sprawdzania starego zapisu `$2x$`.

## Zmiany w bibliotece

```sh
sowa check
sowa test
sowa review --base main
```

Po zmianie w podpisach porównaj wyniki z wektorami [NIST ACVP](https://github.com/usnistgov/ACVP-Server/tree/master/gen-val/json-files) i [Wycheproof](https://github.com/C2SP/wycheproof), a po zmianie w szyfrowaniu z [NIST CAVP](https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/cavp-testing-block-cipher-modes), Wycheproof i testem zbiorczym [XAES-256-GCM](https://c2sp.org/XAES-256-GCM). W `tests/` jest tylko część z nich.

Wynik tych poleceń wklej do opisu PR. Resztę opisu, czyli co ma przejrzeć człowiek, tłumaczy [Opis PR w Sowie](https://github.com/sowalang/sowa/blob/main/docs/pull-requests.md).

Wersja to tag `vX.Y.Z`. Wydanego tagu się nie przesuwa: programy mają w `sowa.toml` hash plików i odrzucą inną treść. Poprawka to zawsze nowa wersja.

## Licencja

[MIT](LICENSE)
