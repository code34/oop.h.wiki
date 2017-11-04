MEMBER works as a self refernece of the object and acessor; MEMBER check the encapsulation standard: is there a an existing object variable with the right name, and right type according to the instanciation of this class. Is there a n existing function with the right name, and parameter type according to the class declaration.

# Set a variable
You can set a variable encapsulate by the object through the keyword MEMBER

`private _foo = "foo";`

`MEMBER("foo", _foo);`

or directly 

`MEMBER("foo", "foo");`

There is some limitation relative to the translation of macro  example with array, you can not directly an array containing elemets like this

`MEMBER("foo", ["value1", "value2"]);`

you will have to use a temp array:

private _array = ["value1", "value2"];
`MEMBER("foo", _array);`

but this setter works fine:

`MEMBER("foo", []);`

# Get the content of a variable
You can get a variable encapsulate by the object through the keyword MEMBER with usage of nil

`private _yourvariable = MEMBER("foo", nil);`


