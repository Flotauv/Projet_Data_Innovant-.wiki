
### Tableau de bord partie 3 (Etude de cas de l'INP)

Travail sur cinq jeux de données : 2020, 2021, 2022, 2023 et 2024. Chaque jeu de données décrit le trajet type de l'utilisateur (modes de transport utilisés et kilomètres parcourus pour chaque mode) et le compare au trajet réalisé le jour du challenge mobilité.

**Ces jeux de données ne sont pas ouverts au public.**

Intitulés des jeux de données:
2020_ChallengeMobilite_9-24-2020_9_7 EXTRACTION
2021_ChallengeMobilite21_v2
2022_Challengemobilite2022_v2
2023_Challengemobilite2023_6-5-2023_9_14 extraction
2024_Challengemobilite2024_6-4-2024_13_28

Tous les notebooks et les jeux de données se trouvent dans le dossier du même nom. De plus, certains jeux de données ceux intermédiaires, pour l'analyse) se trouvent aussi dans le dossier "BaseDeDonnées", utilisé pour la construction des pages Streamlit (dossier "pages")



**Etape 1: Pour chaque jeu de données: Nettoyage des données, export d'un tableau intermédiaire pour la construction des histogrammes, export des jeux de données pour construire les matrices (notebooks: "Data INP "Année" (Traitement et visu 5-matrice)(Partie 3)")**

1: Analyse exploratoire
2: Isolement des données sur le trajet type et non sur le trajet challenge mobilité
3: Remplacement des valeurs 0.0 par des NaN
4: Elimination des valeurs aberrantes
5: Calculs pour chaque mode de transport, dans un nouveau tableau: somme des occurrences de chaque mode de transport, distance totale faite avec un mode de transport, et distance moyenne par mode de transport
6: Rajout de deux nouvelles colonnes: Proportion des occurrences (%), Proportion distance totale (%)
7: Renommage des colonnes ajoutant en suffixe l'année de l'analyse, sauf pour la colonne mode de transport: pour faire les futures jointures avec les autres années
8: Export du tableau dédié à une année sous le nom de "INP2021Final.csv" (cinq fichiers pour cinq années: 2020,2021,2022,2023,2024)
9: Ces jeux de données seront réutilisés pour le notebook "SynthèseINP(visu1,2,3-histogramme)(Partie 3)"

--

9: Histogrammes sur les différentes colonnes du nouveau tableau
10: Constructions des matrices
11: Reprise du jeu de données de base (df), on re-isole les trajets quotidiens pour chaque usager. (dfanalyse)
12: Remplace des NaN par des 0.0
13: Nouvelle colonne pour sommer les km réalisés par chaque usager sur son trajet type. Colonne intitulé "Distance totale du trajet"
14: Elaboration d'une fonction pour la création d'une nouvelle colonne "Type de trajet". Sur chaque ligne, on associe une étiquette en fonction de la colonne "Distance totale du trajet". Voir types sur notebook
15: Le tableau est exporté sous le nom de "INP2020Matrice.xlsx". Un xlsx pour chaque année. 
16: Les jeux de données seront réutilisés pour la création des matrices sur streamlit.
17: Création d'une heatmap: ordonnée donne les types de trajet, l'abscisse les modes de transport. Une case représente le nombre de fois où un mode de transport est utilisé pour un type de trajet.

**Etape 2: Construction des visualisations 1 à 3, notebook:"SynthèseINP(visu1,2,3-histogramme)(Partie 3)"**
1: Fusion des jeux de données "INPAnnéeFinal.csv" (cinq), sur la colonne "mode de transport". 
2: Export du tableau fusionné sous le nom de "df_merged". Il sera réutilisé pour faire les histogrammes sur Streamlit.
2: Construction de trois histogrammes, représentant l'évolution sur les cinq années des colonnes "Distance Moyenne (km)", "Proportion Occurrences (%)", "Proportion Distance Totale (%)"

**Etape 3: Construction du diagramme à barres (visualisation 6), notebook: "Les raisons du mode de transport (Visu 6-choix-barres)(Partie 3)"**
1: Import du jeu de données "2021_ChallengeMobilite21_v2"
2: On isole dans "df_choix" la colonne "33. Pourquoi avez-vous choisi ce mode de transport pour vous rendre sur votre lieu de travail ?_(3 réponses maximum)".
3: "df_choix" est exporté "choix.xlsx" pour streamlit  
4: Grâce au module "from collections import Counter", nous comptons les occurrences (raisons) qui poussent les usagers à choix un mode de transport. On synthétise tout ça dans un diagramme à barres.

**Etape 4: Construction de la courbe permettant de voir l'impact du Challenge Mobilité, notebook: "Impact du Challenge mobilité (visu 4-courbe)(Partie 3)"**
1: Pour chaque jeu de données primaires (tout en haut). On calcul un objet "progressionAnnée" (remplacer Année) qui donne la progression de l'usage des modes de transport vert sur les modes de transport sale. (en %). 
2: On fusionne tous les objets dans un nouveau tableau "df"
3: Le tableau est exporté pour créer la courbe montrant l'évolution de l'impact du challenge (visualisation 4), "ImpactChallenge.xlsx"

Tous les notebooks sont réutilisés (code) pour faire les pages streamlit (dossier pages). 

