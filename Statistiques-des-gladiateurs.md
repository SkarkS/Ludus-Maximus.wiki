# Compétences

Chaque [gladiateur](https://github.com/SkarkS/Ludus-Maximus/wiki/Gladiateur) possède une liste de 4 compétences, chacune est valorisée de 0 à 100.

Le joueur peut directement modifier les compétences d'un gladiateur au travers de divers [entraînements](https://github.com/SkarkS/Ludus-Maximus/wiki/Ludus#entra%C3%AEnement-).

Ces 4 compétences fonctionnent par couple:
- Force et Vitesse
- Volonté et Obéissance

Les points sont répartis de telle sorte que la somme des deux compétences du couple ne peux pas dépasser 150.

Les compétences permettent d'accéder à certains [talents](https://github.com/SkarkS/Ludus-Maximus/wiki/Talents).

## Force 💪 

La compétence de Force dicte le nombre de dégâts infligés et absorbés par le gladiateur selon les formules suivantes:
- Dégâts infligés = FRC * 1,25
- Dégâts absorbés (%) = FRC / 2 

| Force  | Dégâts infligés | Dégâts absorbés |
| ------------- | ------------- | ------------- |
| 0  | 1  | 0%  |
| 25  | 31  | 13%  |
| 50 | 63  | 25%  |
| 75  | 94  | 38%  |
| 100  | 125  | 50%  |

## Vitesse 🏃‍♂️

La compétence de frappe décide quel gladiateur frappe en premier. Elle décide aussi du taux d'esquive et du ????? nombre d'actions par tour. ?????

## Volonté 🧠

La compétence de Volonté influe sur le taux de chance des actions prodigieuses (Coups critiques, survie à un coup mortel, etc...). Elle impacte aussi le temps de guérison et de récupération entre les combats.

La chance d'action prodigieuse (%) est calculée selon cette formule:
- VNT * 0,20

| Volonté  | Chance de prodige |
| ------------- | ------------- |
| 0  | 0%  |
| 25  | 5%  |
| 50 | 10%  |
| 75  | 15%  |
| 100  | 20%  |

## Obéissance 📏 

Un combattant à des chances de refuser d'obéir à un ordre durant le combat, plus la compétence d'obéissance est haute moins cela à de probabilité d'arriver.

| Obéissance  | Chance de désobéissance |
| ------------- | ------------- |
| 0  | 100%  |
| 25  | 75%  |
| 50 | 50%  |
| 75  | 25%  |
| 100  | 0%  |

Un bon taux d’obéissance général permet aussi d'éviter des émeutes au Ludus.

# Attributs

En plus des 4 compétences, un gladiateur possède d'autres statistiques appelées attributs.

## Resilience

Représente le pourcentage de dégâts absorbés par le joueur.

Elle est calculée grâce à la compétence de Force et à un taux fixe de classe.

## Esquive

Représente le pourcentage de chances d'esquiver une attaque ennemie.

Elle est calculée grâce à la compétence de Vitesse et à un taux fixe de classe.

## Précision

Généralement à 100%, elle peut être diminuées plus ou moins définitivement par divers altérations de [statuts](https://github.com/SkarkS/Ludus-Maximus/wiki/Statuts).

## Endurance

Chaque combattant commence le combat avec 100% de son endurance, chaque action coûte de l'endurance (ex: l'attaque de base coûte 25/35).

Il est possible de récupérer de l'endurance a chaque tour.

Mettre un gladiateur en position défensive lui permet de récupérer une portion d'Endurance beaucoup plus significative.

Si l'endurance d'un combattant tombe à 0%, il sera [épuisé](https://github.com/SkarkS/Ludus-Maximus/wiki/Statuts#statuts-en-combat-seulement).

# Evolution des compétences 📊 

Les compétences baissent toutes au fil du temps.

Il est possible d'entraîner un [gladiateur](https://github.com/SkarkS/Ludus-Maximus/wiki/Gladiateur) à certaines compétences.

## Moyens de freiner la baisse de compétence

Il est possible de freiner la baisse des compétences en affectant le gladiateur a un meilleur [logement](https://github.com/SkarkS/Ludus-Maximus/wiki/Ludus#Chambres).