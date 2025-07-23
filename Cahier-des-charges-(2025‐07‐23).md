_Note : ce document sert de base de travail pour le développement du projet, et est susceptible d'évoluer._

## Introduction

L'objectif de ce projet est de développer une application de visualisation de données géographiques longitudinales qui permet aux utilisateur-trice-s d'explorer et d'analyser des données d'enquêtes à travers le temps et l'espace. L'application doit offrir une interface intuitive et interactive pour visualiser les données, et une interface pour permettre l'ajout de nouvelles enquêtes, contenant de nouvelles questions et réponses.

Cette plateforme doit pouvoir accueillir un format de données en trois points, {lieu géographique, année, variable}. Les variables doivent pouvoir être comparées pour un même lieu au travers des années, et pour une même année au travers de différents lieux.

Deux enjeux importants apparaissent :
- La possibilité de pouvoir lier des questions ("variables") au fil des années, avec notamment des questions qui changent d'intitulé, de liste de réponses, ... mais qui conservent un lien de comparaison au fil des années.
- L'évolution de la frontières entre les communes, districts, cercles, ... au fil des années.

La priorité doit être mise sur la visualisation interactive des données géographiques, avec une expérience utilisateur fluide et intuitive. Par la suite, des extensions pour la comparaison et l'exploration des données, et l'analyse longitudinale des données d'enquête, pourra être envisagé.

Une attention particulière devra être apportée à la documentation, à la fois du code, du fonctionnement de l'application, et du traitement des données.

## Fonctionnalités principales

Les listes suivantes sont données à titre indicatif, la forge logicielle fait foi.

### _Must have_

- **Carte interactive** : Affichage des données géographiques sur une carte interactive avec des options de zoom et de déplacement.
    - La carte doit fonctionner à la fois avec une souris et avec un écran tactile.
- **Choix de la granularité du lieu** : Possibilité de sélectionner la granularité et de grouper des réponses (par commune/ville, par agglomération, par district, ...) :
    - [Commune](https://fr.wikipedia.org/wiki/Commune_(Suisse)) : Granularité la plus basse pour l'enquête.
    - [Ville](https://fr.wikipedia.org/wiki/Liste_des_villes_de_Suisse) : Commune avec 14'000+ "habitant-e-s".
    - [Agglomération](https://fr.wikipedia.org/wiki/Liste_des_agglom%C3%A9rations_de_Suisse) : Groupement de communes.
    - [Cercle](https://fr.wikipedia.org/wiki/Cercle_(Suisse)) : Subdivision administrative entre la commune et le district.
    - [District](https://fr.wikipedia.org/wiki/District_(Suisse)) : Subdivision territoriale entre la commune et le canton.
    - [Canton](https://fr.wikipedia.org/wiki/Canton_(Suisse)) : Granularité la plus haute pour l'enquête.
- **Comparaison des réponses en fonction des lieux** : Fonctionnalité pour comparer les réponses, pour une question, pour une année spécifique, au travers de différents lieux.
- **Comparaison des réponses en fonctoin des années** : Fonctionnalité pour comparer les réponses, pour une question, pour un ou des lieu(x) spécifique(s), au travers de différentes années.
- **Statistiques par question** : Affichage des statistiques pour chaque question basée sur ses options/valeurs.
- **Importation des données** : Fonctionnalité pour importer des données d'enquête à partir de fichiers CSV ou XLSX, et les téléverser dans la base de données.
- **Traitement des données** : Outils pour nettoyer et préparer les données pour la visualisation.
- **Interface de connexion** : Login et gestion de compte.
- **Interface d'enquête** : Interface dédiée pour la création et la gestion des enquêtes.

### _Nice to have_

- **Couches géographiques** : Possibilité d'ajouter et de supprimer des couches géographiques (par exemple, limites administratives, points d'intérêt).
- **Animation temporelle** : Visualisation des changements des données à travers le temps _via_ des animations.
- **Visualisation 3D** : Option pour visualiser les données en trois dimensions.
- **Catégorisation des questions** : Possibilité de catégoriser les questions.
- **Exploration temporelle** : Outils pour explorer les tendances et les changements dans les données au fil du temps.
- **Traduction des données** : Support pour la traduction des questions et des réponses dans les langues nationales et l'anglais.
- **Workflow d'enquête** : Outils pour gérer le workflow des enquêtes, de la création à l'analyse des résultats.
- **Granularité des résultats** : Possibiliter de donner un accès à des résultats en fonction d'un niveau d'accréditation.
- **Configuration avancée** : Interface pour configurer les paramètres avancés de l'application.
- **Mode sombre/clair** : Option pour basculer entre un mode sombre et un mode clair.

## Exigences techniques

### Technologies

- **Frontend** : Utilisation de frameworks modernes comme React ou Vue.js pour le développement de l'interface utilisateur.
- **Backend** : Utilisation de Flask et FastAPI pour le développement du backend.
- **Base de données** : Utilisation de MariaDB ou MySQL pour la gestion des données.
- **Visualisation** : Utilisation de bibliothèques comme Dash Plotly, Leaflet, Mapbox, ou D3.js pour la visualisation des données géographiques.

### Sécurité

- **Authentification et autorisation** : Mise en place de mécanismes d'authentification et d'autorisation pour sécuriser l'accès à l'application, particulièrement à l'interface pour modifier les données.
- **Protection des données** : Mesures pour protéger les données personnelles sensibles et assurer la confidentialité des utilisateur-trice-s.

## Planning et livrables

### Phases du projet

- **Phase 1 : Conception** : (Re)Définition des exigences, conception de l'architecture et des interfaces utilisateur.
- **Phase 2 : Développement** : Refactoring et développement des fonctionnalités principales et des interfaces utilisateur.
- **Phase 3 : Tests** : Tests unitaires, tests d'intégration et tests utilisateur.
- **Phase 4 : Déploiement** : Déploiement de l'application et formation des utilisateurs.
- **Phase 5 : Maintenance** : Maintenance continue et mise à jour de l'application.

### Livrables

- **Documentation du design** : Document détaillant l'architecture et les interfaces de l'application.
- **Code source** : Code source de l'application, y compris les scripts de traitement des données et les interfaces utilisateur.
- **Documentation complète** : Guides et tutoriels à la fois pour le développement pour les utilisateurs finaux.
- **Rapport de tests** : Rapport détaillant les résultats des tests et les correctifs apportés.
