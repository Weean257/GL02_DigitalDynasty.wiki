# Introduction
## Contexte et Objectifs
L'Université Centrale de la République de Sealand (SRU) a initié le projet DigitalDynastie dans le but de moderniser et d'optimiser la gestion de ses locaux et l'organisation de ses usagers, notamment enseignants et étudiants. Ce système vise à simplifier le suivi de l'occupation des salles de cours en fournissant un outil informatique innovant et pratique.

## Spécificités du Projet
DigitalDynastie se présente sous la forme d'un utilitaire en ligne de commande. Il permet aux utilisateurs de consulter les salles associées à un cours spécifique, de connaître les capacités maximales des salles et de visualiser les disponibilités des salles pour le travail en groupe ou pour des créneaux spécifiques. Un aspect clé du projet est la génération d'un fichier iCalendar pour une intégration facile aux logiciels d'agenda personnels, facilitant ainsi la planification pour les enseignants et les étudiants.

## Contribution à la Gestion des Locaux
Outre ses fonctionnalités pédagogiques, DigitalDynastie aide l'administration de l'université à effectuer un suivi efficace de l'utilisation des salles, offrant une vue d'ensemble sur le taux d'occupation et permettant une meilleure planification des ressources. Cette initiative s'inscrit dans une démarche d'amélioration continue des services offerts par l'Université Centrale de la République de Sealand.

# Fonctionnalités Clés

## Gestion des cours et des salles

* commande "calendar" -> fonction getParsedCourses(): Récupère les informations des cours depuis un fichier de données.
* commande "salles" -> fonction getSalles(cours): Trouve les salles associées à un cours spécifique.
* commande "capacite" -> getCapacite(salle): Détermine la capacité maximale d'une salle donnée.
* commande "FreeRoom" -> getRoom(creneau): Renvoie la liste des salles inoccupées à un créneau
* commande "FreeHour " -> getHour(Salle): Renvoie la liste des Créneaux disponibles d’une salle
* commande "quality " -> getPersedCourses(): Vérifie la qualité des données
* commande room-occupency -> getPersedCourses(): Vérifie le taux d’occupation

## Gestion du Calendrier
Fonctions pour ajouter, supprimer et modifier des événements dans un calendrier.

## Détection des Chevauchements
checkOverlap(event1, event2): Vérifie s'il y a un chevauchement entre deux événements.

## Interface en Ligne de Commande
caporalCli.js fournit une interface en ligne de commande pour interagir avec le système.

## Fonctions de Parsing et de Log
Parsing de données de cours et logging des activités pour le dépannage et le suivi.

# Utilisation

### Planification de Cours
Utilisez getParsedCourses pour récupérer les données des cours, puis getSalles pour trouver les salles disponibles.

### Gestion du Calendrier
Ajoutez, supprimez, ou modifiez des événements dans le calendrier en utilisant les fonctions appropriées.

### Détection de Conflits
Avant de planifier des événements, utilisez checkOverlap pour éviter les chevauchements.

### Interface en Ligne de Commande
Accédez aux fonctionnalités via la ligne de commande pour une gestion rapide et efficace.

# Conclusion

En somme, DigitalDynastie représente un pas en avant significatif pour l'Université Centrale de la République de Sealand dans sa quête d'efficacité et d'innovation. Ce système améliore non seulement la gestion quotidienne des locaux, mais il enrichit également l'expérience éducative des enseignants et des étudiants. En intégrant les technologies modernes avec les besoins spécifiques de l'université, DigitalDynastie se pose comme une solution pérenne, évolutive, et adaptée aux défis actuels de l'éducation. Sa mise en œuvre réussie témoigne de la volonté de l'Université de rester à la pointe de la technologie tout en améliorant continuellement ses services et son environnement pédagogique.
