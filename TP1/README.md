# TP1 | Webscraping ENSAE Dakar 2026 2027

Ce travail pratique porte sur la manipulation de listes et de données JSON, l'interrogation d'API paginées et l'analyse de données économiques et météorologiques.

## Contenu

| Fichier | Description |
| --- | --- |
| [Notebook/TP1_NIANG_Papa_Amadou.ipynb](Notebook/TP1_NIANG_Papa_Amadou.ipynb) | Version Python du TP |
| [Rmarkdown/TP1_NIANG_Papa_Amadou.Rmd](Rmarkdown/TP1_NIANG_Papa_Amadou.Rmd) | Version R Markdown du TP |

La version Python récupère les indicateurs de croissance du PIB et d'inflation pour les pays de l'UEMOA entre 2010 et 2023, ainsi que les données météorologiques quotidiennes d'Abidjan pour 2024. Elle produit des tableaux, des graphiques et un test de corrélation de Spearman.

## Exécuter le notebook Python

Il nécessite Jupyter, `ipykernel`, `requests`, `pandas`, `matplotlib` et `scipy`, ainsi qu'une connexion aux API.

Par exemple, sous Windows, depuis la racine du dépôt et avec Python 3.12 installé et accessible via le lanceur `py` :

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install notebook ipykernel requests pandas matplotlib scipy
cd TP1\Notebook
python -m notebook TP1_NIANG_Papa_Amadou.ipynb
```

Un environnement Python existant contenant ces dépendances peut aussi être utilisé. Dans Jupyter ou VS Code, sélectionner cet environnement comme noyau puis exécuter les cellules dans l'ordre. Lancer le notebook depuis `TP1/Notebook` permet de créer les fichiers bruts dans `TP1/Notebook/data/raw/`.

## Exécuter le fichier R Markdown

Il faut R 4.1 ou une version ultérieure, Pandoc et les packages `rmarkdown`, `knitr`, `httr2`, `jsonlite`, `dplyr` et `ggplot2`. RStudio fournit normalement Pandoc. Pour installer les packages dans R :

```r
install.packages(c("rmarkdown", "knitr", "httr2", "jsonlite", "dplyr", "ggplot2"))
```

Ouvrir ensuite le fichier `.Rmd` dans RStudio et utiliser **Knit**. Les données brutes sont enregistrées dans `data/raw/`, relativement au dossier du document lors du rendu.

## Données et sources

Le notebook enregistre les réponses brutes sous `data/raw/`.

- [Banque mondiale | World Development Indicators](https://data.worldbank.org/indicator/NY.GDP.MKTP.KD.ZG) : croissance du PIB, inflation et PIB courant ; licence CC BY 4.0.
- [Open-Meteo | Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) : données météorologiques historiques ; licence CC BY 4.0.
- [GeoNames | Abidjan](https://www.geonames.org/2293538/abidjan.html) : coordonnées de la ville ; licence CC BY 4.0.
