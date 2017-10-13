# Compétences

Chaque [gladiateur](https://github.com/SkarkS/Ludus-Maximus/wiki/Gladiateur) possède une liste de 5 compétences, chacune est valorisée de 0 à 100.
4 des 5 compétences fonctionnent par couple:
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

La compétence de frappe décide quel gladiateur frappe en premier. Elle décide aussi du taux d'esquive et du ?? nombre d'actions par tour. ??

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

Chance d'obéir a un ordre/Discipline

# Evolution des compétences 📊 

Les compétences baissent toutes au fil du temps.

Il est possible d'entraîner un [gladiateur](https://github.com/SkarkS/Ludus-Maximus/wiki/Gladiateur) à certaines compétences.

## Moyens de freiner la baisse de compétence

Il est possible de freiner la baisse des compétences en affectant le gladiateur a un meilleur [logement](https://github.com/SkarkS/Ludus-Maximus/wiki/Ludus#Chambres)