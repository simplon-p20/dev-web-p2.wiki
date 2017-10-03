Recherche et remplacement sur une chaîne de texte

**langage de recherche**
fonction preg_match(‘#expressionrégulière#’, ‘texte avec expressionrégulière’)

Les expressions régulières constituent un système très puissant et très rapide pour faire des recherches dans des chaînes de caractères (des phrases, par exemple). 

C'est une sorte de fonctionnalité Rechercher / Remplacer très poussée, dont vous ne pourrez plus vous passer une fois que vous saurez vous en servir.

Les expressions régulières vont nous permettre d'effectuer des recherches et des remplacements poussés dans des textes.

**Voici quelques exemples pratiques de ce que vous serez en mesure de faire:**

Vérifier automatiquement si l'adresse e-mail entrée par le visiteur a une forme valide (comme « dupont@free.fr »).
Modifier une date que vous avez au format américain (08-05-1985) pour la mettre dans le bon ordre en français (05/08/1985).
Remplacer automatiquement toutes les adresses « http:// » par des liens cliquables, comme cela se fait sur certains forums.

La fonction preg_match vérifie si un texte correspond à la forme décrite par une expression régulière.
Une expression régulière est délimitée par un symbole (par exemple le dièse#).
Les classes de caractères permettent d'autoriser un grand nombre de symboles (lettres et chiffres) selon un intervalle.
Les quantificateurs permettent d'exiger la répétition d'une chaîne de texte un certain nombre de fois.
