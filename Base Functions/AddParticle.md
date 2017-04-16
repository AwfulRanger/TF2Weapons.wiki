### ```SWEP:AddParticle( particle, attachment, ent, pattach, options )```

Attaches particles to the weapon

## Arguments

1. [**```string```**](http://wiki.garrysmod.com/page/Category:string) particle
	
	Particle to attach to the weapon
	
2. [**```string```**](http://wiki.garrysmod.com/page/Category:string) attachment
	
	Attachment to parent the particle to
	
3. [**```Entity```**](http://wiki.garrysmod.com/page/Category:Entity) ent
	
	Entity to attach the particle to. If unspecified, this will be the weapon
	
4. [**```number```**](http://wiki.garrysmod.com/page/Category:number) pattach
	
	PATTACH enum to use for the particle
	
5. [**```table```**](http://wiki.garrysmod.com/page/Category:table) options
	
	Table containing tables with control point options. Example:
	{
		
		--Control point 0
		{
			
			ent = self,
			pattach = PATTACH_POINT_FOLLOW,
			attach = 0,
			offset = Vector( 0, 0, 0 ),
			
		},
		
		--Create more tables in here for each control point
		
	}
	
