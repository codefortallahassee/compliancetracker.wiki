# Scaffolding (UI Generator)
Switching to YAML: https://gist.github.com/bpeterso2000/11e857f141b4d5792af6ee591b6eac8b

Root-level keys:
* [[title]] - form title/header
* [[units]] - substitute "points" with this string (i.e. "credits", "hours", etc.)
* [[fractional-units]] - divide units by this number and round (i.e. units="hours", fractional-units=4 means round off to the nearest quarter of an hour) 
* [[rules]] - a string or list of strings used to describe where to find the rules that drive the requirements defined herein
* [[instuctions]] - user instructions for a form control (i.e. include the name of the course provider in the description)
* [[calculate]] - use the specified function on the entries (i.e. "age", "maximum", etc.)
* [[expires]] - date the points for this item are no longer counted
* [[maximum]] - cap off the total at this amount
* [[multiplier]] - multiple the item's points by this amount
* [[select]] - tuple or tuple of tuples (value, description), a list of drop-down options
* [[requirements]] - list of menu items, form controls and settings

If key is set to an object then the key is a regular expression that is search against the root-level keys in [[requirements]], otherwise the setting is applied against all keys.


Type: Object  
The UI generator configuration is written in pure JSON.

EXAMPLE: https://gist.github.com/bpeterso2000/ffa60e6344ec8e5a7caa8772a6d7b197

## Global Settings
Name: *
Type: Object  

### Title
Type: String  
Application title.

### Units
Type: String  
The default is "points", rename it whatever units you need to track, such has credits or hours.

### Fractional-Units
Type: Number  
What fractional part of units to round to.  For example the rules might require recording hours rounded to the nearest 1/6 of an hour.  In the case fractional-units would equal 6. To record days to the nearest 1/4 day, set fractional-units=4 

### NumFmt"
Type: String  
Display points in the specified format, for example, "%0.2d".  Uses Python formatting syntax.
    
### DateFmt
Type: String  
Parse and display date using the specified format, for example, "%m/%d/%Y".  Uses Python formatting syntax.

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
* **Grid**: Default columns, except allows more than one row to be added.
* **NoExpiration**:  Default columns, except for Expiration.

#### NoComments
Type: Boolean  
Removes the comments column

#### Select
Type: [[Number, String], ...]  
Converts the description column to a drop-down.  Number represents the number of points associated with the selection.

#### Maximum
Type: Number or Boolean  
* Number: Will cap off the points at the maximum
* Boolean: Will take the points from the row with the largest number of points.

#### MaxPerYear
Type: Number  
The points will be groups by year and each year will be capped off at the Number.

#### Age
Type: String  
Can be set to "days", "months" or "years".  Calculates the difference between the current date and the input date and returns the number in the units specified.

#### Multiplier
Type: Number  
Multiplies the points by the specified Number

#### Expires
Type: Number  
Number of years until points expires