# Function dans le fichier [main.py](https://github.com/bpatureau/Projet-dev-II-2tl1-6/blob/master/main.py)

## Function manage_vehicles(vehicles, owners, parking)

```python
def manage_vehicles(vehicles, owners, parking):
    """
    Gère les opérations de création, suppression et affichage d'informations sur les véhicules.

    PRE :
        - `vehicles` : ensemble (set) contenant les véhicules existants.
        - `owners` : ensemble (set) contenant les propriétaires des véhicules.
        - `parking` :  objet représentant le parking.

    POST :
        - En cas de création :
            - Un nouveau véhicule est ajouté à l'ensemble `vehicles`.
            - Si le véhicule est abonné, il est également ajouté à `parking.prime_vehicles`.
        - En cas de suppression :
            - Le véhicule est supprimé de l'ensemble `vehicles`.
            - Si le véhicule était abonné et se trouvait dans le parking, il est également supprimé de `parking.prime_vehicles`.
        - En cas d'affichage :
            - Les informations de tous les véhicules sont affichées à l'écran.

    """
```

# Méthode dans le fichier [parking.py](https://github.com/bpatureau/Projet-dev-II-2tl1-6/blob/master/parking.py)

## Méthode de la classe Parking "remove_prime_vehicle(self, vehicle)"

```Python
def remove_prime_vehicle(self, vehicle):
    """
    Supprime un véhicule abonné de la liste des abonnés.

    PRE :
        - `vehicle` : objet de type Vehicle et est un véhicule abonné.

    POST :
        - Retire le véhicule de l'ensemble `prime_vehicles` du parking si l'utilisateur confirme.
        - Affiche un message indiquant le résultat de l'opération.
        - Retourne une valeur booléenne
    """
```

# Méthode dans le fichier [vehicle.py](https://github.com/bpatureau/Projet-dev-II-2tl1-6/blob/master/vehicle.py)

## Méthode de la classe Vehicle "become_subscribed(self, sub_time, parking)"

```Python
def become_subscribed(self, sub_time: int, parking: object):
    """
    Souscrit un véhicule à un abonnement.

    PRE :
        - `sub_time` : entier représentant la durée de l'abonnement en mois
        - `parking` : objet de type Parking

    POST :
        - Met à jour l'état d'abonnement du véhicule.
        - Calcule et enregistre la date de fin de l'abonnement.
        - Attribue une place de parking premium au véhicule si disponible.
        - Modifie l'état de la place réservée dans le parking.
    """
```

# Méthodes dans le fichier [gui.py](https://github.com/bpatureau/Projet-dev-II-2tl1-6/blob/master/gui.py)

Comme nous n'avons pas assez de méthodes ou de fonctions dans le UML, j'ai utilisé des méthodes d'une autre classe qui sert à créer l'interface.

## Méthode de la classe gui "def _sort_by_column(self, tv, col, reverse)"

```Python
def _sort_by_column(self, tv, col, reverse):
    """
    Trie les éléments du Treeview par rapport à une colonne donnée.

    PRE :
        - tv : est initialisé et contient des données
        - col : existe dans le Treeview
        - reverse : valeur booléenne

    POST :
        - Les éléments du Treeview sont triés par rapport à la colonne spécifiée.
        - Le sens du tri est inversé à chaque clic sur l'en-tête de colonne.
    """
```

## Méthode de la classe gui "def search_subscriber(self)"

```Python
def search_subscriber(self):
    """
    Recherche un abonné dans le Treeview "subsciber_tree" en fonction de sa plaque d'immatriculation.

    PRE :
        - search_term : n'est pas vide.
        - subscriber_tree : est correctement initialisé et contient des données.

    POST :
        - Si l'abonné est trouvé, il est sélectionné et mis en évidence dans le Treeview "subscriber_tree".
        - Si l'abonné n'est pas trouvé, un message d'erreur est affiché.
    """
```

