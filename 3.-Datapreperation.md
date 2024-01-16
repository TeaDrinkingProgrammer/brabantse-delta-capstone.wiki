# ETL
De dataverwerking heeft twee stappen:
1. De WIWB neerslagsdata (neerslag_ai) wordt opgehaalt. In de Pythoncode worden coordinaten ingevoerd voor een gemaal. De Pythoncode zoekt op in welke polygon dit gemaal ligt. Vervolgens wordt de data voor deze polygon uit de bestanden gehaald. Alleen de beste data komt in het uiteindelijke bestand, dus eerst datakwaliteit 'final_reanalysis', daarna 'early_reanalysis' etc. Try_map exporteerd deze data naar polygon_x.parquet, waar x staat voor het nummer van de polygon.

2. Het 'etl' script pakt alle CSV-bestanden met debieten en percentages en zet deze om naar 2 parquet bestanden. Een is de data, de andere is de metadata die in de eerste 15 regels staat. Het laatste bestand heeft dezelfde naam met een metadata.parquet extentie i.p.v een .parquet extentie. Sommige bestanden moeten voor het gebruik van het script nog met de hand schoongemaakt worden. Zie hiervoor de README.md in de data-map.

2. data-cleaning.ipynb haalt de percentagedata van een gebied op, rucphen_11, en maakt deze schoon. Vervolgens wordt deze data samengevoegd tot een volgende structuur:

| timestamp            | precipitation |
|----------------------|---------------|
| 0                    | 2019-01-01 00:00:00 | 0.0           |
| 1                    | 2019-01-01 00:05:00 | 5.0           |
| 2                    | 2019-01-01 00:10:00 | 1.0           |

Deze wordt opgeslagen als rucphen_precipitation.parquet.
Alle andere code die te maken hebben met het trainen van modellen gebruiken dit bestand als bron.

# Lagfeatures
In het hoofdstuk "modellen" is kort iets genoemd over de inputdata.

```
day                                 dag vd maand: 0 tm 29-31
month                               maandnummer: 1 tm 12
dayofweek                           dag van de week: 1 tm 7
hour                                uur: 0 tm 23
rainfall_current                    Neerslag in mm in tijdvak n
percentage_current                  Percentage vulling in het riool in de vorige 5 minuten
rainfall_previous_24                Neerslag in de laatste 24 tijdvakken (22*5=110 minuten). Cumulatief
percentage_previous_1               Percentage in tijdvak n-1 (5 minuten geleden)
percentage_previous_2               Percentage in tijdvak n-2 (10 minuten geleden)
t/m percentage_previous_23
```

Een belangrijke variabele in het success van het model was het vinden van de beste input aan lagfeatures. Het testen van deze lagfeatures is geautomatiseerd de "linear regression" notebook. Experimenten waren vooral in het vinden van de ideale hoeveelheid voorgaande percentages om mee te geven. Te veel en het trainen duurt lang en kan slechter gaan overfitten, te weinig en het model leert niet. Een ander experiment was het vinden van een ideale cummulatie van regendata. 

De eindconclusie van deze experimenten is dat voor het gebied Rucphen 11 de ideale parameters 22 voorgaande percentages en een opsomming van de laatste 24 tijdspunten is (23 x 5 min = 1u55m), zoals te zien is in de bovenstaande beschrijving. Er is ook gegekeken of het starten bij latere waarden effect heeft (bijvoorbeeld de som van n-5 tot n-10), maar dit bleek niet zo te zijn.

# Overige bevindingen op het gebied van data preperation
Tegen de intuitie in leert een model beter als de train en testdata geshuffled wordt. Dit kan komen doordat de data pas geshuffled wordt na de data prepertation (dus met lag features) en de voorspelling alleen afhankelijk is van één rij.

