MEMBER works as a self reference of the object and internal accessor; MEMBER keyword checks the encapsulation standard: Is there an existing function with the right name, and parameter type according to the class declaration.

# Call an internal function from the object

you can call a foo function this way:

`MEMBER("foo", "parameter");`

The parameter type (string, array, scalar, any) is very important cause several function can be declare with the same name but differents type of parameters.