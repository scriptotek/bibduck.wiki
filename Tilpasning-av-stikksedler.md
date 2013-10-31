Excel-filene kan tilpasses uten at man må gjøre endringer i selve stikkseddelscriptet. Ved hjelp av maler viser man scriptet hvor informasjonen skal settes inn. Skriver man f.eks. `{{Ltid}}` i et Excel-ark blir dette erstattet av låntakers ltid før arket skrives ut. Maler er altså bare vanlige tekststrenger, omkapslet av krøllparenteser for å gjøre de lett gjenkjennelige. I en bestemt fil kan man velge å ha med så mange eller få maler man vil. Scriptet bryr seg heller ikke om hvor de er plassert.

## Oversikt over maler

* Informasjon om låner:
 * `{{Navn}}`: Etternavn, Fornavn eller teksten "Fjernlån" for lån til andre bibliotek.
 * `{{Ltid}}`: LTID
 * `{{Adresse}}`: Adresse fra `config.json` for de bestillingssteder som bruker det som alternativ til libnr (Juridisk bibliotek)
* Informasjon om biblioteket låner tilhører (for utlån) eller boka tilhører (for retur) :
 * `{{Libnavn}}`: navn på biblioteket 
 * `{{LIBV}}`: venstre del (de første tre tallene) i LIBNR
 * `{{LIBH}}`: høyredel (de fire siste tallene) i LIBNR
* Informasjon om dokumentet:
 * `{{Tittel}}`: Tittel
 * `{{Dokid}}`: DOKID
* Informasjon om lånet:
 * `{{Bestnr}}`: Bestillingsnummer for mottatte artikkelkopier (avh_copy.xls)
 * `{{Hentenr}}`: Hentenr for dokumenter til avhenting
 * `{{Utlånsdato}}`: Utlånsdato
 * `{{Forfallsdato}}`: Forfallsdato
 * `{{ForfallVedResDato}}`: Forfallsdato ved reservasjon
 * `{{ForfallVedRes}}`: Vises som "Ved reservasjoner kan documentet bli innkalt fra DATO" _hvis_ forfallsdato ved reservasjon er ulik ordinær forfallsdato. Hvis de er like vises ingenting.
 * `{{InfoEgenfornyingLinje1}}` og `{{InfoEgenfornyingLinje1}}`: Se under
* Annet
 * `{{DagensDato}}`: Dagens dato

Alle datoer formatteres på norsk eller engelsk avh. av brukerens språkinnstilling.


### Om `{{InfoEgenfornyingLinje1}}` og `{{InfoEgenfornyingLinje2}}`

Disse skrives kun ut for utlån til personer (ikke bibliotek) og inneholder informasjon om fornyning.

* Hvis `purretype = E` og `utlånsstatus = UTL/RES` (boka er reservert):
 * `{{InfoEgenfornyingLinje1}}`: NB:
 * `{{InfoEgenfornyingLinje2}}`: Dette dokumentet kan ikke fornyes, da det er reservert for en annen låntaker.
* Hvis `purretype = E` og `utlånsstatus != UTL/RES` (typisk pensumbøker, dagslån):
 * `{{InfoEgenfornyingLinje1}}`: Dette lånet kan du ikke fornye selv på BIBSYS Ask.
 * `{{InfoEgenfornyingLinje2}}`: Kom innom biblioteket hvis du ønsker å fornye dette lånet.
* Ellers:
 * `{{InfoEgenfornyingLinje1}}`: Dette lånet kan du fornye selv på BIBSYS Ask
 * `{{InfoEgenfornyingLinje2}}`: hvis det ikke kommer reserveringer.