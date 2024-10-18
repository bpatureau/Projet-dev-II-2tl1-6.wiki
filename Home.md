# Cahier des charges

## 1. **Contexte et Objectifs**
M. Antoine Stationneur, propriétaire d’un parking à Stationville, a besoin d’un système de gestion qui fonctionne localement sur un seul ordinateur. Ce système doit gérer les places de parking, les entrées/sorties, les paiements, et offrir des statistiques. L’accent est mis sur la simplicité d'utilisation et l'automatisation partielle, le tout sans connexion internet ni matériel supplémentaire.

## 2. **Partie prenante au projet**
L'équipe de développement 2TL1-6 réalisera ce projet pour Mr. Antoine Stationneur.

## 3. **Objectif du projet**##
Le but du projet est d'alléger le travail lié à la gestion du parking de Mr Stationneur via une approche technologique.

## 4. **Profil d'utilisateur**
L'utilisateur principal de l'application sera Mr Stationneur lui-même.

## 5. **Fonctionnalités Principales**
- **Gestion des places** : Suivi en temps réel des places libres et réservations manuelles.
- **Suivi des entrées et sorties** : Enregistrement manuel des véhicules, avec suivi des plaques d’immatriculation.
- **Gestion des paiements** : Calcul automatique des tarifs selon la durée de stationnement, gestion manuelle des paiements (espèces ou cartes via un terminal externe), et réduction pour abonnés.
- **Sécurité** : Journal d’activité pour surveiller les événements et gérer les abonnés.
- **Rapports et Statistiques** : Génération de rapports sur l’occupation et les finances, avec des graphiques pour les heures de pointe.
- **Entrée manuelle des données** : En cas de panne, une option pour entrer à la main les données du parking.

## 6. **Exigence non-fonctionnelles**##
- **Emphase sur la simplicité**: L'utilisateur principal ayant des compétences rudimentaires avec la technologie, l'interface devra aller à l'essentiel rapidement. Le design doit être sobre également.

## 7. **Contraintes Techniques**
Le système doit être entièrement hors-ligne, fonctionnant sur un seul ordinateur, avec des sauvegardes possibles sur des supports externes. L’interface devra être simple avec des codes couleur pour la gestion visuelle, et les mises à jour du logiciel se feront manuellement.

## 8. **Budget**
Le budget est estimé entre **15 000€ et 20 000€**, couvrant le développement, la formation et une maintenance initiale.

## 9. **Délais et Maintenance**
Le développement et les tests devraient durer environ 4 à 5 mois, suivis de 6 mois de maintenance initiale. Un support technique pourra être prolongé par la suite si nécessaire.

## 10. **Produit Minimum Viable (MVP) en 2 Semaines**

#### **Objectif :**
Ce MVP en 2 semaines vise à fournir un système ultra-basiques de gestion des places et des paiements pour lancer ParkEase rapidement, avec un suivi manuel simplifié des places et des transactions. Ce prototype sera centré sur les opérations de base et pourra être amélioré avec des fonctionnalités additionnelles à l’avenir.

#### **Fonctionnalités Essentielles pour le MVP :**

1. **Suivi de l'occupation des places** :
   - **Affichage manuel des places disponibles et occupées** : Tableau simple pour noter le nombre total de places et leur statut (libre ou occupé).
   - **Mise à jour rapide de l'occupation** : Permet d’enregistrer manuellement les entrées et sorties pour voir en temps réel les places restantes.

2. **Suivi des Entrées et Sorties** :
   - **Enregistrement basique des entrées et sorties** : Interface pour saisir la plaque d’immatriculation de chaque véhicule à l’entrée et à la sortie.
   - **Historique minimal** : Liste des véhicules présents actuellement, sans archivage avancé (système effaçant les entrées après sortie).

3. **Gestion des Paiements** :
   - **Calcul manuel du tarif de stationnement** : Interface simplifiée pour calculer les frais de stationnement en fonction de la durée (utilisateur entrant les heures d’arrivée et de départ).
   - **Enregistrement manuel des paiements** : Simple case à cocher une fois le paiement reçu, sans interface de caisse ni rapport financier complexe.

4. **Rapport journalier basique** :
   - **Récapitulatif simple** : À la fin de la journée, affichage du nombre de véhicules ayant utilisé le parking et le total des paiements reçus.
  
#### **Contraintes Techniques pour le MVP en 2 semaines** :

- **Système hors-ligne** : Comme pour la version complète, le MVP fonctionnera sur un seul ordinateur, avec des sauvegardes manuelles si nécessaire.
- **Interface minimaliste** : Le tableau de bord se limitera aux actions d’enregistrement des places, des véhicules, et des paiements, avec des boutons et des champs pour une saisie rapide.
- **Pas de sauvegarde avancée** : Le système conservera les données uniquement pour la journée en cours et ne gérera pas d’archivage historique pour le moment.



#### **Délais et Étapes** :

1. **Conception et Développement** : 10 jours (répartis sur 2 semaines).
2. **Test rapide et ajustements** : 2 jours.

## Lien des discussion avec le client :
https://chatgpt.com/share/67125fcd-6820-8009-9784-9e843d15b102
---