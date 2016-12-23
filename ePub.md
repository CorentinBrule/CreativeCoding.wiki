# le format : 
le .EPUB est le format ouvert et standard pour les livres électroniques. 
## Il permet  : 
* le recalibrage fluide du texte en fonction de la dimension de l'écran.
* possibilité à l'utilisateur de modifier les polices et leur taille.
* possibilité de signets, de mise en surbrillance et de notes.
## la structure des fichiers comprend : 
* le contenu textuel en HTML5.
* les métadonnées et tables des matières en XML.
* les styles en CSS
* les images, son, vidéos
* les typographies.

# les expérimentations : 
j'ai travaillé avec Pandoc pour les conversions HTML+CSS+Font -> .epub . Puis retoucher les fichiers avec Sigil.
Pour un teste rapide de typographie et mise en page, je suis parti d'une version epub d'un spécimen de font libre (L'Eve Future). La conversion a fonctionnée. L'epub est lisible avec la version desktop de FBreader. Mais avec la version android (sur mobile et liseuse), ce sont les typographies par défaut qui sont affichées. Les autres styles CSS standard sont bien appliqués (à part "collumn" mais c'était à prévoir).

# les conclusions : 
j'ai préféré abandonné l'idée de travailler sur un export epub car même si j'arrivais à résoudre le problème des typographies, trop d'éléments de mise en page CSS que j'ai expérimenté serait perdu lors de la conversion. Je n'ai pas trouvé de listes clairs et exhaustives des fonctionnalités prises en charges ou non. Enfin, il faut rajouter à cela les particularités des convertisseurs html->epub et des logiciels lisant les ebook.