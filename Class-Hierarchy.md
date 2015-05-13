### Basic Information
Please keep the classes organized logically into packages.  UI stuff should go in the ui package.  Game Entities should go in the entity package.  Sub-packages are also used to keep track of things.  Sea creatures should go in the entity.seacreature package, and pirates should go in the entity.pirate package.  

_Note: Some of these class and package names may change.  If they changed, feel free to edit the names in this wiki page._

### Class Inheritance
Any game object that is supposed to be part of the game world should extend Entity, or a subclass of Entity.  
Any entity that is damageable and has health, should be a subclass of LivingEntity.
Any entity that is a pirate (such as the various pirate towers and the pirate base) should be a subclass of PirateEntity.
Any entity that is a sea creature (such as the various sea creatures, the player character, and the kraken) should be a subclass of SeaCreatureEntity.  

Setting up the inheritance like this has several benefits.  One of the large benefits being the ability to detect if a particular entity is a pirate or sea creature just by doing this:
```java
if (entity instanceof SeaCreatureEntity)
{
    //entity is a sea creature
}
else if (entity instanceof PirateEntity)
{
    //entity is a pirate
}
else if (entity instanceof LivingEntity)
{
    //entity is capable of taking damage and dying.
    //since you now know that it is a LivingEntity, you can safely do this:
    ((LivingEntity)entity).onDamage(5); //deal 5 damage to the entity
}
```
This also means that you don't have to write code that is already written.  LivingEntity already has a health variable, a damage handler, and a death handler.  Use it!

If you want to override functionality that you inherit from your super (parent) class, that is easy too:
```java
@Override
public boolean onDamage(int damage)
{
    super.onDamage(damage/2); //Only take half of the incoming damage
}
```