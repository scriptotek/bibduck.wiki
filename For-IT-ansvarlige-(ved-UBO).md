BIBDUCK-grensesnittet er et [HTML-program](https://en.wikipedia.org/wiki/HTML_Application) og kan kjøres uten noen form for installasjon. Det anbefales å kjøre BIBDUCK direkte fra `\\platon\ub-felles\scriptotek\bibduck` fremfor å lage en kopi som ikke blir oppdatert. Det ligger en snarvei med et ikon man kan dra til skrivebordet i mappen. 

* Mappen inneholder [stable-treet](https://github.com/scriptotek/bibduck/tree/stable). Ideen er at utvikling skjer på [master-treet](https://github.com/scriptotek/bibduck/tree/master), som så blir flettet inn i stable-treet etter testing. I praksis får man aldri tid til grundig testing og det hender jeg må jobbe direkte med BIBDUCK-utgaven på ub-felles fordi noe må fikses der og da i skranken.

* Selve HTML-programmet har ikke noe ikon. For IE8 og IE9 kunne man legge inn et ikon i `<HTA:APPLICATION>`-taggen, men denne [forsvant](https://connect.microsoft.com/IE/feedback/details/785055/hta-application-tag-does-not-work-in-ie10) med IE10.

* En annen begrensning med HTML-programmer at det ikke virker å være mulig å feste de til oppgavelinja. Jeg har sett litt på programmer som pakker inn .hta-filer i .exe-filer, men har ikke funnet noen som er gratis og funker bra.

## Innstillinger 

BIBDUCK lagrer innstillinger i `%APPDATA%\Scriptotek\Bibduck\settings.txt`. Dette blir derfor personlige innstillinger per maskin. Årsaken til at det lagres per maskin er at man kan ønske å bruke ulike stikkseddelskrivere på ulike maskiner. Jeg vet derimot ikke om de egentlig trenger å være personlige. Det er mulig man kunne brukt `C:\Users\Default\AppData\Roaming\Scriptotek\Bibduck\settings.txt` istedet. Dette kan vi godt diskutere.

Ved oppstart vil BIBDUCK se etter SNetTerms innstillinger i [Windows-registeret](https://en.wikipedia.org/wiki/Windows_Registry). Hvis man aldri har kjørt SNetTerm på maskinen (eller SNetTerm ikke er installert) vil man få feilmeldingen "Registerfeil: Fant ikke Software\\InterSoft International, Inc.\\SecureNetTerm". Hvis SNetTerm aldri har vært kjørt før løses dette enkelt og greit ved å kjøre SNetTerm. Ellers kan det være noe galt med SNetTerm-installasjonen (eller kanskje en eldre utgave av SNetTerm). Man kan da prøve å reinstallere SNetTerm. Hvis dette ikke hjelper, ta kontakt.

## Stikksedler

Stikksedler kan tilpasses etter enhet. For at dette skal fungere må man derfor sette sitt LIBNR under Innstillinger, og i tillegg må stikkseddelskriver angis. Dette lagres i `%APPDATA%\Scriptotek\Bibduck\settings.txt`. Hvis man har mange maskiner (eller mange brukere) kan det være man bør se på å lage en AD-regel for å distribuere denne filen fiks ferdig til folk som ikke har den fra før. Hvis noen har gjort dette, del gjerne :)


