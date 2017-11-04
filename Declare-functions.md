To declare a function you have to use a syntax like this:

`_VISIBILITY_ FUNCTION("_TYPE_","_NAME_") {`

`};`

# `_VISIBILITY_`

- PRIVATE
	Initializes a private member within a class.
	Private members may only be accessed by members of its own class.
- PROTECTED
	Initializes a protected member within a class.
	Protected members may only be accessed by members of its own class or child classes.
- PRIVATE
	Initializes a public member within a class.
	Public members may be accessed by anyone.

# `_TYPE_`

Be care of this, _TYPE_ declare the parameter input type for the function call (not the output type). If you dont respect the type in your call, the function will be silently ignore.

Type should be a type equivalent of the return of typename command like:

- ARRAY

- STRING

- SCALAR for numbers

- CODE for other OOP object

- OBJECT for arma object 

# `_NAME_`

The name of your function. Currently the function name check, is not case sensitive. So the call to "foo" method, and "Foo" method have the same effect.

