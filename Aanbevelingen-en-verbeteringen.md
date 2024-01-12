Door het process door te gaan van het maken van een model, zijn we tegen een aantal gaten in de data aangelopen. Deze zouden meegenomen kunnen worden om de infrastructuur van Brabantse Delta nog beter in te richten voor Machine Learning en AI.

# Data
De data die wij hebben ontvangen is in het algemeen goed, maar er zitten nog wel verbeterpunten.

## Wiwb
In de data van de Wiwb zitten gaten.De precieze data zijn te vinden in [dit bestand](https://github.com/TeaDrinkingProgrammer/brabant-water-capstone/files/13902503/wiwb_missing_data.xlsx)). De gaten zijn vooral gaten van 5 minuten, maar soms ook van 10 minuten of zelfs een hele dag. De code die gebruikt is om dit te onderzoeken is te vinden in missing_data.ipynb. Een visuele weergave van de missende data is hieronder te zien:

![missing_data](https://github.com/TeaDrinkingProgrammer/brabant-water-capstone/assets/20358521/03546563-486e-424e-bf6c-cc87b819cbb2)

We hadden door een eigen fout in dataverwerking zelf nog meer gaten in de data gegenereert. Nadat we deze hadden weg weten te halen was er een merkbare verbetering in het model. Het verhelpen van de gaten in de WIWB-data kan dus ook helpen.

## Percentagedata
De percentagedata is aangeleverd in de vorm van CSVs. We weten niet of dit ook de bronvorm is, maar in de aangeleverde bestanden zijn wat inconsistenties. Voorbeelden zijn het door elkaar gebruiken van ',' en ';' als scheidingstekens, het meeleveren van de metadata als header voor het bestand zodat het niet direct door pandas ingelezen kan worden. De meeste van dit soort problemen zijn niet onoverkombaar en de meesten hebben we met wat lichte datacleaning op kunnen lossen. De toegepaste stappen zijn te vinden in het hoofdstuk "datapreperation". Een gemakkelijke stap is om de data in te voeren als Parquet bestand, net als de Wiwb-data.

# Data als startpunt voor een ML/AI-model in plaats van BI
We hebben voor nu het gebied Rucphen 11 gebruikt om onze analyses te doen. De data van dit gebied zijn in het algemeen goed gestructureerd: er mist geen data zoals bij het Wiwb, de data klopt en is in een goede structuur. De data is vanuit een BI opzicht goed georganiseerd. Er is alleen niet voor elk gebied dezelfde data: het schijnt alleen dat de hoeveelheid data maar vooral ook de soorten data verschillen per pomp en gebied. Een grote verbeterslag zou dus gehaald kunnen worden door de soort data die verzamelt wordt over alle gebieden gelijk te trekken en om meer data te verzamelen waar dit interessant is.

Een interessante casus is bijvoorbeeld het maken van een nog preciezer model dan die in dit project is gemaakt. Veel data hiervoor is er al: de percentages en de debieten zijn al beschikbaar. Een missend stuk voor een sluitend model wat misschien zelfs een fysiek model zou kunnen vervangen en/of faciliteren, is het water wat verpompt is door een pomp. In dit geval is de data in een gebied namelijk compleet sluitend: de inputdata en de outputdata heffen elkaar op. Als dit zo is kan het probleem benadert worden als een wiskundige functie en dit betekend dat een ML/AI-model nog veel beter kan presteren.

Dit is maar één voorbeeld van zo'n toepassing: door met een AI/ML-bril naar data te kijken in plaats van alleen met een BI-bril kan meer data verzamelt worden die niet perse waardevol is voor BI, maar wel voor AI/ML. Hier is het ook belangrijk om domeinexperts uit het veld mee te nemen met deze verandering van visie, omdat zij vaak weten waar verbeterpunten of kansen liggen.

# Simpele modellen als startpunt
In het begin van dit project werd gedacht dat er specifiek time-series modellen nodig waren. Uiteindelijk bleek dat door het probleem om te zetten naar een 'normaal' ML-probleem vooral de simpele modellen heel goed presteren: lineaire regressies en random forests. Deze modellen bestaan al erg lang: het idee van een random forest komt uit '95 en was 'doorontwikkeld' in 2006 en een liniaire regressie is niets meer dan een wiskundige functie. Het goede nieuws is dat de implementaties hierdoor erg stabiel zijn en de ontwikkelingen niet zo extreem snel zijn als aan de grenzen van de AI-wereld. Zoals dit project laat zien kan heel veel gedaan worden door data cleaning, experimentatie en data preperation. Vooral met de voorgenoemde verbeteringen zijn Machine Learning modellen daarom een erg interessante (eerste) stap voor Brabantste Delta.

Er zijn wel ontwikkelingen in de AI-wereld die interessant kunnen blijken, zoals transformators. De ontwikkelingen in transformers op het gebied van tabulaire data zijn echter nog vrij nieuw en transformatoren kosten ordes van grootte meer tijd en geld en brengen hoogstwaarschijnlijk voor nu niet veel voordelen voor de meerderheid van de toepassingen bij Brabantse Delta. De domeinen waar transformatoren op het moment erg interessant zijn is in het gebied van taal, audio en de raakvlakken tussen die twee (denk aan ChatGPT).

# Overige voorstellen
- De datakwaliteit kan mogelijk verhoogt worden door storingen bij te houden en dit mee te nemen in de datapreperation proces.
