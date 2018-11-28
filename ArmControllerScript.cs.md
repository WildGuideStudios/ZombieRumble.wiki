# ArmControllerScript

## Associated Scripts
* [ZombieHealth.cs](https://github.com/WildGuideStudios/ZombieRumble/wiki/ZombieHealth.cs)
* [ProjectileScript.cs](https://github.com/WildGuideStudios/ZombieRumble/wiki/ProjectileScript.cs)

## Asset Package Name

Low Poly FPS



## Variables

 `  

    public GameObject FloatingTextPrefab;

	public GameObject Bullet;

	public float Bullet_Velocity;

	public float Bullet_Damage;

	public GameObject Bullet_Emitter;

	Animator anim;
	
	bool isReloading;
	bool outOfAmmo;
	
	bool isShooting;
	bool isAimShooting;
	bool isAiming;
	bool isDrawing;
	bool isRunning;
	bool isJumping;

	bool isMeleeAttacking;

	bool isGrenadeReloading;
	//Used for minigun
	bool enableMinigunShooting;

	//Random number generated to choose 
	//attack animation for melee
	int randomAttackAnim;
	
	//Used for fire rate
	float lastFired;
	
	//Ammo left
	public int currentAmmo;

	//A layer mask for items that can be damaged
	public LayerMask shootableMask = -9;

`

## Melee Settings and Variables

`  

        [System.Serializable]
	public class meleeSettings
	{  
		[Header("Melee Weapons")]
		//If the current weapon is a melee weapon
		public bool isMeleeWeapon;
		public int damagePerHit;

	} 
        public meleeSettings MeleeSettings;

`
## Shoot Settings and Variables
`

        [System.Serializable]
	public class shootSettings
	{  
		[Header("Ammo")]
		//Total ammo
		public int ammo;
		
		[Header("Fire Rate & Bullet Settings")]
		public bool automaticFire;
		public float fireRate;

        [Space(10)]

        //Weapon Rarity
        
		//How far the raycast will reach
		public float bulletDistance = 500.0f;
		//How much force will be applied to rigidbodies 
		//by the bullet raycast
		public float bulletForce = 500.0f;
		//How much damage the shot does to anything in the "Shootable" layer
		public int damagePerShot;
		
		[Header("Shotgun Settings")]
		public bool useShotgunSpread;
		//How big the pellet spread area will be
		public float spreadSize = 2.0f;    
		//How many pellets to shoot
		public int pellets = 30;
		
		[Header("Projectile Weapon Settings")]
		
		//If the current weapon is a projectile weapon (rpg, bazooka, etc)
		public bool projectileWeapon;
		//If the current weapon is the grenade launcher
		public bool grenadeLauncher;
		
		//The projectile spawned when shooting
		public Transform projectile;
		//The static projectile on the weapon
		//This will be hidden when shooting
		public Transform currentProjectile;
		
		//How long after shooting the reload will start
		public float reloadTime;

		[Header("Grenade Settings")]

		//If the current weapon is a grenade
		public bool grenade;

		//Delay when releasing left click to throw
		public float throwDelay = 0.15f;
		//Delay to hide grenade model
		public float hideGrenadeTimer = 0.75f;
		//Delay to show grenade model
		public float showGrenadeTimer = 0.75f;

		[Header("Flamethrower Settings")]

		//If the current weapon is the flamethrower
		public bool flamethrower;

		[Header("Minigun Settings")]

		//If the current weapon is the minigun
		public bool minigun;
	}
	public shootSettings ShootSettings;

`