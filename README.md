# LOUSCOOT : gestion d'un parc de scooters en location

Application de bureau en Java (Swing) pour gérer la location d'un parc de scooters : identification du client, choix des dates, liste des scooters disponibles, enregistrement de la location et du retour. L'architecture suit le modèle MVC.

## Fonctionnalités

Le menu principal propose six actions :

| Bouton | Rôle |
| --- | --- |
| Louer un scooter | Parcours de location (voir ci-dessous) |
| Retourner un scooter | Enregistre le retour d'une location et met à jour le kilométrage du scooter |
| Afficher un scooter | Choix d'un scooter dans une liste, puis affichage de son identifiant, son modèle, sa marque, son kilométrage et son état |
| Afficher l'état du parc | Tableau de tous les scooters : identifiant, modèle, marque, kilométrage, état |
| Saisie du parc | Fenêtre récapitulative : nom et adresse du parc, nombre de scooters, disponibles, en location, kilométrage moyen |
| Quitter | Ferme l'application |

### Parcours de location

1. L'application demande si la personne est déjà cliente.
2. **Client existant :** saisie de son identifiant. **Nouveau client :** saisie du nom, du prénom, du téléphone et de ses permis (identifiant et type). Un identifiant `C<n>` lui est attribué.
3. Saisie de la date de début et de la date de fin, au format `aaaa-mm-jj`.
4. L'application affiche les scooters disponibles sur la période.
5. Le choix d'un scooter enregistre la location.

### Règles de gestion

- La date de début doit précéder la date de fin et ne doit pas être passée.
- Un scooter n'est proposé que s'il n'a aucune location non rendue qui chevauche la période demandée.
- Si le modèle d'un scooter exige un type de permis, seuls les clients qui possèdent ce permis peuvent le louer.
- Un retour est accepté si une location non rendue correspond à l'identifiant du client, à celui du scooter et aux deux dates, et si le kilométrage saisi est positif ou nul.
- L'état « En location » d'un scooter se calcule avec la date du jour : location non rendue dont la période contient aujourd'hui.

## Lancer l'application

Il faut un JDK (testé avec le JDK 21). Depuis la racine du dépôt (Linux ou macOS) :

```bash
javac -encoding UTF-8 -d out Application.java Model/*.java vue/*.java Contrôleurs/*.java
java -cp out Application
```

Sous Windows, le plus simple est d'ouvrir le dossier dans un IDE Java (Eclipse, IntelliJ, VS Code) et de lancer la classe `Application`.

## Données de démonstration

Le parc est créé dans `Application.java` : le parc « Parc des fenecs », 5 marques (Yamaha, Honda, BMW Motorrad, Peugeot, Piaggio), 5 modèles et 10 scooters (S001 à S0010).

Un client de démonstration, d'identifiant `C0`, possède les permis A, B et A1. Pour tester une location, répondre « oui » à la question d'identification et saisir `C0`. Le premier nouveau client créé pendant l'exécution reçoit l'identifiant `C1`.

## Structure du dépôt

```
Application.java    point d'entrée et données de démonstration
Model/              Parc, Scooter, Modele, Marque, Client, Permis, Location, Retour
vue/                fenêtres Swing (une classe par écran)
Contrôleurs/        un contrôleur par écran
```

## Limites connues

- Les données sont en mémoire : tout ce qui est créé pendant l'exécution (clients, locations, retours) disparaît à la fermeture.
- Le parc de démonstration est écrit en dur dans `Application.java`.
- Pas de tests automatisés.
