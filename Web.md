# Lecture des fluxs RSS

# Requête Cross Domaine
Pour récupérer le flux RSS à partir du feed XML, j'utilise Ajax avec Jquery : `$.ajax`. Sur beaucoup de serveur, je reçoit l'erreur `non allow Ajax Cross Domain request`. Pour résoudre simplement ce problème pour tout les flux rss, j'utilise l'API Google Feed qui me renvoit simplement un JSON à partir d'un feed RSS. L'API n'est plus développée et aurait du ne plus fonctionner le 15 décembre 2016 mais à l'air toujours en activité. Il faut donc je trouve une autre solution pour maintenir le projet.

# Asynchrone.
Pour que la génération de la page soit optimale, il faut que mon script java-script qui rapatrie tous les contenus des autres sites (fluxs RSS, json d'API...) interagissent le moins possible avec le DOM. Il faut donc que je génère une longue chaîne de caractère constituant l'HTML que je vient injecter en une seule fois dans le DOM. Le problème c'est que les requêtes aux différents autres serveurs sont envoyées dans la même foulée. Donc les réponses arrivent n'importe quand et des erreurs peuvent survenir dans l'HTML.

# PHP.
Pour résoudre cela, plutôt que de gérer l'asynchrone avec des Promises en JS, j'ai décidé de suivre cet [exemple](http://www.w3schools.com/php/php_ajax_rss_reader.asp) qui utilise PHP et ajax pour sélectionner les flux à aller chercher dans un formulaire HTML. Cette solution, je ne sais pas exactement pourquoi, résout le problème de non-synchronisation des requêtes. Par contre elle m'oblige a utiliser PHP et donc un serveur XAMP.