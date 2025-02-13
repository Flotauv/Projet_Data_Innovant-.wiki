Le but de cette page est principalement de visualiser la corrélation entre les usages du vélo et les politiques publiques communales et plus particulièrement avec les infrastructures. 

Les parties I et II représentent les informations concernant le notebook "Livrable 3 Notebooks et Datasets/Notebooks/Pour_streamlit (Partie 2).ipynb"

La partie III représente les informations concernant le notebook "Livrable 3 Notebooks et Datasets/Notebooks/legende(Partie2).py" et "Livrable 3 Notebooks et Datasets/Notebooks/stream(Partie2).py"

**<u>I. Le récupération des données <u>**

Pour réaliser cette carte, on a utilisé plusieurs jeux de données. Ces jeux de données ont été dans un premier temps récupérer. Vous trouverez à la suite des informations sur les jeux de données.
  

**A. Pistes cyclables de la métropole de Grenoble**

Ce jeu de données contient les pistes cyclables présentes dans la métropole grenobloise et notamment leurs données géographiques. 

___lien___ : https://www.data.gouv.fr/fr/datasets/pistes-cyclables-de-la-metropole-de-grenoble/

___Qualité___ : Très bonne, données consistantes

___Variables étudiées___ : localisation des pistes cyclables 


**B. Recensement Insee**

Ce jeu de données contient le recensement de la population depuis Insee (Institut nationale de la statistique et des études économiques)

___lien___ : [Fiche - Série historique du recensement de la population | Insee](https://catalogue donnees.insee.fr/fr/catalogue/recherche/DS_RP_SERIE_HISTORIQUE)

___Qualité___ : Très bonne

___Variables étudiées___ : Nombre d’habitants en résidence principal par communes par année


**C. Nombre et emplacement des arceaux à vélo**

Ce jeu de données contient les emplacements et le nombre des arceaux à vélo présents dans la commune de Grenoble.

___lien___: https://www.data.gouv.fr/fr/datasets/les-arceaux-a-velo-sur-le-territoire-de-grenoble/

___Qualité___ : Problèmes sur les métadonnées / Manque de contexte et de documentation sur le jeu de données, manque de descriptions sur les données, données peu récentes

___Variables étudiées___: Identification de l’arceau, coordonnées géographiques, nombre d’arceaux, type d’arceau, date de création.


**D. Comptages du nombre de trajets moyen journalier et leurs emplacements dans la région Grenobloise**

Ce jeu de données contient les résultats des comptages réalisés dans la région grenobloise selon différents mode de transport et  particulièrement sur les trajets à vélo. 

___lien___: https://www.data.gouv.fr/fr/datasets/resultats-de-l-observatoire-des-comptages-de-mobilite/

___Qualité___: Description des données présente, documentation absente, couverture temporelle et spatiale

___Variables étudiées___: Identifiant du site de comptage, localisation géographique, type de comptage, date et heure de comptage, nombre de passages, sens de circulation


**<u>II. La transformation des données <u>**

Dans un second temps, nous avons transformer les données pour ensuite les visualiser sur streamlit. 

**A. Pistes cyclables**

Il est nécessaire de convertir les données en objets géométriques puis de les nettoyer, puis de transformer en Geodataframe puis de définir le CRS sur 3857. 
Enfin on exporte sous le nom Pistes.csv


**B. Recensement Insee + Pistes cyclables = communes_pistes.csv**

Il faut filtrer les codes communales des villes limitrophes à Grenoble. On filtre pour ne garder que les communes, que les résidences principales, que la population des ménages, que l'année 2021 et on ajoute les noms des communes.
Il faut ensuite télécharger les limites administratives de chaque commune et les ajouter au dataframe.
Il faut faire une jointure spatiale pour associer les pistes aux communes dans lesquelles elles sont. Attention, il est nécessaire de découper certaines pistes cyclables. 
Enfin on exporte sous le nom Pistes_segmentees.csv

Pour créer le fichier communes_pistes.csv, il est nécessaire de calculer la distance de chaque piste. Puis on créer un dataframe avec comme id les communes et le nombre de km de piste de chacune d'entre elles. Il faut simplifier les noms pour qu'ils coïncident avec les autres jeux de données. On ajoute alors le nombre d'habitants récupérées depuis l'Insee. On peut alors calculer des KPI comme les Km/habitants ou Km/superficie ou encore Km/densite.

Enfin on exporte sous le nom communes_pistes.csv

**C. Comptages**

On ne conserve que l'année 2022 et que les trajets moyens journaliers ainsi que les points géographiques.
On calcule les rayons des cercles qui seront affichés sur la carte afin que la surface soit proportionnelle à la valeur. 
On inverse latitude et longitude pour garder une forme de cohérence entre les données géographiques des différents csv. 
Enfin on exporte sous le nom comptages.csv

**D. Arceaux**

On convertit le jeu de données en tant que Geodataframe. 
On inverse la latitude et la longitude pour garder une forme de cohérence entre les données géographiques des différents csv. 
On calcule les rayons des cercles qui seront affichés sur la carte afin que la surface soit proportionnelle à la valeur. 
Enfin on exporte sous le nom Arceaux2.csv

**<u>III. Visualisation sur streamlit<u>**

**A. La carte**

La carte est réalisé avec les librairies streamlit, folium geodandas et shapely. Le but de cette carte est de pouvoir afficher ou non certaines caractéristiques comme les arceaux, les pistes cyclables, les stationnement métro vélo ou encore les résultats des comptages de vélo. 

**B. La légende**

La légende a été fait dans un autre notebook, le résultat de celui ci étant une image que l'on a ajouté directement dans le streamlit. Celle ci ne nécessitant pas d'être interactive, il était plus rapide de simplement ajouter l'image dans le streamlit que de la générer à chaque fois que l'on vient dans sur la page. 

**C. La matrice**

La matrice avec les KPI calculé précédemment comme Km_de_pistes/densité par commune permet d'ajouter des informations complémentaires permettant la bonne interprétation de la page.
