Object methods can use the reference of their own object via the usage of the special variable `_self`

It permits to transmit the object reference itself to other object.

example with this method that transmit it owns object reference to another foo object.

`PUBLIC FUNCTION("","transmitObject") {`

`["checkThis", _self] call _anotherfooobject;`

`};`



