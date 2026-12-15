# 🎬 Homeflix — Application de recommandation de films

## Présentation du projet

Homeflix est une application de recommandation de films conçue pour explorer l'utilisation des techniques d'analyse de données et d'apprentissage automatique dans la personnalisation de contenus.

Le projet est né de l'idée de développer une plateforme simplifiée de streaming capable d'analyser les préférences des utilisateurs et de leur proposer des films pertinents à partir des comportements et des évaluations d'autres utilisateurs. Plutôt que de s'appuyer uniquement sur les genres ou les descriptions des films, l'application exploite l'historique des notes pour identifier des tendances et des similitudes entre les préférences des utilisateurs.

L'objectif était de concevoir une application complète combinant collecte de données, gestion de bases de données, apprentissage automatique, développement d'API et visualisation interactive, au sein d'une architecture modulaire et conteneurisée.

## Sommaire
- [Approche et logique de recommandation](###Approche-et-logique-de-recommandation)
- [Architecture et technologies](###Architecture-et-technologies)
- [Environnement technique](###Environnement-technique)
- [Compétences développées](###Compétences-développées)
- [Objectifs du Projet](###Objectifs-du-Projet)
- [Architecture Globale](#Architecture-Globale)
- [Structure du Projet](###Structure-du-Projet)
- [Installation](#Installation)
- [Navigation Dans l'Application](#Navigation-Dans-lApplication)
- [Auteurs](#Auteurs)


## 🔍 Approche et logique de recommandation

L'application repose sur le **filtrage collaboratif (Collaborative Filtering)**, une méthode de recommandation qui exploite les préférences et les habitudes d'évaluation de plusieurs utilisateurs pour identifier des contenus susceptibles de correspondre à leurs goûts.

Le moteur de recommandation suit plusieurs étapes :

1. **Préparation des données :** les métadonnées des films et les évaluations des utilisateurs sont collectées respectivement depuis l'API TMDB et des jeux de données Kaggle. Les données sont nettoyées, structurées et intégrées dans une base de données centralisée.
2. **Construction de la matrice utilisateur-film :** une matrice est constituée avec les utilisateurs en lignes, les films en colonnes et les notes comme valeurs. Les évaluations manquantes sont représentées par des zéros.
3. **Factorisation matricielle (SVD) :** la méthode `TruncatedSVD` de Scikit-learn est appliquée afin de décomposer la matrice des évaluations en représentations de dimension réduite. Cette opération permet de mettre en évidence des relations latentes entre les utilisateurs et les films.
4. **Prédiction des notes :** les représentations obtenues sont utilisées pour reconstruire une matrice de notes estimées. Les scores prédits sont ensuite ramenés sur une échelle de 0 à 10.
5. **Génération des recommandations :** les films déjà évalués par l'utilisateur cible sont exclus. Les autres films sont classés selon leurs notes prédites, afin de sélectionner les 10 recommandations les mieux classées.

Cette approche permet de suggérer des films à partir des tendances et des similitudes observées dans les comportements collectifs, sans dépendre exclusivement des caractéristiques descriptives des films.

## 🏗️ Architecture et technologies

Homeflix repose sur une architecture applicative modulaire organisée autour de trois composants principaux :

**1. Couche Données — DuckDB et traitement des données**

- DuckDB assure le stockage centralisé des métadonnées des films et des évaluations des utilisateurs dans une base de données relationnelle.
- L'intégration de l'API TMDB permet de récupérer les informations relatives aux films.
- Les jeux de données Kaggle fournissent l'historique des interactions et des évaluations utilisateurs-films.
- Pandas est utilisé pour l'ingestion, le nettoyage, la transformation et la manipulation des données.
- SQL permet d'interroger et d'agréger les données nécessaires aux traitements de recommandation et aux analyses statistiques.

**2. Backend — FastAPI et apprentissage automatique**

- FastAPI expose les fonctionnalités de l'application à travers une API REST.
- Scikit-learn implémente le moteur de recommandation basé sur la factorisation matricielle SVD.
- NumPy prend en charge les opérations matricielles et les calculs numériques.
- Pydantic permet de structurer et de valider les données échangées par l'API.
- Loguru assure la journalisation des événements et le suivi des erreurs de l'application.

Le backend centralise les accès à la base de données, la génération des recommandations et les traitements statistiques, indépendamment de l'interface utilisateur.

**3. Frontend — Streamlit et visualisation des données**

- Streamlit permet de développer un tableau de bord interactif à partir duquel les utilisateurs peuvent explorer les données cinématographiques et consulter leurs recommandations personnalisées.
- Requests assure la communication avec le backend à travers des requêtes HTTP.
- Pandas structure les données retournées par l'API.
- Altair et les composants de visualisation de Streamlit permettent de représenter les résultats analytiques sous forme de graphiques et de tableaux interactifs.

Le tableau de bord propose notamment des statistiques sur les films, la distribution des notes, l'analyse des genres et des années de sortie, l'activité des utilisateurs ainsi que des recommandations personnalisées.

**4. Déploiement et conteneurisation — Docker**

- Docker permet de conditionner le backend et le frontend dans des conteneurs distincts.
- Docker Compose orchestre les deux services et assure leur communication au sein d'un réseau dédié.
- La base de données DuckDB est initialisée au démarrage du conteneur backend à partir des jeux de données CSV préparés.

Cette architecture permet de séparer les responsabilités applicatives et de faciliter le déploiement ainsi que la reproductibilité de l'environnement d'exécution.

# 🛠️ Environnement technique

| Domaine | Technologies |
|---|---|
| Programmation | Python |
| Sources de données | API TMDB, Kaggle |
| Traitement des données | Pandas, NumPy |
| Base de données | DuckDB, SQL |
| Apprentissage automatique | Scikit-learn, TruncatedSVD |
| Backend | FastAPI, API REST, Pydantic |
| Frontend | Streamlit |
| Visualisation des données | Altair |
| Conteneurisation | Docker, Docker Compose |
| Journalisation | Loguru |

## 🎯 Compétences développées

Ce projet m'a permis de mettre en pratique différentes compétences liées à la conception et au développement d'une application orientée données :

- Concevoir un processus d'ingestion et de traitement de données issues de sources hétérogènes.
- Structurer et interroger une base de données relationnelle à des fins d'exploitation analytique.
- Implémenter des techniques de factorisation matricielle appliquées aux systèmes de recommandation.
- Développer et exposer des fonctionnalités de traitement et de Machine Learning à travers une API REST.
- Concevoir une architecture applicative modulaire séparant les composants frontend et backend.
- Développer des tableaux de bord interactifs pour l'exploration et la visualisation des données.
- Conteneuriser et orchestrer plusieurs services applicatifs avec Docker Compose.

######## **Axes principaux :** Data Engineering · Gestion de bases de données · Machine Learning · Développement Backend · Visualisation des données · Architecture applicative
---
 
## Structure du Projet
```
├── backend
|   ├── __init__.py
│   ├── app.py
│   ├── database.py
│   ├── recup_films.py
│   ├── recup_genre.py
│   ├── requirements.txt
│   ├── routes.py
│   └── schema.py
├── data
│   ├── movies.csv
│   ├── movies.db
│   └── ratings.csv
├── frontend
│   ├── dashboard.py
│   └── requirements.txt
|── .gitignore
├── docker-compose.yml
├── Dockerfile.backend
├── Dockerfile.frontend
└── README.md
```
---

## Lancer le Projet


## Installation

Assurez-vous d’avoir Docker et Docker Compose installés sur votre machine.

```bash
# Cloner le dépôt
git clone https://github.com/SraaaaS/Projet-Homeflix.git
cd Projet-Homeflix

# Lancer les services
docker-compose up --build
```

L'application frontend est alors disponible à l'adresse :  
http://localhost:8501

Pour l'API backend se rendre sur :  
http://localhost:8000/docs


## Navigation Dans l'Application

Outre la page d'acceuil, la barre latérale permet de choisir parmi plusieurs sections :

1. **Distribution Des Notes Moyennes**  

    L'histogramme de la distribution globale des notes moyennes données aux films par les utilisateurs de TMDB.  

    ![homeflix1](images/homeflix1.png)
   

3. **Evolution De La Fréquence Annuel Des Films** 

    L'histogramme de la frequence des films sortis selon l'année considérée.  

    ![Homeflix2](images/homeflix2.png) 
   

4. **Fréquence Des Films Par Genre**  

    L'histogramme de la répartition des films selon les genres cinématographiques considérés.  

    ![Homeflix3](images/homeflix3.png) 
   

6. **Activité D’un Utilisateur**  
  
    Entrez un id utilisateur : c'est un nombre entre 1 et 1000. En cliquant sur "Obtenir les activités de l'utilisateur" s'affichent:
   - le graphe de la répartion des notes moynnes attribuées par cet utilisateur,
   - le nombre total de notes qu'il a attribué ainsi que
   - la moyenne de ces attributions de notes.  

   ![Homeflix4](images/homeflix4.png) 
     

7. **Statistiques Par Genre Et Année**  

    Entrez un genre (par exemple Action, Drama, Thriller, Comedy mais le nom de genre doit etre en anglais) et une année (entre 1933 et 2026). Vous obtenez ainsi les meilleurs films pour le genre et l'année choisis mais également la distribution des genres cinématographiques pour l'année demandée.  

    L'API est ici:
        `GET http://backend:8000/statistics/{genre}/{year}`  

    ![Homeflix5](images/homeflix5.png)  

   
8. **Outils De Recommandations Personnalisées**

    Entrez un ID utilisateur et recevez la liste personnalisée des recommandations de films obtenue par filtrage collaboratif et modèle SVD. Sur cette liste de recommandations figure egalement la prediction des notes que l'utilisateur attribuerait à chacun des films qui lui sont recommandés.  
    
    On utilise ici l'API :
        `POST HTTP://backend:8000/recommandation/{user_id}`

    Dû à la combinaison des fichiers de ratings et de movies, les id d'utilisateurs possibles sont plus restreints.  
      
    Voici une liste non exhaustive d'id valides à tester : `6, 47, 73, 343, 542, 971, 999`.  

    ![Homeflix6](images/homeflix6.png) 
   


10. **A Propos Du Projet Homeflix**

    Cette partie fournit le détail de l'ensemble des consignes, exigences et attendus requis par l'enseignant pour ce projet de fin d'année de Master.

---
## 👩‍💼Auteurs👨‍💼

Sraaaas :  
https://github.com/SraaaaS

lucawsss :  
https://github.com/lucaswsss
