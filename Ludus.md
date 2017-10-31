Le Ludus est la caserne des [gladiateurs](https://github.com/SkarkS/Ludus-Maximus/wiki/Gladiateur), c'est la base d'opérations du joueur.

# Sections

Le ludus a différentes sections dans lesquelles il est possible d'affecter les gladiateurs pour obtenir différents résultats.

## Entrainement de Force 💪

La mise en place d'un entraînement pour un gladiateur lui demandera un certain nombre de jours (fixé par le laniste), de l'argent, de la volonté et de la fatigue.

Les gains de points et le prix en argent, volonté et fatigue est proportionnel au temps d'entraînement prévu pour le gladiateur.

L'entraînement a un prix de base pour le premier jour, par exemple 120, les jours suivants coûtent moins cher car l'équipement est déjà en place pour le gladiateur, par exemple 55.

Ainsi si un laniste annule l'entraînement d'un gladiateur alors que d'autres jours d'entraînements étaient prévus, il ne sera remboursé que pour les jours restants.

EXEMPLES :
- Le laniste envoie gladiateur1 s'entraîner à la force pour 4 jours. Si gladiateur1 **n'est pas fatigué** au bout des 4 jours il aura fini son entraînement sans problème. Le joueur aura payé 120 + 55 * 3, donc 285, soit **71,25/jour**.
- Le laniste envoie gladiateur2 s'entraîner à la force pour 4 jours. Si gladiateur2 **est fatigué** au bout du 3 ème jour, son entraînement se terminera prématurément et il sera en état de **fatigue extrême**. Le joueur aura payé 120 + 55 * 2, donc 230, soit **76,66/jour**.
- Le laniste envoie gladiateur3 s'entraîner à la force pour 4 jours. Si gladiateur3 est **retiré de l'entraînement** par le laniste au bout du 2 ème jour, son entraînement se terminera prématurément. Le joueur aura payé 120 + 55, donc 175, soit **87.50/jour**.

/*
_IDEE : Plus le gladiateur passe de jours à l'entraînement moins ces jours sont chers. Sur 4 jours : 120, 55, 45, 35._
_Ainsi on force le joueur a prévoir de grandes plages d'entraînement ce qui peut être gênant en cas d'imprévu._
*/

## Entrainement de Vitesse 🏃

Le système est identique a celui de l'entrainement de force.

## Chambre d'isolement 😧

Quand un gladiateur est envoyé a la chambre d'isolement il souffre d'une grande baisse de volonté et une baisse plus légère de force et de vitesse au profit d'un gain d'obéissance.

Ces changements de stats sont de plus fort au fur et a mesure du temps.

Il est possible d'envoyer un gladiateur pour une durée limitée ou indéterminée.

Cette solution est plus rentable que le fouet sur le long terme mais elle prends plus de temps.

## Salle de repos 🛏️

Même principe que pour la chambre d'isolement, mais en inversant obéissance et volonté.

# Événements

Il est possible d'organiser des [événements](https://github.com/SkarkS/Ludus-Maximus/wiki/Evenements#ludus) dans le ludus.

# Forgeron

Le but du forgeron est de débloquer des classes en découvrant des plans pour un nouvel équipement.
Afin de débloquer une classe il faudra de l'argent et accomplir un défi.

Les défis sont disponibles selon le niveau politique du joueur, ils se débloquent en progressant politiquement car la taille de la forge grandit en améliorant son ludus.

_Exemple de défi : Tuer 5 Mirmillo._

