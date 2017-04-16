### ```SWEP:DoSwing( hit, damage, ent, keepcrit )```

Called when the swing is over and it's time to hit something

## Arguments

1. [**```boolean```**](http://wiki.garrysmod.com/page/Category:boolean) hit
	
	Set to false to suppress damage and other events
	
2. [**```number```**](http://wiki.garrysmod.com/page/Category:number) damage
	
	How much damage to do. If unspecified, will use SWEP.Primary.Damage
	
3. [**```Entity```**](http://wiki.garrysmod.com/page/Category:Entity) ent
	
	Entity to damage. If unspecified, will use whatever entity the traces hit
	
4. [**```boolean```**](http://wiki.garrysmod.com/page/Category:boolean) keepcrit
	
	Don't prevent the next hit from critting
	

## Returns

1. [**```table```**](http://wiki.garrysmod.com/page/Category:table)
	
	The last trace performed
	
