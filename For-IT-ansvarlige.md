BIBDUCK-grensesnittet er et [HTML-program](https://en.wikipedia.org/wiki/HTML_Application) og kan kjøres uten noen form for installasjon. Vi anbefaler å kjøre BIBDUCK direkte fra `\\platon\ub-felles\scriptotek\bibduck`. Det ligger en snarvei med et ikon man kan dra til skrivebordet der. 

* Mappen inneholder [stable-treet](https://github.com/scriptotek/bibduck/tree/stable). Ideen er at utvikling skjer på [master-treet](https://github.com/scriptotek/bibduck/tree/master), som så blir flettet inn i stable-treet etter testing. I praksis får man aldri tid til grundig testing og det hender jeg må jobbe direkte med BIBDUCK-utgaven på ub-felles fordi noe må fikses der og da i skranken.

* Selve HTML-programmet har ikke noe ikon. For IE8 og IE9 kunne man legge inn et ikon i `<HTA:APPLICATION>`-taggen, men denne [forsvant](https://connect.microsoft.com/IE/feedback/details/785055/hta-application-tag-does-not-work-in-ie10) med IE10.  

* En annen begrensning med HTML-programmer at det ikke virker å være mulig å feste de til oppgavelinja.