# Lecture des fluxs RSS

# Asynchrone.
Pour que la génération de la page soit optimale, il faut que mon script java-script qui rapatrie toutes les contenus des autres sites (fluxs RSS, json d'API...) interagisse le moins possible avec le DOM. Il faut donc que je génère une longue chaîne de caractère constituant l'HTML qui je vienne injecter en une seule fois dans le DOM. Le problème c'est que les requêtes au différents autres serveurs sont envoyées dans la même foulée. Donc les réponses arrivent n'important quand et des erreurs peuvent survenir dans l'HTML. 