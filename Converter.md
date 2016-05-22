* [Overview](./Converter#overview)
* [Class Assertion Pattern](./Converter#class-assertion-pattern)
* [Data Property Assertion Pattern](./Converter#data-property-assertion-pattern)
* [Object Property Assertion Pattern](./Converter#object-property-assertion-pattern)
* [Literal (Static only) Pattern](./Converter#literal-static-only-pattern)
* [Literal (Static or Variable) Pattern](./Converter#literal-static-or-variable-pattern)
* [DataType Literal (Static only) Pattern](./Converter#datatype-literal-static-only-pattern)
* [DataType Literal (Static or Variable) Pattern](./Converter#datatype-literal-static-or-variable-pattern)

## Overview

### Class Assertion Pattern

[[/images/regexps/ClassAssertionRegExp.png|align=center]]

### Data Property Assertion Pattern

[[/images/regexps/DataPropertyAssertionRegExp.png|align=center]]

### Object Property Assertion Pattern

[[/images/regexps/ObjectPropertyAssertionRegExp.png|align=center]]

### Literal (Static only) Pattern

[[/images/regexps/LiteralStaticRegExp.png|align=center]]

### Literal (Static or Variable) Pattern

[[/images/regexps/LiteralRegExp.png|align=center]]

### DataType Literal (Static only) Pattern

Determines whether input string is datatype literal: 
* __Group #1__ - literal value with escaped `@` symbols; 
* __Group #2__ - literal language tag, starts with `@`; 
  * __Group #3__ - language tag value without `@`; 
* __Group #4__ - literal datatype IRI, starts with `^^`; brackets;
  * __Group #5__ - literal datatype IRI without `@`; Has LITERAL_STATIC_PATTERN format;

[[/images/regexps/DataTypeLiteralRegExp.png|align=center]]

### DataType Literal (Static or Variable) Pattern

Determines whether input string is datatype literal: 
* __Group #2__ - literal value; 
* __Group #3__ - literal variable value, starts with `?`;  
  * __Group #4__ - literal variable name without `?`; 
* __Group #5__ - literal language tag, starts with `@`; 
  * __Group #6__ - language tag value without `@`; 
* __Group #7__ - literal datatype IRI, starts with `^^`; brackets;
  * __Group #8__ - literal datatype IRI without `@`; Has LITERAL_STATIC_PATTERN format; 

[[/images/regexps/DataTypeLiteralOrVarRegExp.png|align=center]]

<p align="right">
<small>Visualized with
<a href="https://jex.im/regulex/">https://jex.im/regulex/</a></small>
</p>

