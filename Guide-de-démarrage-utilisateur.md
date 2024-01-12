# Introduction
DigitalDynastie est un système de gestion de salles et de cours pour les établissements éducatifs. Il permet de planifier des cours, trouver des salles disponibles, et gérer les chevauchements de cours.

# Fonctionnalités Clés
## 1.	Gestion des Cours et Salles

•	getParsedCourses(): Récupère les informations des cours depuis un fichier de données.

•	getSalles(cours): Trouve les salles associées à un cours spécifique.

•	getCapacite(salle, logger): Détermine la capacité maximale d'une salle donnée.

## 2.	Gestion du Calendrier
•	Fonctions pour ajouter, supprimer et modifier des événements dans un calendrier.

## 3.	Détection des Chevauchements
•	checkOverlap(event1, event2): Vérifie s'il y a un chevauchement entre deux événements.

## 4.	Interface en Ligne de Commande
•	caporalCli.js fournit une interface en ligne de commande pour interagir avec le système.

## 5.	Fonctions de Parsing et de Log
•	Parsing de données de cours et logging des activités pour le dépannage et le suivi.

# Utilisation
•	Planification de Cours: Utilisez getParsedCourses pour récupérer les données des cours, puis getSalles pour trouver les salles disponibles.
•	Gestion du Calendrier: Ajoutez, supprimez, ou modifiez des événements dans le calendrier en utilisant les fonctions appropriées.
•	Détection de Conflits: Avant de planifier des événements, utilisez checkOverlap pour éviter les chevauchements.
•	Interface en Ligne de Commande: Accédez aux fonctionnalités via la ligne de commande pour une gestion rapide et efficace.

Conclusion
DigitalDynastie offre une solution intégrée pour la gestion des cours et des salles dans les établissements éducatifs, en simplifiant la planification et la coordination des ressources et des horaires.

