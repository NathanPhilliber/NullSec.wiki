#Entity

##void addAction
Add an action for the entity to take. Actions are added to a queue and operated one after another.

Actions added as strings in this format: "ACTIONNAME/arg1/arg2/arg3/..."

List of actions:

'moveTo/x/y'

##boolean hasMoreActions
Return true if there are any actions in the queue, if not returns false
##void setAggression
Set the aggression variable to a given double.

##double getAggression
Return aggression variable as a double

##void addAggression
Add a double to the aggression variable

##void setHealth
Set health variable to given double, must be greater than 0, if you try to set a health greater than the max health value, the health will be set to the max health value.

##double getHealth
Retrieve health value

##void setMaxHealth
Set maximum health to given double. If you set max health less than current health, current health will automatically be set to new max health. 

##double getMaxHealth
Retrieve max health value.