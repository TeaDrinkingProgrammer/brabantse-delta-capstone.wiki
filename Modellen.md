# Het probleem
Het probleem lijkt op het eerste oog vrij simpel: voorspel het toekomstige niveau in het riool. Dit lijkt op het oog een klassiek time-series probleem. We hebben beschikken echter over weersdata in de toekomst die de hoofdmoot moet zijn in de voorspelling. Een klassiek time-seriesprobleem heeft zulke data niet in haar beschikking.
# Arima (Arima/Sarima/Sarimax/Auto-arima)
We gingen op zoek naar een model wat toekomstige data mee kon nemen in haar voorspelling. Arima is een zo'n model. Arima is gemaakt voor het voorspellen van trends, vooral herhalende patronen. Ons probleem past hier niet goed in, aangezien het percentage van het riool geen herhalend patroon is, maar een hele lange tijd niets en dan een grote piek als reactie op neerslag. Het bleek dan ook dat Arima vrijwel niet reageert op de features

# SVM
Een SVM-model is een model wat door middel van hypervlakken. Het is dus een combinatie van lineaire regressies. Eerst leek een SVM ideaal omdat deze zeer goed kon voorspellen. De voorspelling was dan n+1, dus het percentage over vijf minuten op basis van neerslag en de vorige percentages. Later bleek echter dat de voorspellende kracht vooral kwam van de vorige percentages. Dit wordt een probleem als je verder wilt voorspellen dan vijf minuten, aangezien het model de errors van zichzelf meeneemt. Bijvoorbeeld:

| Percentage | Neerslag |                             |   |   |   |   |   |   |   |
|------------|----------|-----------------------------|---|---|---|---|---|---|---|
| 0          | 0        |                             |   |   |   |   |   |   |   |
| 0          | 0        |                             |   |   |   |   |   |   |   |
| 0          | 0        |                             |   |   |   |   |   |   |   |
| 0          | 0        |                             |   |   |   |   |   |   |   |
| 0.1        | 0        | Hier begint de voorspelling |   |   |   |   |   |   |   |
| 0.3        | 0        |                             |   |   |   |   |   |   |   |
| 0.8        | 0        |                             |   |   |   |   |   |   |   |
| 1.3        | 0        |                             |   |   |   |   |   |   |   |
| 2.5        | 0        |                             |   |   |   |   |   |   |   |
