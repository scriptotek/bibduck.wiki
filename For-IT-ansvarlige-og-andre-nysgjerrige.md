På denne siden har jeg samlet noen erfaringer som det kan være lurt at IT-ansvarlige ved BIBDUCK-bibliotek kjenner til. Dette er en wiki -- gi meg beskjed hvis du vil være med å skrive inn dine erfaringer!!

## Installasjon

BIBDUCK-grensesnittet er et [HTML-program](https://en.wikipedia.org/wiki/HTML_Application) og kan kjøres uten noen form for installasjon. Det anbefales å kjøre BIBDUCK direkte fra `\\platon\ub-felles\scriptotek\bibduck` fremfor å lage en kopi som ikke blir oppdatert. 

* Det ligger en snarvei med et ikon man kan dra til skrivebordet i mappen. Det finnes også en AD-regel kalt `ub_skrivebordssnarvei_bibduck` som man kan lenke opp (høyreklikk på en gruppe og velg `Link an Existing GPO`) for å automatisk opprette snarveien på skrivebordet ved pålogging.

* Mappen inneholder [stable-treet](https://github.com/scriptotek/bibduck/tree/stable). Ideen er at utvikling skjer på [master-treet](https://github.com/scriptotek/bibduck/tree/master), som så blir flettet inn i stable-treet etter testing. I praksis får man aldri tid til grundig testing og det hender jeg må jobbe direkte med BIBDUCK-utgaven på ub-felles fordi noe må fikses der og da i skranken.

* Selve HTML-programmet har ikke noe ikon. For IE8 og IE9 kunne man legge inn et ikon i `<HTA:APPLICATION>`-taggen, men denne [forsvant](https://connect.microsoft.com/IE/feedback/details/785055/hta-application-tag-does-not-work-in-ie10) med IE10.

* En annen begrensning med HTML-programmer at det ikke virker å være mulig å feste de til oppgavelinja. Jeg har sett litt på programmer som pakker inn .hta-filer i .exe-filer, men har ikke funnet noen som er gratis og funker bra.

## Innstillinger 

BIBDUCK lagrer innstillinger i `%ALLUSERSPROFILE%\Scriptotek\Bibduck\settings.txt`. Alle brukere som logger inn på en maskin deler derfor de samme innstillingene. Innstillinger inkluderer f.eks. LIBNR og stikkseddelskriver (slik at man kan skrive ut stikksedler på en annen skriver enn standardskriver).

## Stikksedler

Stikksedler tilpasses avdeling. For at dette skal fungere må man derfor sette sitt LIBNR under Innstillinger, og i tillegg må stikkseddelskriver angis. Dette lagres i `%ALLUSERSPROFILE%\Scriptotek\Bibduck\settings.txt`. Hvis man har mange maskiner kan det være man bør se på å lage en AD-regel for å distribuere denne filen fiks ferdig til folk som ikke har den fra før. Hvis noen har gjort dette, del gjerne :)

Oppsettet for stikksedler ligger i `V:\scriptotek\bibduck\plugins\stikksedler`. Hver avdeling har en egen mappe med excel-filer (f.eks. `ureal`). Hvilken mappe som skal benyttes for et gitt LIBNR defineres i `config.json`:

    "malmapper": {
        "lib1030300" : "uhs",
	"lib1030301" : "uhs",
        "lib1030303" : "uhs",
        "lib1030010" : "uhs",
        "lib1030011" : "uhs",
        "lib1030000" : "ujur",
        "lib1030001" : "ujur",
        "lib1030002" : "ujur",
        "lib1030003" : "ujur",
        "lib1030004" : "ujur",
        "lib1030005" : "ujur",
        "lib1030006" : "ujur",
        "lib1030009" : "ujur",
        "lib1030015" : "ujur",
        "lib1030048" : "ujur",
        "lib1030500" : "ureal",
        "lib1030317" : "urealinf",
        "lib1032300" : "umed",
        "lib1030307" : "umed",
        "lib1030310" : "ureal"
    }

Hvis man f.eks. har satt opp "1030004" som LIBNR i BibDuck vil stikksedlene hentes fra mappen `V:\scriptotek\bibduck\plugins\stikksedler\ujur`. Hvis filene ikke finnes for din avdeling kan du kopiere en annen mappe og gjøre tilpasninger i de kopierte filene. Pass også på at mappen er ført opp i `config.json`.

### Manuell stikkseddelutskrift

* Stikksedler skrives normalt ut med kommandoen `stikk!` Det har ikke noe å si hvilket felt man står i. Utropstegnet forteller BIBDUCK at kommandoen er ferdig. Det er viktig at man ikke også avslutter med Enter fordi SNetTerm da kan hoppe til en ny skjerm (BIBDUCK har dessverre ikke muligheten til å avbryte key events, det er en begrensning i API-et).

* Det finnes også en "Stikkseddel"-knapp i BIBDUCK-vinduet. Denne kan være grei for de som foretrekker å ha en knapp. Det har ikke lyktes meg å lage en SmartButton i selve SNetTerm som kan kommunisere med BIBDUCK (jeg har prøvd hardt!)

### Automatisk stikkseddelutskrift

I en periode var standardvalget å skrive ut stikksedler automatisk etter hentebeskjed fra RLIST. Etter ønske ble dette [endret 29. august](https://github.com/scriptotek/bibduck/commit/1d21aff9825b7305ba16ef0aabe39511a07a12f9), slik at standardvalget nå er at stikksedler aldri automatisk skrives ut. Det kan imidlertid konfigueres under Innstillinger for de som ønsker det.

## RFID

* For å sette RFID-status brukes programmet `C:\RFIDIFControl\RFIDIFControl.exe` fra Bibliotheca. Det er derfor viktig at dette er installert :)

* RFIDIFControl.exe har kun muligheter for å sette RFID-status, ikke for å lese nåværende status. Det betyr at hvis man manuelt endrer RFID-status i RFID interface har BIBDUCK ingen mulighet til å få med seg dette. Behov for å endre RFID-status manuelt har man f.eks. når man vil skrive til en ny brikke. Etter ønske har jeg lagt inn at BIBDUCK alltid overstyrer gjeldende status når man trykker F3 i et SNetTerm-vindu. 

* RFID interface-programmet kan noen ganger miste kontakten med RFID-plata. Vinduet blir da rødt og det vises en melding "Problemer med RFID-leser". Igjen har BIBDUCK ingen mulighet til å få med seg dette. RFIDIFControl.exe returnerer exitkode 0 _selv om endring av RFID-status ikke var vellykket_ (møkkaprogramvare!). Det er derfor anbefalt at man har RFID interface synlig på skjermen (ikke minimert) for å få med seg om det skulle oppstå "Problemer med RFID-leser".

## Kjente feil og problemer

### [#8 RFID-modus kan bli hengende igjen ved bytte mellom vinduer eller faner](https://github.com/scriptotek/bibduck/issues/8)

Ved bytte mellom to faner/vinduer med ulik RFID-modus, kan RFID-modus i noen tilfeller bli hengende igjen helt til Bibduck registrerer at fane-/vindusbyttet har skjedd. Normalt registrerer Bibduck dette raskt nok til at det ikke er noe problem, men det er noen unntak. [Les mer](https://github.com/scriptotek/bibduck/issues/8)

### Registerfeil: Fant ikke Software\\InterSoft International, Inc.\\SecureNetTerm

Ved oppstart vil BIBDUCK se etter SNetTerms innstillinger i [Windows-registeret](https://en.wikipedia.org/wiki/Windows_Registry). Hvis man aldri har kjørt SNetTerm på maskinen (eller SNetTerm ikke er installert) vil man få feilmeldingen "Registerfeil: Fant ikke Software\\InterSoft International, Inc.\\SecureNetTerm". Hvis SNetTerm aldri har vært kjørt før løses dette enkelt og greit ved å kjøre SNetTerm. Ellers kan det være noe galt med SNetTerm-installasjonen (eller kanskje en eldre utgave av SNetTerm). Man kan da prøve å reinstallere SNetTerm. Hvis dette ikke hjelper, ta kontakt.

I rev. [97861fff](//github.com/scriptotek/bibduck/commit/97861fffd47b3ebee735601f2b715aa4b599e244) ble feilmeldingen erstattet med en feilmelding som forhåpentligvis er mer forståelig.

### [#5 Error: Access violation at 0x... (tried to read from 0x000...), program terminated](https://github.com/scriptotek/bibduck/issues/5)

[#5](https://github.com/scriptotek/bibduck/issues/5): SNetTerm kræsjer av og til med denne feilmeldingen _under avslutning_. I praksis gjør det ikke noen skade at programmet kræsjer når det likevel skal avsluttes, men det er selvfølgelig dumt at man får en feilmelding i fleisen. Se lenken for mer info.

### Unable to set the ActivePrinter property... (stikksedler)

Vi har vært borti to Office-installasjoner (én på Realfagsbiblioteket og én på juridisk) der det rett og slett ikke lot seg gjøre å sette skriver for et Excel-objekt fra script. Istedet fikk man feilmeldingen "Unable to set the ActivePrinter property..." Jeg lagde et minimalt script som ikke gjorde noe annet enn å sette [Application.ActivePrinter](http://msdn.microsoft.com/en-us/library/office/ff822927.aspx), men også dette feilet. Re-installasjon av Office hjalp ikke, så vi endte med å sette opp hele maskinen på nytt, og etter det har det funket fint. Det er mulig man kan fikse problemet i Component Explorer. Fra litt googling fant jeg et interessant tips for [et lignende spørsmål](https://blogs.msdn.com/b/dataaccesstechnologies/archive/2011/01/22/the-ssis-and-excel-story-continues.aspx?Redirected=true) (via [denne](http://forums.asp.net/t/1169508.aspx/1)):

> My further investigation indicated that it is due to some DCOM permission settings for Microsoft Excel Application in Component Services. We need to run the command MMC comexp.msc, go to the properties of Microsoft Excel Application, under Identity, change it to The Interactive User from The Launching User (which is set by default). After making this change I was able to run the package as a scheduled Sql job successfully. However, there is still 1 little caveat when we are on x64 Windows 2008 (R2 also) Operating System where Component Services launched in 64 Bit does not show Microsoft Excel Application. In such a scenario we need to launch Component Services in x86 mode with the command MMC comexp.msc /32, rest of things remain the same.

PS: Man finner "Microsoft Excel Application" under `Component Services > Computers > My Computer > DCOM Config`.

[Oppdatering 9.10.13](//github.com/scriptotek/bibduck/commit/6fbe4727d27731874bfb71ab0751a78db2513a73): Hvis dette problemet inntreffer viser ikke Bibduck lenger feilmelding, men bruker bare standardskriver. Det vises fortsatt en melding i loggvinduet.

### Minnelekasje

Tada, Bibduck lekker minne! Men sakte nok til at det ikke bør skape problemer i løpet av en arbeidsdag. Problemet ligger i at Bibduck mottar [BSTRs](http://msdn.microsoft.com/en-us/library/windows/desktop/ms221069.aspx) fra SNetTerm, som mottaker egentlig er [ansvarlig for å frigjøre](http://msdn.microsoft.com/en-us/library/xda6xzx7.aspx), men det virker som det ikke finnes funksjonalitet i JavaScript for å gjøre nettopp dette. I JavaScript frigjøres minne normalt gjennom _garbage collection_, men det virker som denne prosessen ikke fanger opp BSTRs-ene. Vi har vært i kontakt med utviklerne av SNetTerm, som heller ikke så noen umiddelbar løsning på dette problemet. Den pragmatiske løsningen har blitt å kontrollere minneforbruket gjennom å redusere antallet forespørsler til et minimum.

### Konflikt med Reference Manager

[#6](https://github.com/scriptotek/bibduck/issues/6): Under oppstart oppretter Bibduck et midlertidig Word-objekt, som straks frigjøres. Flere samtidige instanser av Word ser imidlertid ut til å skape problemer for Reference Manager, som bruker en låst malfil.
