## Champ `AUCO` : Collectivité(s) auteur (texte structuré, sur table, répétable) ##

### Description ###

Collectivité(s) auteur.

Le champ `AUCO` est **facultatif**.

Le champ `AUCO` est répétable, vous pouvez saisir plusieurs articles en les séparant par `, `.
`[virgule espace]`.

Chacun des articles du champ `AUCO` est structuré selon le format suivant.

> zone1 `(` zone2 `)` `:` zone3 `/` zone4

*Important* : vous devez veillez à bien utiliser les séparateurs indiqués pour délimiter chacune des informations.

- zone1 : contient le sigle/nom
- zone2 : optionnel, indique le développé du sigle
- zone3 : optionnel, permet de préciser le rôle
- zone4 : optionnel, permet de préciser la localisation

Le champ `AUCO` utilise la table [table-roles](table-roles).


### Règles de saisie ###

- S'il y a plus de 3 auteurs, indiquer les 3 premiers suivis de « et al. »
- Pas de tiret
- Sigle en majuscules sans point, Développé en minuscules sauf première lettre
Pas de guillemets dans le développé
- Localisation : à n’indiquer que pour les niveaux régionaux (non nationaux)


### Exemples ###

- INSEE (Institut national de la statistique et des études économiques) : dir.
- IRTS (Institut régional en travail social) : dir. / Nord-Pas-de-Calais
- Pour les subdivisions d’organismes : indiquer du plus grand au plus petit et se limiter
à deux niveaux hiérarchiques, séparés par espace tiret espace  
Ministère de la culture – Direction du livre et de la culture


### Remarques et cas particuliers ###

1. ...
2. ...
3. ...

