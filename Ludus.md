Le Ludus est la caserne des [gladiateurs](https://github.com/SkarkS/Ludus-Maximus/wiki/Gladiateur), c'est la base d'opérations du joueur.

# Entraînement 🎯

Il est possible d'envoyer ses gladiateurs s'entraîner de différentes manières : 

- Entraînement de Force
- Entraînement de Vitesse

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

# Orgie 🍻 

Il est possible d'organiser une orgie dans le ludus.

Cela aura pour effet d'augmenter la volonté des gladiateurs mais les fatiguera, le gladiateur écopera d'un [statut d’ébriété]().

Afin d'organiser une orgie, le joueur aura a cliquer sur l'onglet correspondant puis on lui proposera de glisser des gladiateurs dans l’événement.

Une fois l’événement crée on peut modifier la liste des gladiateurs présents a l'orgie jusqua sa réalisation.

Pour organiser une orgie il faudra au laniste payer une certaine somme, cette somme est proportionnelle au nombre de gladiateurs qui seront présents a cette orgie. Une fois l'orgie commencée la somme est preveleve.

# Punition 📏

Il est possible de punir des gladiateurs pour faire augmenter leur obéissance au détriment de leur volonté.
Pour se faire il faut les envoyer dans une chambre d'isolement.

## Forgeron

Vu que les armaturas sont très liées aux armes et à leurs stats, pour débloquer une armatura il faut développer son stuff chez un forgeron. On aura un arbre de recherche qui permettra d'améliorer certaines armes avec de l'argent et des défis à remplir (Exemple : Tuer 5 sécutor pour débloquer ****).
