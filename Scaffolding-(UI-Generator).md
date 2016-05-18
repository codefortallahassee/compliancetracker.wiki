# Scaffolding (UI Generator)
Type: Object  
The UI generator configuration is written in pure JSON.

## Global Settings
Name: *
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

## User Inputs
Name:
* <label>
* or <legend> "/" <label>
* "*" <label> | (<legend> "/" <label>) 
Type: Array

By default each user input row has four (4) columns:
1. Activation Date
2. Event Description
3. Expiration Date
4. Comments

### User Input

#### Description
Type: String  
Describes what the user input is used for

#### Rule or Rules
Same as Rule or Rules under Global Settings 

#### Instruction or Instructions

##### Instruction
Type: String  
User instruction for data entry

##### Instructions
Type: [String, ...]
A list of Intsructions

#### Type
Type: String

* **Checkbox**: Overrides default columns -- Replaces Date field with a checkbox, replaces Description with the Label, and removes the Expiration column.
* **Grid**: Allows more than one row to be added (uses default columns).
* **Date**: Overrides default columns -- Replaces Date field with Label and removes the Expiration column
* **NoExpiration**:  
