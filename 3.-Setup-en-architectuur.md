# Package management
## Conda
Voor alle jupyter notebooks zonder pyproject.toml is gebruik gemaakt van conda/mamba. Het gebruik van Mamba is aangeraden aangezien deze vele malen sneller is dan Conda. Bij het installeren van mamba wordt ook conda geinstalleerd, aangezien enkele commandos niet te gebruiken zijn in mamba. https://mamba.readthedocs.io/en/latest/installation/mamba-installation.html

Voor de meeste notebooks kan een environment gemaakt worden met deze packages:
```
mamba create -n bd python=3.11 ipywidgets ipykernel pyarrow openpyxl pandas matplotlib numpy scipy seaborn geopandas shapely scikit-learn
mamba activate bd
mamba install -c conda-forge scikit-learn-intelex
```
Scikit-learn-intelex is een library die scikit-learn sneller maakt voor x86_64 processoren (dus niet alleen voor Intel processoren).Voor meer informatie over scikit-learn-intelex, bekijk deze [pagina](https://intel.github.io/scikit-learn-intelex/latest/quick-start.html).

Pyarrow voegt ondersteuning toe aan pandas voor Parquet-bestanden, openpyxl voor Excel.

Voor alle andere projecten is gebruik gemaakt van [Poetry](https://python-poetry.org/).

# Parquet
Er is voor het opslaan van data gebruik gemaakt van Parquet. Dit omdat Parquet-bestanden vele malen kleiner zijn dan csv of xlsx-bestanden, wat het voor ons makkelijker maakt om ze te uploaden.

