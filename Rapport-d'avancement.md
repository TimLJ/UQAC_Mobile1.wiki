# Rapport d'avancement

Nous avons commencé par utiliser le plugin Firebender pour générer une version basique de notre application. L'intelligence artificielle n'a pas totaalement compris nos besoins mais nous a fourni une solide ébauche avec des fenêtres navigables et contenant les composants principaux.

Ensuite, nous avons renommé les noms des classes pour qu'elles soient claires et qu'il n'y ai pas d'ambiguïté, car l'IA n'a pas très bien nommé les classes. De plus, il manque des fenêtres à l'application, et certaines classes données par l'IA portaient le nom de fenêtres non présentes.

Puis, nous avons fait le header de l'application, tout en réorganisant la structure des pages de l'application. Au lieu de tout mettre ensemble, les composants sont organisés dans un Scaffold, avec des fonctions pour le header et le footer, ce qui permet leur réutilisation facile. Le header comprend un bouton représentant la barre d'expérience du joueur, ainsi qu'une icone de pièce et le nombre de pièce que possède le joueur.

Enfin, nous avons fait la fenêtre manquante d'interaction avec un chat. Cette fenêtre comporte une image de chat, et des boutons qui feront diverses actions pour interagir avec le chat.


Update : 02/12/2025

Nous avons implémenté la fonctionnalité GPS, bien que peu précise, qui permet de tester la gestion du gain de pièces en fonction de la distance parcourue.
Nous avons également implémenté une base de données afin d'enregistrer diverses données telles que les différents chats, leur bonheur, etc...
Nous avons aussi implémenté les actions "Jouer", "Laver" et "Caresser" pour un chat.
Enfin, nous avons changé l'interface pour qu'elle corresponde plus au résultat final recherché.


Update : 15/12/2025

Pour cette version finale, nous avons réglé le problème du GPS qui ne fonctionnait pas tout le temps. Maintenant il est activé dès qu'on lance l'activité "Marche".
Nous avons lié à la base de donnée l'expérience que gagne l'utilisateur en débloquant des succès.
Le magasin est maintenant fonctionnel, il est possible d'y acheter des chats.
Certains chats ne peuvent pas être achetés avant que le joueur n'atteigne un certain niveau.
La bar d'expérience change en fonction de l'expérience de l'utilisateur. Le niveau également.
Nous avons également ajouté des sons dans les actions d'interactions avec les chats.

# Modifications

Nous avons ajouté un écran de fin de ballade qui résume la distance parcourue ainsi que le nombre de pièces gagnées. 
Decision de simplifier l'application en enlevant les objets et permettre d'acheter directement les chats