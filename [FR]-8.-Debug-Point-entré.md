Le debugage en OOP par défaut n'est pas standard car le compilateur renvoie des alertes vers du code qui est déjà transformé. Cela implique que les lignes ou les erreurs surviennent ne correspondent pas à ce qui est décrit dans le code objet.

Pour améliorer le dépistage des différents bugs, nous avons ajouté une MACRO commande `DEBUG`, qui permet d'ajouter des points d'entré.

`DEBUG` est une macro commande alias de `#line` qui est utilisé par le compilateur. Le rôle de cette macro est d'afficher la ligne ou l'erreur survient, l'objet concerné.

Une bonne pratique est de paramétré ces points d'entré à chaque début de fonctions, comme cela le comptage de ligne se fait dès que la MACRO commande est rencontrée (line 0).

`exemple:`

	PUBLIC FUNCTION("", "sayHelloWorld") {
			DEBUG(#, "OO_FOO::sayHelloWorld")
			hint "hello world"
	};

Renverra une alerte qu'il manque une virgule à la fin de la `line 0` of `OO_FOO` object dans `sayHelloWorld` fonction