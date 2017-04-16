# SWEP:TFNetworkVar( vartype, varname, default, slot, extended )

Helper function for creating NetworkVars

## Arguments

1. Variable type
2. Variable name (this is automatically prefixed with "TF")
3. Default value. If unspecified, this won't be set
4. Slot. If unspecified, this will be set to self.CreatedNetworkVars[ vartype ]
5. Extended settings

## Returns

1. NetworkVar value