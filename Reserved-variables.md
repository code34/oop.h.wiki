OOP reserve several variables for its own usage. You have to be aware about it cause it can affect the result of your code. Be sure to not override those variable with your own values.

* `private _classID = _this select 0; \`
* `private _member = _this select 1; \`
* `private _access = DEFAULT_PARAM(3,0); \`
* `_this = DEFAULT_PARAM(2,nil); \`
* `private _argType = if (isNil "_this") then {""} else {typeName _this}; \`
* `private _self = NAMESPACE getvariable format["%1_code", _classID]; \`