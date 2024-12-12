# Voici les specs pour les 5 fonctions ou méthodes

## Fonctions du fichier [main.py](https://github.com/bpatureau/Projet-dev-II-2tl1-6/blob/master/main.py)

### init

```py
def init():
    """
    initialise les variables du programme
    pre:
        le fichier data.pickle contenant les informations du parking, des véhicules et des clients,
        ce fichier est à utiliser avec la librairie 'pickle'
    post:
        le fichier data.pickle est maintenant vide (les données ont été placé dans la variable parking)

        :return parking: l'objet Parking contenant les places de parking, les informations sur les véhicules abonnés
                         les véhicules se trouvant dans le parking et les clients
        :return vehicles: un set avec tout les objets Vehicle se trouvant dans le parking et les véhicules abonnés
                pour les véhicules abonnés, il vérifie si l'abonnement d'un véhicule est encore valide et
                le désabonne si ce n'est plus le cas mais le garde en mémoire pendant 1 mois
                si l'abonnement est expiré depuis plus d'un mois, le véhicule est supprimé de la liste des abonnés
        :return owners: un set avec tout les propriétaires d'un véhicule abonné
    raise:
        FileNotFoundError si le nom du fichier n'est pas correct
        ou si le fichier n'existe pas

        EOFError si le fichier pickle est vide
    """
    with open("data.pickle", "rb") as datafile:
        parking = pickle.load(datafile)
    vehicles = {v for v in parking.vehicles}
    owners = set()
    for v in parking.prime_vehicles:
        if not v.still_subscribed():
            time_passed = (datetime.now() - v.subscription_end).days
            print(f"L'abonnement du véhicule immatriculé {v.licence_plate} est expiré depuis {time_passed} jour(s)")
            if time_passed > 30:
                print("Son abonnement étant expiré depuis plus d'un mois, le véhicule est donc supprimé")
                continue
            else:
                print(f"Son propriétaire est {str(v.owner)} et son adresse mail est {v.owner.email}")
        vehicles.add(v)
        owners.add(v.owner)
    return (parking, vehicles, owners)
```

### reset_parking

```py
def reset_parking():
    """
    fait un reset du parking si le fichier data.pickle est vide
    pre: /
    post:
        nbr_spot: Entier positif non-nul, nombres de places de parking
        price: Réel positif non-nulLe, tarif à l'heure
        nbr_floor: Entier positif non-nul, nombres d'étages (rez-de-chaussé compris)
        sauvegarde le nouvelle objet parking dans le fichier data.pickle
        :return: le nouvelle objet parking
    raise:
        ValueError si les données encoder ne sont pas des entiers positif
    """
    try:
        nbr_spot = int(input("Nombres de places de parking : "))
        assert nbr_spot > 0
        price = float(input("tarif : "))
        assert price > 0
        nbr_floor = int(input("Nombres d'étages (rez-de-chaussé compris) : "))
        assert nbr_floor > 0
    except ValueError:
        raise ValueError("Veuillez entrer des nombres entiers")
    except AssertionError:
        raise ValueError("Veuillez entrer des nombres positifs")
    else:
        new_parking = Parking(nbr_spot, price, nbr_floor)
        with open("data.pickle", "wb") as f:
            pickle.dump(new_parking, f, protocol=pickle.HIGHEST_PROTOCOL)
        return new_parking
```
<br/><br/>

## Méthodes de la classe Parking du fichier [parking.py](https://github.com/bpatureau/Projet-dev-II-2tl1-6/blob/master/parking.py)

### create_parking

```py
    def create_parking(self, nbr_floor: int):
        """
        Crée chaque étage du parking dans une liste
        pre:
            :param nbr_floor: prend un entier positif non-nul qui représente le nombres d'étages (rez-de-chaussé compris)
        post:
            :return une liste d'objet Floor (étage)
        """
        parking = []
        for i in range(nbr_floor):
            parking.append(Floor(i, 10, 5))
        return parking
```

### add_vehicle

```py
    def add_vehicle(self, vehicle):
        """
        Rajoute un véhicule dans le parking
        pre:
            :param vehicle: l'objet véhicule à rajouter
        post:
            affiche la plaque du véhicule, la date et l'heure de l'ajout et le nombre de places libres restantes
        raise:
            si le véhicule est déjà dans le parking, lance KeyError
        """
        if vehicle in self.vehicles:
            raise KeyError(f"Le véhicule immatriculé {vehicle.license_plate} est déjà dans le parking.")
        self.vehicles.append(vehicle)
        self.nbr_parking_spot_free -= 1
        vehicle.start_time = datetime.now()
        print(f"Le véhicule immatriculé {vehicle.licence_plate} est rentré le {vehicle.start_time.strftime('%d/%m/%Y')}"
              f" à {vehicle.start_time.strftime('%H:%M')}, il reste {self.nbr_parking_spot_free} place dans le parking")
```

### remove_vehicle

```py
    def remove_vehicle(self, vehicle):
        """
        Retire un véhicule du parking
        pre:
            :param vehicle: l'objet véhicule qui s'en va
        post:
            affiche la plaque du véhicule, la date et l'heure de la sortie du parking
            si le véhicule est abboné, le message le précise
            si le véhicule n'est pas abonné, il affiche le montant à payer
        raise:
            si le véhicule ne se trouve pas dans le parking, une erreur ValueError se produit
        """
        if vehicle not in vehicles:
            raise KeyError("Le véhicule ne se trouve pas dans le parking")
        now = datetime.now()
        self.vehicles.remove(vehicle)
        if vehicle.still_subscribed():
            return print(f"Le véhicule immatriculé {vehicle.licence_plate} est sorti le {now.strftime('%d/%m/%Y')} à {now.strftime('%H:%M')}. Ce véhicule est abonné et ne paye donc pas le tarif")
        self.nbr_parking_spot_free += 1
        prix = self.calc_price(now - vehicle.start_time)
        print(
            f"Le véhicule immatriculé {vehicle.licence_plate} est sorti à {now} et est resté pendant {now - vehicle.start_time} pour un montant total de {prix}€, il reste {self.nbr_parking_spot_free} place dans le parking")
```