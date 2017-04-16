### ```SWEP:SetVariables()```

If you've got any variables that should be able to have different types, define them here.

For example, SWEP:PlaySound() can take either a string or a table as the first argument, so if you
want SWEP.ShootSound to be a string in this weapon, but allow it to be a table for weapons using
this as a base without lua getting upset, define it here.