# Appel de fonction depuis l'intérieur de l'objet  (MEMBER)

Le mot clef **MEMBER** fonctionne comme un accesseur interne. Le mot clef **MEMBER** vérifie les principes d'encapsulation standard. Est-ce qu'une fonction existe avec le même nom, est ce que le type de paramètre est respecté conformément à la déclaration de la classe.

you can call a foo function waiting for a string as parameter, this way:

	MEMBER("foo", "parameter");

The parameter type (string, array, scalar, any) transmit to MEMBER is very important cause several functions can be declare with the same name but differents type of parameters. Depending the type, MEMBER will call this function instead another with the same name.

# Call a PUBLIC function from outside

You can call a function from outside when this function is declare as PUBLIC. You can use the reference variable of your object (return by constructor). 

Example with the object `foo` and its function `sayHelloWorld`

	_result = "sayHelloWorld" call _foo;

Example with the object `foo` and its function `sayHelloWorld`, and a **string parameter**

	_result = ["sayHelloWorld", ""] call _foo;

Example with the object `foo` and its function `sayHelloWorld`, and an **array parameter**

	_result = ["sayHelloWorld", []] call _foo;