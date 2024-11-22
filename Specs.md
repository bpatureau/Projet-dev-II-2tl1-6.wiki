# Voici les specs pour les 5 fonctions ou méthodes

## Fonctions du fichier [main.py](https://github.com/bpatureau/Projet-dev-II-2tl1-6/blob/master/main.py)

### init

```py
def init():
    """
    initialise les variables du programme
    post:
        :return parking: l'objet Parking
        :return vehicles: un set avec tout les objets Vehicle
        :return owners: un set avec tout les objets Owner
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
    fait un reset du parking (utile lorsqu'on implémante des nouveautées et qu'on a besoin de mettre l'objet parking à jours)
    pre:
        nbr_spot: Entier positif non-nul, nombres de places de parking
        price: Réel positif non-nulLe, tarif à l'heure
        nbr_floor: Entier positif non-nul, nombres d'étages (rez-de-chaussé compris)
    post:
        sauvegarde le nouvelle objet parking dans le fichier data.pickle
        :return: le nouvelle objet parking
    """
    try:
        nbr_spot = int(input("Nombres de places de parking : "))
        price = float(input("tarif : "))
        nbr_floor = int(input("Nombres d'étages (rez-de-chaussé compris) : "))
    except TypeError:
        print("Veuillez entrer des nombres entiers")
    else:
        new_parking = Parking(nbr_spot, price, nbr_floor)
        new_parking.print_parking()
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
            si le véhicule est déjà dans le parking, affiche l'erreur et return None
        """
        if vehicle in self.vehicles:
            print("le véhicule est déjà dans le parking")
            return None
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
        now = datetime.now()
        self.vehicles.remove(vehicle)
        if vehicle.still_subscribed():
            return print(f"Le véhicule immatriculé {vehicle.licence_plate} est sorti le {now.strftime('%d/%m/%Y')} à {now.strftime('%H:%M')}. Ce véhicule est abonné et ne paye donc pas le tarif")
        self.nbr_parking_spot_free += 1
        prix = self.calc_price(now - vehicle.start_time)
        print(
            f"Le véhicule immatriculé {vehicle.licence_plate} est sorti à {now} et est resté pendant {now - vehicle.start_time} pour un montant total de {prix}€, il reste {self.nbr_parking_spot_free} place dans le parking")
```