# Idée

## Points d'action

Tout gladiateur a 2 (ou 3 faut voir) PA par tour.

La plupart des talents coûtent le max de PA, et se mettre en position défensive fini le tour, peu importe le nombre de PA restant.

Le coût en PA d'une attaque de base (ainsi que son coût en Endurance) **dépends de l'arme utilisée**. Exemple:
- Le glaive des scutarii coûte 2 PA (une attaque par tour)
- La dague/lance/trident des parmatii/nudii coute 1 PA (2 attaques par tour ou moyen de se mettre en defense après une attaque)

## Nouvelles stats

Je propose l'ajout de 2 stats: Resilience et Esquive.

Elle ne sont pas modifiable directement par le joueur, mais sont calculées par divers facteur, principalement:
- Une compétence (Force/Vitesse)
- Un bonus de classe

De ce fait un Mirmillo ou un Crupellarius aura naturellement plus de resilience et aura un grand désavantage d'esquive face a un Thraex ou un Retiarius, le forcant ainsi a jouer défensivement et en longueur.

## Défense?

Peut être faire un système de defense en deux temps. Avec 2 position de défense: Garde au bouclier et position d'esquive.
Les deux ne boosterais que leurs statistiques respectives. A voir.... (en vrai ca serait qu utile au parmatii qui ont et un shield et de l'esquive...)

## Attaque 

Nouvelle idée pour calculer les dégâts:

Une formule qui prendrait en compte 2 nouvelles stats pour chaque arme
- Un nombre de dégâts de base
- Un multiplicateur qui utilise la compétence de Force

Ainsi on pourrait avoir un gladius de Mirmillo qui a pas beaucoup de dégâts de base, mais qui a un gros multiplicateur de Force, ce qui t'encourage a monter a mort la Force pour vraiment faire du lourd dégats.

En face tu aurais une dague de Thraex qui a des bons dégâts de bases mais pas beaucoup de multiplicateur Force, du coup t'es pas vraiment encouragé a monter la Force et si tu veux faire mal, vaut mieux bien te servir de tes deux attaques par tour.

Et pourquoi pas utiliser le meme genre de formule pour calculer le coût en Endurance d'une attaque? (Mais en fonction de la vitesse/Ou alors juste un taux fixe par arme? Mais du coup ça encourage pas de monter de stats...)
 
# Système de combat ⚔️ 

Les combat se déroulent au tour par tour, chaque gladiateur a accès à une attaque de base et 4 attaques spéciales en fonction de leur classe.

Un système de fatigue est mis en place, les attaques ont un coût en endurance et le gladiateur reprend de l'endurance à chaque tour.

# Foule 👏👏👏 

## Etats de la foule

Il existe 4 états de foule : 

### Calme 😐 
Visuellement La foule est tranquille.
Il n'y a pas de bonus remporté à la fin du combat.

### Joyeuse 😃 
Visuellement la foule bouge, des poings en l'air sont lancés.
Le bonus de [réputation](https://github.com/SkarkS/Ludus-Maximus/wiki/R%C3%A9putation) et [d'argent](https://github.com/SkarkS/Ludus-Maximus/wiki/Economie) est moyen.

### Surexcitée 😂 
Visuellement La foule est ultra mobile, les gens forniquent, les femmes montrent leurs seins, ils crient.
Le bonus de réputation et d'argent est au maximum.

### Énervée 😡 
Visuellement La foule est sauvage, les gens se battent, des fruits et du pain sont lancés dans l'arène.
Une perte de réputation est donné, aucune perte d'argent.

## Evolution de la foule

Pour modifier positivement l'état de la foule il faudra : 
- Qu'un des gladiateurs se relève d'une mort certaine
- Que des coups critiques soient infligés
- Qu'un gladiateur fasse le show
- Qu'un coup soit porté

Si pendant le tour entier, aucune hausse d'état n'est déclarée, la foule se calme, cet effet est exponentiel en relation avec le nombre de tour "nuls" qui se cumulent.

