## Overview

[[/images/regexps/ClassAssertionRegExp.png|align=center]]
[[/images/regexps/DataPropertyAssertionRegExp.png|align=center]]
[[/images/regexps/ObjectPropertyAssertionRegExp.png|align=center]]
[[/images/regexps/LiteralRegExp.png|align=center]]
[[/images/regexps/LiteralStaticRegExp.png|align=center]]
[[/images/regexps/DataTypeLiteralRegExp.png|align=center]]

### DataTypeLiteral Pattern

Determines whether input string is datatype literal: 
* Group #1 - literal value with escaped '@' symbols; 
* Group #2 - literal language tag, starts with '@'; 
  * Group #3 - language tag value without '@'; 
* Group #4 - literal datatype IRI, starts with '^^ '; brackets;
  *Group #5 - literal datatype IRI without '@'; Has LITERAL_STATIC_PATTERN format; 

[[/images/regexps/DataTypeLiteralOrVarRegExp.png|align=center]]