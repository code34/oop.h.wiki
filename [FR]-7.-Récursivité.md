Les fonctions de l'objet peuvent utiliser la référence de leur propre objet en utilisant la variable spéciale `MEMBER("this",nil)`

Cela permet pour un objet de transmettre à un autre objet sa propre référence.

Exemple d'une fonction d'un objet A qui transmet sa propre référence à un objet B via la fonction `setInstance`


	PRIVATE VARIABLE("code","this");

	PUBLIC FUNCTION("code","transmitObject") {
		["setInstance", MEMBER("this",nil)] call _this;
	};

	/* code à placer dans le deconstructor */
	DELETE_VARIABLE("this");

Pour cela, il faudra déclarer et supprimer explicitement la variable. L'initialisation de la variable est opéré directement par OOP.

