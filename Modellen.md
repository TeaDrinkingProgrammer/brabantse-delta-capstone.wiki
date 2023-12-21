# Het probleem
Het probleem lijkt op het eerste oog vrij simpel: voorspel het toekomstige niveau in het riool. Dit lijkt op het oog een klassiek time-series probleem. We hebben beschikken echter over weersdata in de toekomst die de hoofdmoot moet zijn in de voorspelling. Een klassiek time-seriesprobleem heeft zulke data niet in haar beschikking.

# Feature engineering
Uit het experimenteren blijkt een aantal dingen:
- Features die te maken hebben met tijd hebben weinig invloed
- De features die de meeste invloed hebben zijn de vorige percentages, niet de neerslag
- Voorspellen door middel van de percentage delta werkt slecht

# Arima (Arima/Sarima/Sarimax/Auto-arima)
We gingen op zoek naar een model wat toekomstige data mee kon nemen in haar voorspelling. Arima is een zo'n model. Arima is gemaakt voor het voorspellen van trends, vooral herhalende patronen. Ons probleem past hier niet goed in, aangezien het percentage van het riool geen herhalend patroon is, maar een hele lange tijd niets en dan een grote piek als reactie op neerslag. Het bleek dan ook dat Arima vrijwel niet reageert op de features.

# SVM
Een SVM-model is een model wat door middel van hypervlakken. Het is dus een combinatie van lineaire regressies. Eerst leek een SVM ideaal omdat deze zeer goed kon voorspellen. De voorspelling was voor n+1, dus het percentage over vijf minuten op basis van neerslag en de vorige percentages. Later bleek echter dat de voorspellende kracht vooral kwam van de vorige percentages. Het bleek bij dit model een probleem als je verder wilt voorspellen dan vijf minuten, aangezien het model de errors van zichzelf meeneemt.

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
- cumilatieve lag features in verschillende vormen (bijv. de som van de laatste uren) op zowel de percentage_delta als de neerslag
- een jaar aan trainingsdata meegeven

# Transformers
We hebben kort naar transformers gekeken als optie. Transformers voor time-series problemen is een erg nieuwe toepassing en daarom is er nog geen gemakkelijke oplossing. Hierdoor moet er een custom model gemaakt worden. Hiernaast gaan de voorbeelden die er wel zijn uit van een 'glazen bol' voorspelling, dus zonder exogene data.

# Xgboost
Er is gekeken naar de vatbaarheid van XGboost op het probleem. Er zijn vele parameters geprobeert over twee jaar van input. Xgboost leert met deze hulp vrijwel niet en is daarom vrij snel afgeschreven. Dit komt waarschijnlijk omdat gradient boosted decision trees [erg slecht tegen outliers kunnen](https://datascience.stackexchange.com/a/90524) en onze data bestaat uit vrijwel alleen outliers.

## Adaboost
Adaboost is ook een gradient boosting algoritme. Deze leert ook zo goed als niet. Dit bevestigd opnieuw dat gradient boosting ensembles niet goed werken voor dit probleem.

# Neuraal netwerk
Neurale netwerken werken redelijk, maar niet goed genoeg om te concureren met de lineaire of de random forest modellen.

Mean Squared Error: 616.2660455702141
Mean Absolute Error: 10.431114488130403
r2: 0.0433092640983217

![image](https://github.com/TeaDrinkingProgrammer/brabant-water-capstone/assets/20358521/d4902c28-837e-464e-a81b-5433b4f84feb)

