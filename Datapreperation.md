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

De eindconclusie van deze experimenten is dat voor het gebied Rucphen 11 de ideale parameters 23 voorgaande percentages en een opsomming van de laatste 24 tijdspunten is (23 x 5 min = 1u55m), zoals te zien is in de bovenstaande beschrijving.
