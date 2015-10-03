#Player

##boolean isMoving
Return true if the ship is moving

##double getSpaceX
Return the theoretical x coordinate of the top left corner of the screen as a double;

##double getSpaceY
Return the theoretical y coordinate of the top left corner of the screen as a double;

##void addSpaceX
Add a double to existing theoretical x coordinate

##void addSpaceY
Add a double to existing theoretical y coordinate

##void setVelX
Set velocity in x direction of player as a double.

##void setVelY
Set velocity in y direction of player as a double.

##double getVelX
Return velocity in x direction as a double.

##double getVelY
Return velocity in y direction as a double.

##int getTurnSpeed
Return turn speed of ship as an integer.

##void setTurnSpeed
Set the turn speed of the player to provided double.

##void setFlySpeed
Set fly speed of player to provided double.

##double getFlySpeed
Return fly speed of player.

##double getMaxFlySpeed
Return maximum fly speed of player.

##void setMaxFlySpeed
Set maximum fly speed of player to given double.

##void setFlyDec
Set deceleration of player. Lower the number the longer it takes to stop. Use a double.

##double getFlyDec
Get deceleration value of player

##double getShipLocX
Return theoretical x of ship location

##double getShipLocY
Return theoretical y of ship location

##double getHealth
Return player health

##void setHealth
Set health to given double. If you set above max health value the health will be max health, not over.

##void setMaxHealth
Set maximum health of player. If you set it lower than current health, current health will automatically be adjusted to max health.

##double getMaxHealth
Return maximum health player can have.

##DamageBar getDamageBar
Return DamageBar object associated with player.
