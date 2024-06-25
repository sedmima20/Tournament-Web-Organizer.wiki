Vítejte na stránkách oficiální dokumentace k veřejnému API turnajového softwaru "Tournament Web-Organizer". Autorem resource serveru, včetně API a tohoto dokumentu, je Martin Sedmihradský.

Tento dokument podléhá licenci Creative Commons Uveďte původ-Neužívejte komerčně-Nezpracovávejte 4.0 Mezinárodní. Pro získání kopie plného znění licenčních podmínek navštivte http://creativecommons.org/licenses/by-nc-nd/4.0/ nebo požádejte písemně na adrese Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.

## Pravidla & zřeknutí se odpovědnosti

### Jste-li tvůrce

Používáním API, které je popsané v tomto souboru, souhlasíte zejména s následujícím:

* Nikdy API nebudete prezentovat jako svůj vlastní výtvor a vždy odkážete na původního autora
* Nikdy API nepoužijete ke komerčním účelům bez souhlasu původního autora
* Nikdy neukradnete a nezneužijete přihlašovací údaje a tokeny získané od koncových uživatelů
* Zajistíte maximální zabezpečení pro přihlašovací údaje a tokeny získávané od koncových uživatelů
* Nezneužijete a nahlásíte nám všechny případné bezpečností nedostatky, které při práci s API najdete
* Nikdy se nepokusíte o DDoS útok

Dále také berete na vědomí, že jsme oprávněni kdykoli provoz tohoto API omezit, úplně zrušit nebo přesunout jinam, a to bez předchozího varování.

### Jste-li koncový uživatel

Používáním jakéhokoli softwaru vytvořeného třetí stranou, který pracuje s tímto API, berete na vědomí, že této třetí straně udělujete úplný přístup ke svému uživatelskému účtu, a že to děláte na vlastní riziko. Výjimkou je, pokud se daný software nachází na seznamu důvěryhodných softwarů níže, za které zodpovídáme:

* [Tournament Web-Organizer (GitHub Pages tohoto repository)](https://sedmima20.github.io/Tournament-Web-Organizer/)
* [Scratch Wars Zone (oficiální kalendář akcí a turnajů ve sběratelské karetní hře Scratch Wars)](https://scratchwars.zone/)

## Základní informace

### Co je dobré vědět

V porovnání s jinými API je toto zjednodušené a osekané. Mezi hlavní rozdíly patří:

* Všechny koncové body náleží jedné jediné route
* Všechny koncové body využívají metodu POST, nehledě na to, jaká operace z CRUD má proběhnout
* Název požadovaného koncového bodu je vždy součástí dat předávaných POST požadavkem
* Resource server funguje zároveň i jako autorizační server, tudíž jsou součástí tohoto API koncové body, díky kterým lze získat platný přihlašovací token

### Jak začít

API se nachází na [této adrese](https://sedmima20.sps-prosek.cz/projekty/php/turnajovy-software/index.php). Na tuto adresu může vaše aplikace odesílat POST požadavky (vstupní data v těle dotazu ve formátu `application/x-www-form-urlencoded`). Každý takový požadavek server vyhodnotí a po provedení všech příslušných akcí vrátí stavový kód (vždy, ve stavovém řádku) a návratovou hodnotu v JSON formátu (někdy, v těle HTTP zprávy). Vaše aplikace pak získaná data může dekódovat a dále zpracovávat. Zkontrolujte dokumentaci vámi používaného programovacího jazyka a sami si zjistěte, jak můžete odeslat POST požadavek.

Součástí dat odesílaných v požadavku VŽDY musí být existující název koncového bodu (klíč: `endpoint`). V opačném případě bude vrácen stavový kód `400 Bad Request` (v případě nezadání koncového bodu) nebo `404 Not Found` (v případě zadání neexistujícího koncového bodu). Dále pak mohou být vyžadovány další povinné atributy v návaznosti na konkrétní koncové body. Seznam všech dostupných koncových bodů a jejich podrobný popis (včetně vyžadovaných dat, stavových kódů a návratových hodnot) se nachází dále v této dokumentaci.

Ujistěte se, že krom stavových kódů u jednotlivých koncových bodů vaše aplikace počítá i se stavovým kódem `500 Internal Server Error` v případě, že dojde k neočekávané chybě na straně serveru.

## Koncové body - oprávnění

### is_token_valid

Zkontroluje platnost tokenu.

**Vstupní data**

* _string_ `endpoint` ("is_token_valid") (povinné)
* _string_ `token` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _boolean: true_

* Požadavek proběhl v pořádku, token je platný

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

### can_read_user

Zkontroluje, zda token může nebo nemůže číst vybraného uživatele. Uživatele lze číst, pokud je vybraný uživatel shodný s uživatelem v tokenu, nebo pokud je úroveň oprávnění tokenu vyšší než úroveň oprávnění vybraného uživatele (1 - user, 2 - staff, 3 - admin, 4 - sysadmin).

**Vstupní data**

* _string_ `endpoint` ("can_read_user") (povinné)
* _string_ `token` (povinné)
* _string_ `username` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _boolean_

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Uživatelské jméno není zadáno

### can_read_tournament

Zkontroluje, zda token může nebo nemůže číst vybraný turnaj. Turnaj lze číst, pokud náleží uživateli v tokenu, nebo pokud je úroveň oprávnění tokenu vyšší než úroveň oprávnění majitele turnaje (1 - user, 2 - staff, 3 - admin, 4 - sysadmin), nebo pokud je turnaj veřejný. V případě, že token není zadán nebo je neplatný, lze číst pouze veřejné turnaje.

**Vstupní data**

* _string_ `endpoint` ("can_read_tournament") (povinné)
* _string_ `token` (nepovinné, výchozí hodnota: _null_)
* _integer_ `tournament_id` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _boolean_

* Požadavek proběhl v pořádku

`400 Bad Request`
Návratová hodnota: nic

* Turnajový identifikátor není zadán

### can_read_player

Zkontroluje, zda token může nebo nemůže číst vybraného hráče. Hráče lze číst, pokud náleží turnaji, který náleží uživateli v tokenu, nebo pokud je úroveň oprávnění tokenu vyšší než úroveň oprávnění majitele odpovídajícího turnaje (1 - user, 2 - staff, 3 - admin, 4 - sysadmin), nebo pokud je odpovídající turnaj veřejný. V případě, že token není zadán nebo je neplatný, lze číst pouze hráče náležící veřejným turnajům.

**Vstupní data**

* _string_ `endpoint` ("can_read_player") (povinné)
* _string_ `token` (nepovinné, výchozí hodnota: _null_)
* _integer_ `player_id` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _boolean_

* Požadavek proběhl v pořádku

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor hráče není zadán

### can_read_match

Zkontroluje, zda token může nebo nemůže číst vybraný zápas. Zápas lze číst, pokud náleží turnaji, který náleží uživateli v tokenu, nebo pokud je úroveň oprávnění tokenu vyšší než úroveň oprávnění majitele odpovídajícího turnaje (1 - user, 2 - staff, 3 - admin, 4 - sysadmin), nebo pokud je odpovídající turnaj veřejný. V případě, že token není zadán nebo je neplatný, lze číst pouze zápasy náležící veřejným turnajům.

**Vstupní data**

* _string_ `endpoint` ("can_read_match") (povinné)
* _string_ `token` (nepovinné, výchozí hodnota: _null_)
* _integer_ `match_id` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _boolean_

* Požadavek proběhl v pořádku

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor zápasu není zadán

### can_read_changelog

Zkontroluje, zda token může nebo nemůže číst changelog. Changelog lze číst, pokud je úroveň oprávnění tokenu 3 (admin) nebo 4 (sysadmin).

**Vstupní data**

* _string_ `endpoint` ("can_read_changelog") (povinné)
* _string_ `token` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _boolean_

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

### can_write_user

Zkontroluje, zda token může nebo nemůže přepisovat vybraného uživatele. Uživatele lze přepisovat, pokud je vybraný uživatel shodný s uživatelem v tokenu, nebo pokud je úroveň oprávnění tokenu vyšší než úroveň oprávnění vybraného uživatele (1 - user, 2 - staff, 3 - admin, 4 - sysadmin) a zároveň stejná nebo vyšší než 3 (admin).

**Vstupní data**

* _string_ `endpoint` ("can_write_user") (povinné)
* _string_ `token` (povinné)
* _string_ `username` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _boolean_

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Uživatelské jméno není zadáno

### can_write_user_type

Zkontroluje, zda token může nebo nemůže přepisovat úroveň oprávnění vybraného uživatele. Úroveň oprávnění uživatele lze přepisovat, pokud jsou splněny podmínky koncového bodu "can_write_user" a zároveň pokud je nová úroveň oprávnění (ta, kterou chce token uživateli přidělit) nižší než úroveň oprávnění tokenu (1 - user, 2 - staff, 3 - admin, 4 - sysadmin).

**Vstupní data**

* _string_ `endpoint` ("can_write_user_type") (povinné)
* _string_ `token` (povinné)
* _string_ `username` (povinné)
* _string_ `new_user_type` ("user", "staff", "admin", "sysadmin") (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _boolean_

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Některý z povinných parametrů není zadán

### can_write_tournament

Zkontroluje, zda token může nebo nemůže přepisovat vybraný turnaj. Turnaj lze přepisovat, pokud náleží uživateli v tokenu, nebo pokud je úroveň oprávnění tokenu vyšší než úroveň oprávnění majitele turnaje (1 - user, 2 - staff, 3 - admin, 4 - sysadmin) a zároveň stejná nebo vyšší než 3 (admin).

**Vstupní data**

* _string_ `endpoint` ("can_write_tournament") (povinné)
* _string_ `token` (povinné)
* _integer_ `tournament_id` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _boolean_

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Turnajový identifikátor není zadán

### can_write_player

Zkontroluje, zda token může nebo nemůže přepisovat vybraného hráče. Hráče lze přepisovat, pokud náleží turnaji, který náleží uživateli v tokenu, nebo pokud je úroveň oprávnění tokenu vyšší než úroveň oprávnění majitele odpovídajícího turnaje (1 - user, 2 - staff, 3 - admin, 4 - sysadmin) a zároveň stejná nebo vyšší než 3 (admin).

**Vstupní data**

* _string_ `endpoint` ("can_write_player") (povinné)
* _string_ `token` (povinné)
* _integer_ `player_id` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _boolean_

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor hráče není zadán

### can_write_match

Zkontroluje, zda token může nebo nemůže přepisovat vybraný zápas. Zápas lze přepisovat, pokud náleží turnaji, který náleží uživateli v tokenu, nebo pokud je úroveň oprávnění tokenu vyšší než úroveň oprávnění majitele odpovídajícího turnaje (1 - user, 2 - staff, 3 - admin, 4 - sysadmin) a zároveň stejná nebo vyšší než 3 (admin).

**Vstupní data**

* _string_ `endpoint` ("can_write_match") (povinné)
* _string_ `token` (povinné)
* _integer_ `match_id` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _boolean_

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor zápasu není zadán

## Koncové body - changelog

### read_changelog

Vrátí záznamy uložené v changelogu (od nejnovějších po nejstarší). Je podporován výběr konkrétního čísla stránky, výběr počtu záznamů na jednu stránku (maximálně 1000) a filtrování pomocí regulárních výrazů. Token musí mít oprávnění číst changelog, viz koncový bod can_read_changelog.

**Vstupní data**

* _string_ `endpoint` ("read_changelog") (povinné)
* _string_ `token` (povinné)
* _integer_ `page` (nepovinné, výchozí hodnota: 1)
* _integer_ `records_on_page` (nepovinné, výchozí hodnota: 50)
* _string_ `changer_filter` (nepovinné, výchozí hodnota: "%%")
* _string_ `subject_type_filter` ("user", "tournament", "unknown", "%%") (nepovinné, výchozí hodnota: "%%")
* _string_ `subject_filter` (nepovinné, výchozí hodnota: "%%")

**Výstupní data**

`200 OK`
Návratová hodnota: _array_

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`403 Forbidden`
Návratová hodnota: nic

* Subject type, který byl zadán do filtru, neexistuje
* Token nemá oprávnění číst changelog

### count_changelog_records

Vrátí počet záznamů uložených v changelogu. Je podporováno filtrování pomocí regulárních výrazů. Token musí mít oprávnění číst changelog, viz koncový bod can_read_changelog.

**Vstupní data**

* _string_ `endpoint` ("count_changelog_records") (povinné)
* _string_ `token` (povinné)
* _string_ `changer_filter` (nepovinné, výchozí hodnota: "%%")
* _string_ `subject_type_filter` ("user", "tournament", "unknown", "%%") (nepovinné, výchozí hodnota: "%%")
* _string_ `subject_filter` (nepovinné, výchozí hodnota: "%%")

**Výstupní data**

`200 OK`
Návratová hodnota: _integer_

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`403 Forbidden`
Návratová hodnota: nic

* Subject type, který byl zadán do filtru, neexistuje
* Token nemá oprávnění číst changelog

## Koncové body - uživatelé

### is_username_available

Zkontroluje, zda je uživatelské jméno volné, respektive k dispozici pro registraci nového uživatele.

**Vstupní data**

* _string_ `endpoint` ("is_username_available") (povinné)
* _string_ `username` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _boolean_

* Požadavek proběhl v pořádku

`400 Bad Request`
Návratová hodnota: nic

* Uživatelské jméno není zadáno

### register

Zaregistruje nového uživatele do systému.

Pozn.: Tento koncový bod může být ve fázi uzavřeného beta testování nedostupný. V takovém případě se s požadavkem na registraci nového uživatele obraťte na majitele tohoto GitHub repository.

**Vstupní data**

* _string_ `endpoint` ("register") (povinné)
* _string_ `username` (povinné)
* _string_ `password` (povinné)

**Výstupní data**

`201 Created`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`400 Bad Request`
Návratová hodnota: nic

* Některý z povinných parametrů není zadán

`403 Forbidden`
Návratová hodnota: nic

* Uživatelské jméno je již obsazeno
* Heslo má méně než 8 znaků
* Software je ve fázi uzavřeného beta testování a tento koncový bod je dočasně nedostupný

### login

Zkontroluje přihlašovací údaje a v případě, že jsou správné, vrátí token.

**Vstupní data**

* _string_ `endpoint` ("login") (povinné)
* _string_ `username` (povinné)
* _string_ `password` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _string_

* Požadavek proběhl v pořádku

`400 Bad Request`
Návratová hodnota: nic

* Některý z povinných parametrů není zadán

`403 Forbidden`
Návratová hodnota: nic

* Nesprávné přihlašovací údaje

### is_sw_app_id_linked

Již brzy!

### link_sw

Již brzy!

### login_via_sw

Již brzy!

### unlink_sw

Již brzy!

### get_user

Vrátí všechna čitelná data vybraného uživatele. Token musí mít oprávnění číst vybraného uživatele, viz koncový bod can_read_user.

**Vstupní data**

* _string_ `endpoint` ("get_user") (povinné)
* _string_ `token` (povinné)
* _string_ `username` (nepovinné, výchozí hodnota: _username z tokenu_)

**Výstupní data**

`200 OK`
Návratová hodnota: _array_

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění číst vybraného uživatele

### get_user_tournaments

Vrátí všechna čitelná data všech turnajů vybraného uživatele (od nejnovějších po nejstarší). Je podporován výběr konkrétního čísla stránky, výběr počtu záznamů na jednu stránku (maximálně 400) a filtrování pomocí regulárních výrazů. Pro přečtení soukromých turnajů musí mít token oprávnění číst vybraného uživatele, viz koncový bod can_read_user. V případě, že token není zadán, je neplatný nebo nemá oprávnění číst vybraného uživatele, budou vráceny pouze veřejné turnaje náležící vybranému uživateli.

**Vstupní data**

* _string_ `endpoint` ("get_user_tournaments") (povinné)
* _string_ `token` (nepovinné, výchozí hodnota: _null_)
* _string_ `username` (nepovinné, výchozí hodnota: _username z tokenu_)
* _integer_ `page` (nepovinné, výchozí hodnota: 1)
* _integer_ `records_on_page` (nepovinné, výchozí hodnota: 20)
* _string_ `name_filter` (nepovinné, výchozí hodnota: "%%")

**Výstupní data**

`200 OK`
Návratová hodnota: _array_

* Požadavek proběhl v pořádku

### create_tournament

Vytvoří nový turnaj a přiřadí ho k vybranému uživateli. Token musí mít oprávnění přepisovat vybraného uživatele, viz koncový bod can_write_user.

**Vstupní data**

* _string_ `endpoint` ("create_tournament") (povinné)
* _string_ `token` (povinné)
* _string_ `username` (nepovinné, výchozí hodnota: _username z tokenu_)
* _string_ `name` (povinné)

**Výstupní data**

`201 Created`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Název turnaje není zadán

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraného uživatele
* Název turnaje má méně než 1 znak

### update_user

Aktualizuje vybraného uživatele. Budou aktualizována pouze ta data, která v požadavku upřesníme. Token musí mít oprávnění přepisovat vybraného uživatele, viz koncový bod can_write_user. V případě, že se pokoušíme aktualizovat user type, podmínky koncového bodu can_write_user_type musí být splněny také.

**Vstupní data**

* _string_ `endpoint` ("update_user") (povinné)
* _string_ `token` (povinné)
* _string_ `username` (nepovinné, výchozí hodnota: _username z tokenu_)
* _string_ `new_username` (nepovinné, výchozí hodnota: _null_)
* _string_ `new_password` (nepovinné, výchozí hodnota: _null_)
* _string_ `new_type` ("user", "staff", "admin", "sysadmin", _null_) (nepovinné, výchozí hodnota: _null_)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`200 OK`
Návratová hodnota: _string_

* Požadavek proběhl v pořádku a byl vygenerován nový platný token (v případě, že bylo aktualizováno uživatelské jméno a tím došlo ke zneplatnění původního tokenu)

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraného uživatele
* Token nemá oprávnění přepsat user type vybraného uživatele
* Uživatelské jméno je již obsazeno
* Heslo má méně než 8 znaků
* Nejsou zadána žádná nová data pro aktualizaci uživatele

### wipe_all_tournaments

Vymaže všechny turnaje náležící vybranému uživateli. Token musí mít oprávnění přepisovat vybraného uživatele, viz koncový bod can_write_user.

**Vstupní data**

* _string_ `endpoint` ("wipe_all_tournaments") (povinné)
* _string_ `token` (povinné)
* _string_ `username` (nepovinné, výchozí hodnota: _username z tokenu_)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraného uživatele

### delete_user

Vymaže účet vybraného uživatele. Token musí mít oprávnění přepisovat vybraného uživatele, viz koncový bod can_write_user.

**Vstupní data**

* _string_ `endpoint` ("delete_user") (povinné)
* _string_ `token` (povinné)
* _string_ `username` (nepovinné, výchozí hodnota: _username z tokenu_)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraného uživatele

## Koncové body - turnaje

### get_tournament

Vrátí všechna čitelná data vybraného turnaje. Pro přečtení soukromého turnaje musí mít token oprávnění číst vybraný turnaj, viz koncový bod can_read_tournament. V případě, že token není zadán, je neplatný nebo nemá oprávnění, mohou být vrácena pouze data veřejného turnaje.

**Vstupní data**

* _string_ `endpoint` ("get_tournament") (povinné)
* _string_ `token` (nepovinné, výchozí hodnota: _null_)
* _integer_ `tournament_id` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _array_

* Požadavek proběhl v pořádku

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor turnaje není zadán

`403 Forbidden`
Návratová hodnota: nic

* Turnaj je soukromý a token není zadán, je neplatný nebo nemá oprávnění číst vybraný turnaj

### get_tournament_players

Vrátí všechna čitelná data všech hráčů vybraného turnaje. Jsou podporovány dva režimy řazení - normal (od nejstarších po nejnovější) a ranking (dle umístění v turnaji). Pro přečtení hráčů soukromého turnaje musí mít token oprávnění číst vybraný turnaj, viz koncový bod can_read_tournament. V případě, že token není zadán, je neplatný nebo nemá oprávnění, mohou být vrácena pouze data hráčů, kteří náleží veřejnému turnaji.

**Vstupní data**

* _string_ `endpoint` ("get_tournament_players") (povinné)
* _string_ `token` (nepovinné, výchozí hodnota: _null_)
* _integer_ `tournament_id` (povinné)
* _string_ `order` ("normal", "ranking") (nepovinné, výchozí hodnota: "normal")

**Výstupní data**

`200 OK`
Návratová hodnota: _array_

* Požadavek proběhl v pořádku

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor turnaje není zadán

`403 Forbidden`
Návratová hodnota: nic

* Turnaj je soukromý a token není zadán, je neplatný nebo nemá oprávnění číst vybraný turnaj
* Zadaný režim řazení hráčů neexistuje

### get_tournament_matches

Vrátí všechna čitelná data všech zápasů vybraného turnaje nebo vybraného kola turnaje. Pro přečtení zápasů soukromého turnaje musí mít token oprávnění číst vybraný turnaj, viz koncový bod can_read_tournament. V případě, že token není zadán, je neplatný nebo nemá oprávnění, mohou být vrácena pouze data zápasů, které náleží veřejnému turnaji.

**Vstupní data**

* _string_ `endpoint` ("get_tournament_matches") (povinné)
* _string_ `token` (nepovinné, výchozí hodnota: _null_)
* _integer_ `tournament_id` (povinné)
* _integer_ `round` (nepovinné, výchozí hodnota: _null_)

**Výstupní data**

`200 OK`
Návratová hodnota: _array_

* Požadavek proběhl v pořádku

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor turnaje není zadán

`403 Forbidden`
Návratová hodnota: nic

* Turnaj je soukromý a token není zadán, je neplatný nebo nemá oprávnění číst vybraný turnaj
* Zadané číslo kola je nulové nebo záporné

### add_player

Vytvoří a přidá nového hráče do turnaje. Tuto akci nelze provést po uzavření turnaje. Token musí mít oprávnění přepisovat vybraný turnaj, viz koncový bod can_write_tournament.

**Vstupní data**

* _string_ `endpoint` ("add_player") (povinné)
* _string_ `token` (povinné)
* _integer_ `tournament_id` (povinné)
* _string_ `name` (povinné)

**Výstupní data**

`201 Created`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Některý z povinných parametrů není zadán

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraný turnaj
* Jméno hráče má méně než 1 znak
* Turnaj je již uzavřen
* Počet hráčů dosáhl maximální hodnoty (200)

### update_tournament

Aktualizuje vybraný turnaj. Budou aktualizována pouze ta data, která v požadavku upřesníme. Tuto akci nelze provést po uzavření turnaje. Token musí mít oprávnění přepisovat vybraný turnaj, viz koncový bod can_write_tournament.

**Vstupní data**

* _string_ `endpoint` ("update_tournament") (povinné)
* _string_ `token` (povinné)
* _integer_ `tournament_id` (povinné)
* _string_ `new_name` (nepovinné, výchozí hodnota: _null_)
* _string_ `new_description` (nepovinné, výchozí hodnota: _null_)
* _integer_ `new_rounds` (nepovinné, výchozí hodnota: _null_)
* _string_ `new_visibility` ("public", "private", _null_) (nepovinné, výchozí hodnota: _null_)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor turnaje není zadán

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraný turnaj
* Název turnaje má méně než 1 znak
* Popis turnaje má méně než 1 znak
* Počet kol je nulový nebo záporný
* Počet kol je menší než číslo aktuálně probíhajícího kola
* Zadaná viditelnost turnaje neexistuje
* Turnaj je již uzavřen
* Nejsou zadána žádná nová data pro aktualizaci turnaje

### wipe_all_players

Vymaže všechny hráče vybraného turnaje. Tuto akci lze provést pouze v přípravné fázi turnaje. Token musí mít oprávnění přepisovat vybraný turnaj, viz koncový bod can_write_tournament.

**Vstupní data**

* _string_ `endpoint` ("wipe_all_players") (povinné)
* _string_ `token` (povinné)
* _integer_ `tournament_id` (povinné)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor turnaje není zadán

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraný turnaj
* Turnaj není v přípravné fázi

### delete_tournament

Vymaže vybraný turnaj. Token musí mít oprávnění přepisovat vybraný turnaj, viz koncový bod can_write_tournament.

**Vstupní data**

* _string_ `endpoint` ("delete_tournament") (povinné)
* _string_ `token` (povinné)
* _integer_ `tournament_id` (povinné)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor turnaje není zadán

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraný turnaj

### get_latest_public_tournaments

Vrátí všechna čitelná data tří nejnovějších veřejných turnajů.

**Vstupní data**

* _string_ `endpoint` ("get_latest_public_tournaments") (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _array_

* Požadavek proběhl v pořádku

### start_tournament

Spustí vybraný turnaj a nalosuje první kolo. Párování probíhá podle pravidel turnajového formátu [Monrad](https://en.wikipedia.org/wiki/Swiss-system_tournament#Monrad_system) (zjednodušený švýcarský systém). Hráči, kteří jsou označeni jako "vyloučeni z losování", nebudou do losování kola zapojeni. Tuto akci lze provést pouze v přípravné fázi turnaje, přičemž tato fáze bude provedením této akce ukončena a nahrazena probíhajícím turnajem. Token musí mít oprávnění přepisovat vybraný turnaj, viz koncový bod can_write_tournament.

**Vstupní data**

* _string_ `endpoint` ("start_tournament") (povinné)
* _string_ `token` (povinné)
* _integer_ `tournament_id` (povinné)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor turnaje není zadán

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraný turnaj
* Turnaj není v přípravné fázi
* V turnaji není ani jeden hráč, nebo jsou všichni hráči označeni jako "vyloučeni z losování"

### start_next_round

Nalosuje další kolo vybraného turnaje. Párování probíhá podle pravidel turnajového formátu [Monrad](https://en.wikipedia.org/wiki/Swiss-system_tournament#Monrad_system) (zjednodušený švýcarský systém). Hráči, kteří jsou označeni jako "vyloučeni z losování", nebudou do losování kola zapojeni. Tuto akci lze provést pouze, pokud turnaj probíhá. Token musí mít oprávnění přepisovat vybraný turnaj, viz koncový bod can_write_tournament.

**Vstupní data**

* _string_ `endpoint` ("start_next_round") (povinné)
* _string_ `token` (povinné)
* _integer_ `tournament_id` (povinné)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor turnaje není zadán

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraný turnaj
* Turnaj neprobíhá (je v přípravné fázi nebo je již ukončen)
* V turnaji není ani jeden hráč, nebo jsou všichni hráči označeni jako "vyloučeni z losování"
* V turnaji je minimálně jeden hráč, pro kterého neexistuje vhodný soupeř (takový, s kterým v předchozích kolech ještě nehrál)
* Bylo dosaženo nastaveného počtu kol

### restart_round

Restartuje (přelosuje) vybrané kolo vybraného turnaje. Všechny původní zápasy vybraného kola a případně všech následujících kol budou nenávratně smazány. Párování probíhá podle pravidel turnajového formátu [Monrad](https://en.wikipedia.org/wiki/Swiss-system_tournament#Monrad_system) (zjednodušený švýcarský systém). Hráči, kteří jsou označeni jako "vyloučeni z losování", nebudou do přelosování kola zapojeni. Tuto akci lze provést pouze, pokud turnaj probíhá. Token musí mít oprávnění přepisovat vybraný turnaj, viz koncový bod can_write_tournament.

**Vstupní data**

* _string_ `endpoint` ("restart_round") (povinné)
* _string_ `token` (povinné)
* _integer_ `tournament_id` (povinné)
* _integer_ `round` (povinné)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Některý z povinných parametrů není zadán

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraný turnaj
* Turnaj neprobíhá (je v přípravné fázi nebo je již ukončen)
* V turnaji není ani jeden hráč, nebo jsou všichni hráči označeni jako "vyloučeni z losování"
* V turnaji je minimálně jeden hráč, pro kterého neexistuje vhodný soupeř (takový, s kterým v předchozích kolech ještě nehrál)
* Zadané číslo kola je větší než číslo aktuálně probíhajícího kola

### cancel_tournament

Zruší vybraný turnaj, respektive smaže všechny existující zápasy. Tuto akci lze provést pouze, pokud turnaj probíhá, přičemž tato fáze bude provedením této akce zrušena a nahrazena přípravnou fází. Turnaj může být poté kdykoli znovuspuštěn. Token musí mít oprávnění přepisovat vybraný turnaj, viz koncový bod can_write_tournament.

**Vstupní data**

* _string_ `endpoint` ("cancel_tournament") (povinné)
* _string_ `token` (povinné)
* _integer_ `tournament_id` (povinné)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor turnaje není zadán

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraný turnaj
* Turnaj neprobíhá (je v přípravné fázi nebo je již ukončen)

### close_tournament

Uzavře (zarchivuje) vybraný turnaj, respektive označí turnaj jako ukončený a znemožní provádění dalších aktualizací. Tuto akci lze provést pouze, pokud turnaj probíhá, přičemž tato fáze bude provedením této akce ukončena a nahrazena ukončeným turnajem. Turnaj může být poté kdykoli znovuotevřen. Token musí mít oprávnění přepisovat vybraný turnaj, viz koncový bod can_write_tournament.

**Vstupní data**

* _string_ `endpoint` ("close_tournament") (povinné)
* _string_ `token` (povinné)
* _integer_ `tournament_id` (povinné)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor turnaje není zadán

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraný turnaj
* Turnaj neprobíhá (je v přípravné fázi nebo je již ukončen)

### reopen_tournament

Znovuotevře vybraný turnaj, respektive zruší archivaci vybraného turnaje. Tuto akci lze provést pouze, pokud je turnaj ukončen, přičemž tato fáze bude provedením této akce zrušena a nahrazena probíhajícím turnajem. Token musí mít oprávnění přepisovat vybraný turnaj, viz koncový bod can_write_tournament.

**Vstupní data**

* _string_ `endpoint` ("reopen_tournament") (povinné)
* _string_ `token` (povinné)
* _integer_ `tournament_id` (povinné)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor turnaje není zadán

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraný turnaj
* Turnaj není ukončen (je v přípravné fázi nebo probíhá)

## Koncové body - hráči

### get_player

Vrátí všechna čitelná data vybraného hráče. Pro přečtení hráče, který náleží soukromému turnaji, musí mít token oprávnění číst tohoto hráče, viz koncový bod can_read_player. V případě, že token není zadán, je neplatný nebo nemá oprávnění, mohou být vrácena pouze data hráče, který náleží veřejnému turnaji.

**Vstupní data**

* _string_ `endpoint` ("get_player") (povinné)
* _string_ `token` (nepovinné, výchozí hodnota: _null_)
* _integer_ `player_id` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _array_

* Požadavek proběhl v pořádku

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor hráče není zadán

`403 Forbidden`
Návratová hodnota: nic

* Turnaj, kterému hráč náleží, je soukromý a token není zadán, je neplatný nebo nemá oprávnění číst vybraného hráče

### get_player_matches

Vrátí všechna čitelná data všech zápasů, které hraje nebo odehrál vybraný hráč (od nejstarších po nejnovější). Pro přečtení zápasů, které náleží soukromému turnaji, musí mít token oprávnění číst vybraného hráče, viz koncový bod can_read_player. V případě, že token není zadán, je neplatný nebo nemá oprávnění, mohou být vrácena pouze data zápasů, které náleží veřejnému turnaji.

**Vstupní data**

* _string_ `endpoint` ("get_player_matches") (povinné)
* _string_ `token` (nepovinné, výchozí hodnota: _null_)
* _integer_ `player_id` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _array_

* Požadavek proběhl v pořádku

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor hráče není zadán

`403 Forbidden`
Návratová hodnota: nic

* Turnaj, kterému hráč náleží, je soukromý a token není zadán, je neplatný nebo nemá oprávnění číst vybraného hráče

### update_player

Aktualizuje vybraného hráče. Budou aktualizována pouze ta data, která v požadavku upřesníme. Tuto akci nelze provést po uzavření turnaje, kterému hráč náleží. Token musí mít oprávnění přepisovat vybraného hráče, viz koncový bod can_write_player.

**Vstupní data**

* _string_ `endpoint` ("update_player") (povinné)
* _string_ `token` (povinné)
* _integer_ `player_id` (povinné)
* _string_ `new_name` (nepovinné, výchozí hodnota: _null_)
* _integer_ `new_excluded` (0, 1, _null_) (nepovinné, výchozí hodnota: _null_)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor hráče není zadán

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraného hráče
* Jméno hráče má méně než 1 znak
* Turnaj, kterému hráč náleží, je již uzavřen
* Nejsou zadána žádná nová data pro aktualizaci hráče

### delete_player

Odstraní z turnaje vybraného hráče. Tuto akci nelze provést po uzavření turnaje, kterému hráč náleží. Token musí mít oprávnění přepisovat vybraného hráče, viz koncový bod can_write_player.

**Vstupní data**

* _string_ `endpoint` ("delete_player") (povinné)
* _string_ `token` (povinné)
* _integer_ `player_id` (povinné)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor hráče není zadán

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraného hráče
* Turnaj, kterému hráč náleží, je již uzavřen

## Koncové body - zápasy

### get_match

Vrátí všechna čitelná data vybraného zápasu. Pro přečtení zápasu, který náleží soukromému turnaji, musí mít token oprávnění číst tento zápas, viz koncový bod can_read_match. V případě, že token není zadán, je neplatný nebo nemá oprávnění, mohou být vrácena pouze data zápasu, který náleží veřejnému turnaji.

**Vstupní data**

* _string_ `endpoint` ("get_match") (povinné)
* _string_ `token` (nepovinné, výchozí hodnota: _null_)
* _integer_ `match_id` (povinné)

**Výstupní data**

`200 OK`
Návratová hodnota: _array_

* Požadavek proběhl v pořádku

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor zápasu není zadán

`403 Forbidden`
Návratová hodnota: nic

* Turnaj, kterému zápas náleží, je soukromý a token není zadán, je neplatný nebo nemá oprávnění číst vybraný zápas

### update_match

Aktualizuje vybraný zápas, respektive výsledek vybraného zápasu. Budou aktualizována pouze ta data, která v požadavku upřesníme. Tuto akci nelze provést po uzavření turnaje, kterému zápas náleží. Token musí mít oprávnění přepisovat vybraný zápas, viz koncový bod can_write_match.

**Vstupní data**

* _string_ `endpoint` ("update_match") (povinné)
* _string_ `token` (povinné)
* _integer_ `match_id` (povinné)
* _integer_ `new_player1_wins` (nepovinné, výchozí hodnota: _null_)
* _integer_ `new_player2_wins` (nepovinné, výchozí hodnota: _null_)

**Výstupní data**

`204 No Content`
Návratová hodnota: nic

* Požadavek proběhl v pořádku

`401 Unauthorized`
Návratová hodnota: nic

* Token není zadán nebo je neplatný

`400 Bad Request`
Návratová hodnota: nic

* Identifikátor zápasu není zadán

`403 Forbidden`
Návratová hodnota: nic

* Token nemá oprávnění přepisovat vybraný zápas
* Turnaj, kterému zápas náleží, je již uzavřen
* Nejsou zadána žádná nová data pro aktualizaci zápasu