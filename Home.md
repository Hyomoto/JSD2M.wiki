## JSDoc tags
* @func name
* @param {type} name description
* @desc description, supports multiline
* @example starts on next line, supports multiline
* @throws type, type, etc...
* @returns type, type or type, etc...
* @wiki Source Header
* @overload used to mush a method into the overload list
* @ignore does not include this entry in the appropriate list

## Derived Information
* Implements is derived from the function header, if the constructor inherits from another constructor it will be included though this should
only happen for script function constructors.
* Argument list is derived from either the function header, the declared params, or both.  Declared params are used first, but if one is not found
the function header will be used instead.  You can have more params than are in the header if desired.
* Method lists, currently any method declared in the first level of a constructor is included, and nothing else. Nested function calls are not
searched for or included.
* Variable lists, currently any raw variable assignment declared in the first level of a constructor is included. These can be suppressed using @ignore