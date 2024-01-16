In dit hoofdstuk worden de methoden van het optimaliseren in grote lijnen behandelt. De optimaliseringscode met comments is te vinden in 'linear_regression'

# Optuna
Bij het trainen van en het experimenteren met modellen is veel gebruik gemaakt van Optuna. Optuna is een hyperparameteroptimalisatieframework dat is ontworpen om machine learning-modellen te verbeteren door automatisch de beste set hyperparameters te ontdekken. Optuna doet dit door heuristieken te gebruiken, waardoor het een stuk sneller is dan alle mogelijke combinaties af te gaan (een grid-search). Het kan hiernaast heel makkelijk geoptimaliseerd worden. Hieronder een voorbeeld met Optuna voor een random forest:

```python
import optuna
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score
from sklearn.datasets import load_iris

# Laden van de dataset
data = load_iris()
X_train, X_test, y_train, y_test = train_test_split(data.data, data.target, test_size=0.2, random_state=42)

# Definiëren van de optimalisatiefunctie
def objective(trial):
    # Hyperparameters om te optimaliseren
    n_estimators = trial.suggest_int('n_estimators', 50, 200)
    max_depth = trial.suggest_int('max_depth', 2, 32, log=True)
    
    # Model bouwen met de gekozen hyperparameters
    model = RandomForestClassifier(n_estimators=n_estimators, max_depth=max_depth, random_state=42)
    
    # Model trainen
    model.fit(X_train, y_train)
    
    # Voorspellingen maken op het testset
    predictions = model.predict(X_test)
    
    # Evaluatie met nauwkeurigheid
    accuracy = accuracy_score(y_test, predictions)
    
    return accuracy

# Optimalisatieproces starten
study = optuna.create_study(direction='maximize')
study.optimize(objective, n_trials=100)

# Beste hyperparameters ophalen
best_params = study.best_params
print(f"Beste Hyperparameters: {best_params}")

# Beste nauwkeurigheid ophalen
best_accuracy = study.best_value
print(f"Beste Nauwkeurigheid: {best_accuracy}")
```
In de code bestaat uit een paar onderdelen: de objective functie en de study. De objective functie is waar het model getraint wordt met een set gekozen hyperparameters. Dit gebeurt door middel van de `trail.suggest` code. De functie wordt aan optuna meegegeven, er wordt verteld wat het doel is (maximaliseer het getal wat terugggeven wordt door de functie, dus de accuraatheid) en er optuna bepaald in 100 experimenten (trails) wat de beste parameters zijn.

Een belangrijke kanttekening is dat, ondanks dat we Optuna hebben gebruikt, het probleem simpel genoeg is dat het niet erg veel toevoegt tegenover bijvoorbeeld een for-loop. Optuna is niet intensief gebruikt voor hyperparametertuning maar wel voor het vinden van de beste features.

# TPOT
**TODO**, werkte niet