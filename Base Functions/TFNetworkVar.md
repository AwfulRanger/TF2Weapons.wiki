### ```SWEP:TFNetworkVar( vartype, varname, default, slot, extended )```

Helper function for creating NetworkVars

## Arguments

1. [**```string```**](http://wiki.garrysmod.com/page/Category:string) vartype
	
	Variable type
	
2. [**```string```**](http://wiki.garrysmod.com/page/Category:string) varname
	
	Variable name (this is automatically prefixed with "TF")
	
3. [**```any```**](http://wiki.garrysmod.com/page/Category:any) default
	
	Default value. If unspecified, this won't be set
	
4. [**```number```**](http://wiki.garrysmod.com/page/Category:number) slot
	
	Slot. If unspecified, this will be set to self.CreatedNetworkVars[ vartype ]
	
5. [**```table```**](http://wiki.garrysmod.com/page/Category:table) extended
	
	Extended settings
	

## Returns

1. [**```any```**](http://wiki.garrysmod.com/page/Category:any)
	
	NetworkVar value
	
