# Scaffolding (UI Generator)
The UI generator configuration is written in pure JSON.

## Global Settings
Type: Object

### Title
Type: String  
Application title.

### Units
Type: String  
The default is "points", rename it whatever units you need to track, such has credits or hours.

### Description
Type: String  
Application description.

### Rule or Rules

#### Rule
Type: String  
Description of where to find the business rule/process that was used to create the configuration.

#### Rules
Type: [String, ...]  
A list of rules.
