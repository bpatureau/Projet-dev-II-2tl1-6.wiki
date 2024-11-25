# Cahier des charges

## 1. **Contexte et Objectifs**
M. Antoine Stationneur, propriétaire d’un parking à Stationville, a besoin d’un système de gestion qui fonctionne localement sur un seul ordinateur. Ce système doit gérer les places de parking, les entrées/sorties, les paiements, et offrir des statistiques. L’accent est mis sur la simplicité d'utilisation et l'automatisation partielle, le tout sans connexion internet ni matériel supplémentaire.

## 2. **Partie prenante au projet**
L'équipe de développement 2TL1-6 réalisera ce projet pour Mr. Antoine Stationneur.

## 3. **Objectif du projet**
Le but du projet est d'alléger le travail lié à la gestion du parking de Mr Stationneur via une approche technologique.

## 4. **Profil d'utilisateur**
L'utilisateur principal de l'application sera Mr Stationneur lui-même.

## 5. **Fonctionnalités Principales**
### Gestion des places :
- Le rez-de-chaussée sera composé de 30 places de parking pour les motos et de 20 places de parking pour les voitures. Les étages 1 à 4 se composent de 50 places de parking pour voitures par étage.
- Chaque place de parking est définie par une couleur afin de mieux les distinguer. 
  * Les voitures :
    * libre : vert
    * occupées : rouge
    * réservé aux abonnés : bleu
  * motos :
    * libre : vert foncé
    * occupé : rouge foncé
    * réservé aux abonnés : bleu foncé
- Une place est attribuée à une voiture en cliquant sur une place libre et en saisissant le numéro d'immatriculation de la voiture/moto.
- Alertes lorsque le parking est presque plein.
- Affichage à l'écran : Parkings occupés / Parkings total

### Gestion des entrées et sorties :
- Enregistrement manuel des entrées et sorties des véhicules via les plaques d'immatriculation.
- Lorsqu'un véhicule arrive, le travailleur doit chercher une place de parking libre (verte), la sélectionner et inscrire le numéro d'immatriculation du client.
- Dès qu'un véhicule sort, il est possible de trouver et de sélectionner la place de parking occupée (rouge) à l'aide du numéro d'immatriculation. On choisit de quitter le parking.
- Calcul automatique de la durée de stationnement.

### Gestion des paiements :
- Tarif pour les motos :
  * 1,50€ / heure
  * max. 5€ / jour
- Tarif pour les voitures :
  * 2€ pour la première heure
  * 1,50€ / heure supplémentaire
    * max. 15€ / jour
- Si un client reste plusieurs jours, la formule de facturation est relancée chaque jour. Par exemple, pour une voiture : 2 jours et 5 heures = 15€ (1er jour) + 15€ (2e jour) + 2€ (1ère heure) + 4 x 1,50€ (heures restantes) = 38€.
- La somme que le client doit payer est calculée automatiquement en fonction des tarifs et de la durée de son séjour à la sortie.
- Prise en charge de différents modes de paiement (espèces, cartes, paiement en ligne).
- Édition de reçus et de factures.
- Si un abonnement expire, le client est retiré de la liste des abonnés. Le client perd ses avantages et est traité comme un client normal.

### Gestion des abonnés :
- Création et gestion de profils abonnés. Le client doit donner son nom, prénom, email, numéro de plaque et quel abonnement il souhaite avoir. La date d'expiration de l'abonnement et une place privée est calculée et enregistrée automatiquement. Suivi des abonnements et des paiements associés.
- Abo pour les motos : 
  * 50€ / mois
  * 500€ / an
- Abo pour les voitures : 
  * 90€ / mois
  * 950€ / an
- Le client a son parking privée et ne doit plus payer en sortant.
- Si un client abonné entre dans le parking avant l’expiration de son abonnement, mais sort après que son abonnement a expiré, le client doit alors payer pour la période où il n'avait plus d'abonnement.

### Gestion des incidents :
- La possibilité de mettre à jour le logiciel via une clé USB simplifie la maintenance et réduit la dépendance à une connexion internet.
- Génération automatique de rapports détaillés sur l'occupation du parking, les entrées/sorties, les paiements et les recettes.
- Si un client stationne plus de 30 jours dans son parking, une notification est faite. Celui-ci ne sert toutefois qu'à une information et doit être traité en personne.

## 6. Interface utilisateur : 
- L'interface doit être intuitive et facile à prendre en main, même pour les utilisateurs peu expérimentés en informatique.
- Affichage en temps réel du nombre de places disponibles.
- Vue d'ensemble des véhicules en cours de stationnement (plaque d'immatriculation, durée de stationnement, etc.).
- Résumé des paiements en attente et des recettes du jour.
- Visualisation graphique du plan du parking pour une localisation facile des places.
- Privilégier une interface épurée, avec des couleurs neutres et une organisation claire des éléments.

## 7. **Contraintes Techniques**
Le système doit être entièrement hors-ligne, fonctionnant sur un seul ordinateur, avec des sauvegardes possibles sur des supports externes. Les mises à jour du logiciel se feront manuellement.

## 8. **Budget**
Le budget est estimé entre **15 000€ et 20 000€**, couvrant le développement, la formation et une maintenance initiale.

## 9. **Planning**
- **08/11/2024 : Démonstration du MVP au client.**
- **13/12/2024 : Démonstration produit finale au client et mise en production.**

## 10. Produit Minimum Viable (MVP)
### Fonctionnalités clés :
- **Saisie manuelle des entrées et sorties** : 
  * Enregistrement des plaques d'immatriculation des véhicules.
  * Indication de l'heure d'entrée et de sortie.
- **Affichage en temps réel des places disponibles** : 
  * Comptage des places occupées et libres.
- **Calcul automatique de la durée de stationnement et du tarif** : 
  * Détermination de la durée de stationnement basée sur les heures d'entrée et de sortie.
  * Application d'un tarif en fonction de la durée.
### Interface utilisateur envisagée :
- **Tableau simple** : Une interface basique sous forme de tableau pourrait suffire en première approche.
- **Informations essentielles** : Chaque ligne du tableau pourrait contenir la plaque d'immatriculation, l'heure d'entrée, l'heure de sortie, la durée de stationnement et le montant à payer.
## Lien des discussions avec le client :
https://chatgpt.com/share/672c2f0f-52d0-800e-bb90-1e65fc63d9c5
https://chatgpt.com/share/6744bd3c-5488-8000-a11e-740aa88e00a2
---
