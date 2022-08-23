# Dokumentace k veřejnému API

Vítejte na stránkách oficiální dokumentace k veřejnému API turnajového softwaru [doplň jméno]. Autorem resource serveru, včetně tohoto API, je Martin Sedmihradský.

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

Používáním jakéhokoli softwaru vytvořeného třetí stranou, který pracuje s tímto API, berete na vědomí, že této třetí straně udělujete úplný přístup ke svému uživatelskému účtu, a že to děláte na vlastní riziko. Výjimkou je, pokud se daný software nachází na seznamu důvěryhodných softwarů níže:

* [GitHub Pages tohoto repository](doplň)
* [Scratch Wars Zone](https://scratchwars.zone/)

## Základní informace

### Co je dobré vědět

V porovnání s jinými API je toto zjednodušené a osekané. Mezi hlavní rozdíly patří:

* Všechny koncové body náleží jedné jediné route
* Všechny koncové body využívají metodu POST, nehledě na to, jaká operace z CRUD má proběhnout
* Název požadovaného koncového bodu je vždy součástí dat předávaných POST požadavkem
* Resource server funguje zároveň i jako autorizační server, tudíž jsou součástí tohoto API koncové body, díky kterým lze získat platný přihlašovací token

### Jak začít

API se nachází na [této adrese](https://sedmima20.sps-prosek.cz/projekty/php/turnajovy-software/index.php). Na tuto adresu může vaše aplikace odesílat POST požadavky. Každý takový požadavek server vyhodnotí a po provedení všech příslušných akcí vrátí stavový kód (vždy, ve stavovém řádku) a návratovou hodnotu v JSON formátu (někdy, v těle HTTP zprávy). Vaše aplikace pak získaná data může dekódovat a dále zpracovávat. Zkontrolujte dokumentaci vámi používaného programovacího jazyka a sami si zjistěte, jak můžete odeslat POST požadavek.

Součástí dat odesílaných v požadavku VŽDY musí být existující název koncového bodu (klíč: `endpoint`). V opačném případě bude vrácen stavový kód `400 Bad Request` (v případě nezadání koncového bodu) nebo `404 Not Found` (v případě zadání neexistujícího koncového bodu). Dále pak mohou být vyžadovány další povinné atributy v návaznosti na konkrétní koncové body. Seznam všech dostupných koncových bodů a jejich podrobný popis (včetně vyžadovaných dat, stavových kódů a návratových hodnot) se nachází dále v této dokumentaci.

Ujistěte se, že krom stavových kódů u jednotlivých koncových bodů vaše aplikace počítá i se stavovým kódem `500 Internal Server Error` v případě, že dojde k neočekávané chybě na straně serveru.