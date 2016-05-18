# Rules Engine
The rules engine configuration is written in pure JSON.

## Global Settings
Name: *  
Type: Object  

### Description
Overall description of the purpose of the configuration.

### Rule or Rules

#### Rule
Type: String
Description of where to find the business rule/process that was used to create the configuration.

#### Rules
Type: [String, ...]
A list of rules.

## Rule Assertions
Type: Array

### Assertion
Type: String or [Number, String] or [String, Number, String]

#### String
Evaluates whether the input specified by the String is true (Boolean)

#### [Number, String]
Evaluates whether the input specified by the String is >= Number

#### [String, Number, String]
Evaluates whether the input specified by the 1st String against the Number using the operator specified by the 2nd String.  Operator can be "==", "!=", ">=", "<=", "<" or ">".

_Note: The 1st String in all three of the above Rule Assertions are regular expressions._

### Logical Processing

#### oneOf
Type: Array  
Passes if and only if exactly one assertion in the Array passes.

#### anyOf
Type: Array  
Passes if any assertion in the Array passes.

#### allOf
Type: Array  
Passes if and only if all of the assertions in the Array pass.

### References
Type: {"$ref", String}
Applies assertions specified by the JSON pointer in String.
