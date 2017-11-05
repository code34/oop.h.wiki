Debug in oop is not a standard way. To improve tracking of differents bugs you have to use entrypoint. Entrypoints are macro command that are process by compilator like `#line` to output the line where errors occured.

Best pratice to set entry point should be to declare them at the begining of functions. As is you will have always significant errors message

example:

`PUBLIC FUNCTION("", "sayHelloWorld") {`

			`DEBUG(#, "OO_FOO::sayHelloWorld")`

			`hint "hello world"`

`};`

will alert you there s missing a coma at end line 0 of OO_FOO object