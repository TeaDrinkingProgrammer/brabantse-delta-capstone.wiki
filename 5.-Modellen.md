# Het probleem
Het probleem lijkt op het eerste oog vrij simpel: voorspel het toekomstige niveau in het riool. Dit lijkt op het oog een klassiek time-series probleem. We hebben beschikken echter over weersdata in de toekomst die de hoofdmoot moet zijn in de voorspelling. Een klassiek time-seriesprobleem heeft zulke data niet in haar beschikking. Een andere moeilijkheid is dat zogenaamde "outliers" inherent zijn aan het probleem: het regent heel vaak niet, en dus zijn voor een model alle regenbuien relatief uitschieters. Sommige modellen kunnen slecht tegen uitschieters en het advies is dan vaak om deze weg te halen of te verminderen, maar dat is hier dus onmogelijk. Een ander effect van dit fenomeen is dat een model kan leren dat een nummer rond de nul een relatief goede score geeft, omdat het dus meestal niet regent.

In het begin keken we naar het probleem als een time-series probleem. Later zijn we het meer gaan beschouwen als een normaal ML probleem met andere datapunten. Uiteindelijk zijn we geeindigt met een dataset zoals hieronder en hebben we meerdere ML algoritmen geprobeert, zoals varianten van een lineaire regressie en random forests.


De traindata ziet er dan ongeveer zo uit.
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

Hier is n het huidige tijdvak (er is elke vijf minuten een nieuw tijdvak).

Voor het trainen geld: y = percentage_current en X = alle andere rijen. Met andere woorden: het model moet het huidige percentage voorspellen op basis van alle andere kolommen. Hier zijn de belangrijkste variabelen in de regel eerst de voorgaande percentages, daarna een significante bijdrage van de neerslag en een zeer kleine bijdrage van de data.

Nadat een model is getrained op het voorspellen van het volgende percentage, moet gekeken worden of deze ook werkt als we verder in de toekomst voorspellen. Dit doen we door de voorspelling van het model aan de dataset toe te voegen en op basis daarvan weer een voorspelling te doen.

![recursief model](https://github.com/TeaDrinkingProgrammer/brabant-water-capstone/assets/20358521/abd6470c-4784-4082-af06-4053d2e7da64)

Dat een model goed scoort op het voorspellen van het volgende tijdvak wilt niet altijd zeggen dat het ook langere voorspellingen kan doen, maar het is wel een goede indicatie. Een probleem kan namelijk zijn dat het model kleine fouten vergroot waardoor de voorspellingen na een paar tijdvakken zeer slecht worden.

Een aanpak die we hebben geprobeert maar die slecht werkt, is om het model alleen het verschil in niveau te laten voorspellen. Het voordeel hiervan is dat er geen verschil is in de taak van het model in het trainstadium en het gebruikstadium. Het blijkt alleen dat dit slechter werkt als de voorgenoemde aanpak.

# Afgeschreven modellen in volgorde van experimenten
## Arima (Arima/Sarima/Sarimax/Auto-arima)
We gingen op zoek naar een model wat toekomstige data mee kon nemen in haar voorspelling. Arima is een zo'n model. Arima is gemaakt voor het voorspellen van trends, vooral herhalende patronen. Ons probleem past hier niet goed in, aangezien het percentage van het riool geen herhalend patroon is, maar een hele lange tijd niets en dan een grote piek als reactie op neerslag. Het bleek dan ook dat Arima vrijwel niet reageert op de features.

## SVM
Een SVM-model is een model wat door middel van hypervlakken. Het is dus een combinatie van lineaire regressies. Eerst leek een SVM ideaal omdat deze zeer goed kon voorspellen. De voorspelling was voor n+1, dus het percentage over vijf minuten op basis van neerslag en de vorige percentages. Later bleek echter dat de voorspellende kracht vooral kwam van de vorige percentages. Het bleek bij dit model een probleem als je verder wilt voorspellen dan vijf minuten, aangezien het model de fouten van zichzelf meeneemt.

Bijvoorbeeld:

| Percentage | Neerslag |                                    |   |   |   |   |   |   |   |
|------------|----------|------------------------------------|---|---|---|---|---|---|---|
| 0          | 0        |                                    |   |   |   |   |   |   |   |
| 0          | 0        |                                    |   |   |   |   |   |   |   |
| 0          | 0        |                                    |   |   |   |   |   |   |   |
| 0          | 0        |                                    |   |   |   |   |   |   |   |
| 0.1        | 0        | Hier begint de voorspelling        |   |   |   |   |   |   |   |
| 0.3        | 0        |                                    |   |   |   |   |   |   |   |
| 0.8        | 0        |                                    |   |   |   |   |   |   |   |
| 1.3        | 0        |                                    |   |   |   |   |   |   |   |
| 2.5        | 0        |                                    |   |   |   |   |   |   |   |

…

| Percentage | Neerslag |                                    |   |   |   |   |   |   |   |
|------------|----------|------------------------------------|---|---|---|---|---|---|---|
| 21         | 0        |                                    |   |   |   |   |   |   |   |
| 21.1       | 0        |                                    |   |   |   |   |   |   |   |
| 21.1       | 0        | Het percentage vlakt af rond de 20%|   |   |   |   |   |   |   |

Experimenten om dit te mitigeren werkten niet:
- percentage_delta (de stijging of daling van het niveau) voorspellen op basis van neerslag
- cumulatieve lag features in verschillende vormen (bijv. de som van de laatste uren) op zowel de percentage_delta als de neerslag
- een jaar aan trainingsdata meegeven

## Transformers
We hebben kort naar transformers gekeken als optie. Transformers voor time-series problemen is een erg nieuwe toepassing en daarom is er nog geen gemakkelijke oplossing. Hierdoor moet er een custom model gemaakt worden. Hiernaast gaan de voorbeelden die er wel zijn uit van een 'glazen bol' voorspelling, dus zonder toekomstige data.

## Gradient boosters
### Xgboost
Er is gekeken naar de vatbaarheid van XGboost op het probleem. Er zijn vele parameters geprobeerd over twee jaar van input. Xgboost leert met deze hulp vrijwel niet en is daarom vrij snel afgeschreven. Dit komt waarschijnlijk omdat gradient boosted decision trees [erg slecht tegen outliers kunnen](https://datascience.stackexchange.com/a/90524) en onze data bestaat uit vrijwel alleen outliers.

### Adaboost
Adaboost is ook een gradient boosting algoritme. Deze leert ook zo goed als niet. Dit bevestigd opnieuw dat gradient boosting ensembles niet goed werken voor dit probleem.

## Neuraal netwerk
Neurale netwerken werken redelijk, maar niet goed genoeg om te concureren met de lineaire of de random forest modellen.

Mean Squared Error: 616.2660455702141
Mean Absolute Error: 10.431114488130403
r2: 0.0433092640983217

![image](https://github.com/TeaDrinkingProgrammer/brabant-water-capstone/assets/20358521/d4902c28-837e-464e-a81b-5433b4f84feb)

# Veelbelovende modellen

## Lineaire modellen

Bij het proberen van linieaire modellen zijn de Ridge/Lasso en Elasticnet varianten geprobeert. Ridge/Lasso is een variant van een lineaire regressie die regularizering gebruiken om om te gaan met meerdere variabelen die met elkaar correleren, wat bij ons zeer sterk het geval is. Elasticnet combineert de specifieke methodes van Ridge en Lasso. Alle drie de modellen werken vrij goed, wat suggereert dat het probleem simpel genoeg is waar de input heel duidelijk de variabelen voorspelt.

## Random Forest Regressor
Een Random Forest Regressor is een ensemble methode waar meerdere beslisbomen worden getraint. Deze beslisbomen worden dan gecombineerd en er wordt een voorspelling gedaan op basis van de combinatie van de voorspellingen van de individuele bomen.

De Random Forest werkt erg goed voor ons probleem. Dit is niet erg verbazingwekkend omdat Random Forests, of RFs, samen met varianten van linieaire regressies een van de meest voorkomende ML-methoden zijn. Random Forests zijn heel krachtig omdat het een simpele methode is die erg uitlegbaar en snel is. Het laat ook weer zien dat bij dit probleem vooral feature-engineering belangrijk is in plaats van het vinden van het instellen van een complex model.

![Random Forest explainer](https://github.com/TeaDrinkingProgrammer/brabant-water-capstone/assets/20358521/9d0dc979-9c3c-4529-b3db-0a3e87ae7bc4)


