Bibduck laster automatisk inn alle javascript-filer i plugins-mappen. 

### Din første modul

En modul er egentlig bare et javascript-objekt:
```javascript
var minModul = {
	initialize: function() {
		$.bibduck.log('Hei, jeg er eksempelmodulen!', 'info');
	}
};
```
For å registrere objektet som en Bibduck-modul slenger du det inn i listen `$.bibduck.plugins`:
```javascript
$.bibduck.plugins.push(minModul);
```
Bibduck vil nå skjønne at det er en Bibduck-modul og kalle funksjonen `initialize` ved oppstart. Vi kan forresten like godt registrere modulen i samme operasjon som vi definerer den, slik:
```javascript
$.bibduck.plugins.push({

	name: 'Eksempel-tillegg',

	/**
	 * Kalles av Bibduck ved oppstart
	 */
	initialize: function() {

		$.bibduck.log('Hei, jeg er eksempelmodulen!', 'info');

	}
});
```
Prøv gjerne å legge koden over i en fil i plugins-mappen. Du kan f.eks. kalle filen `eksempel.js`:

### update-funksjonen

En annen viktig API-funksjon er `update`, som kalles av Bibduck hvert 100 ms når et vindu er aktivt. Det er i denne man bør legge kode for å følge med på hva som skjer i Bibsys-vinduet. Argumentet til funksjonen er et `Bibsys`-objekt, som definert i [script/bibsys.js](//github.com/scriptotek/bibduck/blob/master/script/bibsys.js). Titt gjerne i denne filen for å se hvilke metoder som er tilgjengelig. Her er et enkelt eksempel som viser en meldingsboks når man har søkt opp en låner fra LTSØk:

```javascript

$.bibduck.plugins.push({

	melding_vist: false,

	name: 'Eksempel-tillegg',

	/**
	 * Kalles av Bibduck ved oppstart
	 */
	initialize: function() {

		$.bibduck.log('Hei, jeg er eksempelmodulen!', 'info');

	},
	/**
	 * Kalles av Bibduck med rundt 100 millisekunds mellomrom
	 * når et vindu er aktivt.
	 * Argumentet er et Bibsys-objekt for vinduet som har fokus.
	 */
	update: function(bibsys) {

		if (bibsys.get(2,1, 33) === 'Opplysninger om låntaker (LTSØk)') {

			// Sjekk at vi ikke allerede har vist meldingen
			if (!this.melding_vist) {

				// Må settes før vi viser meldingen for å unngå at update kalles
				// på nytt mens meldingen vises
				this.melding_vist = true;

				// Merk at strengene trimmes automatisk
				var etternavn = bibsys.get(5,18,59); // Linje 5, kolonne 18-59.
				var fornavn = bibsys.get(6,18,59);   // Linje 6, kolonne 18-59.

				// Vis melding
				bibsys.alert('Viser info om ' + etternavn + ', ' + fornavn);
			}

		} else {
			this.melding_vist = false;			
		}


	}

});
```

### Andre API-funksjoner


Andre funksjoner som kalles av Bibduck er `loadSettings`, `saveSettings` og `keypress` og `update`. Eksempel på bruk av `loadSettings` og `saveSettings`:

```javascript

$.bibduck.plugins.push({

	melding_vist: false,

	name: 'Stikkseddel-tillegg',

	/**
	 * Kalles av Bibduck ved oppstart
	 */
	initialize: function() {

		$.bibduck.log('Hei, jeg er eksempelmodulen!', 'info');

		// Legger til en innstilling
		$('#settings-form table').append('<tr>' +
		  '<th>' +
		   ' Eksempelinnstilling' +
			' </th><td>' +
			'  <input type="text" id="eksempelinnstilling" >' +
			' </td>' +
			'</tr>');

	},

	/**
	 * Kalles av Bibduck når innstillingene skal lagres
	 */
	saveSettings: function(file) {

		$.bibduck.log('Eksempelmodulen: Lagrer innstillinger', 'info');

		var eksempelinnstilling = $('#eksempelinnstilling').val();
		$.bibduck.config.eksempelinnstilling = eksempelinnstilling;
		file.WriteLine('eksempelinnstilling=' + eksempelinnstilling);
	},

	/**
	 * Kalles av Bibduck når innstillingene skal lastes
	 */
	loadSettings: function(data) {

		$.bibduck.log('Eksempelmodulen: Laster innstillinger', 'info');

		var line;
		for (var i = 0; i < data.length; i += 1) {
			line = data[i]
			if (line[0] === 'eksempeli nnstilling') {
				$.bibduck.config.eksempelinnstilling = line[1];
				$('#eksempelinnstilling').text($.bibduck.config.eksempelinnstilling);
			}
		}
	}
});
```