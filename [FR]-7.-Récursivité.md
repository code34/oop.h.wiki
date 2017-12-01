Les fonctions de l'objet peuvent utiliser la référence de leur propre objet en utilisant la variable spéciale `_self`

Cela permet pour un objet de transmettre à un autre objet sa propre référence.

Exemple d'une fonction d'un objet A qui transmet sa propre référence à un objet B via la fonction `setInstance`


	PUBLIC FUNCTION("code","transmitObject") {
		["setInstance", _self] call _this;
	};