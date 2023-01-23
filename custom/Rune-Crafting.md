Rune Crafting allows you to create extremely powerful gear on Ultima Eclipse.  While you may see some players walking around with crazy gear, bare in mind - it came at quite a gamble.

## Rough Stones

Rough Stones are used to create blank runes (not to be confused with runes that go in runebooks, they're completely different).  You can craft these using the Rune Crafting menu, accessed by using a Rune Chisel.

## Rune Chisel

Rune Chisels can be purchased from any NPC scribe.  They have uses, just like any other tool and will break when the uses run out.

**Required Skills**

* Inscription: Main Skill To Determine Chance Of Crafting
* Magery: 120 Required

## Rune Crafting

Once you have crafted a rough stone into a blank rune, choose the enhancement you wish to craft.  Each rune has a syllable associated to it's affect on gear.  You can find the list at the bottom of this page.

## Applying Your Rune To Gear

Double click the crafted rune and target the gear you wish to add the attribute to.  

**Be careful!**  If the rune fails to apply to the gear, **your gear** and the rune are destroyed **forever**!

## Break Chance Formula

Remember, when we say chance, it's actually a dice roll each time you apply a rune.  When it comes to dice rolls, 1/100 doesn't mean 1 out of 100.  It means that 1/100 chance every time you apply, it can break.  This means, you can sometimes go 200 times without a break, if you roll the dice right.

With that being said, this is the explained formula used when applying runes to equipment when calculating break chance:

Dice Roll a random number between 0-1, ex. 0.3.
```
double DestroyChance = Utility.RandomDouble();
```

If Inscription is 105 or greater, add skill bonus to the DestroyChance (Inscription skill * 0.001).
```
if(from.Skills[SkillName.Inscribe].Value >= 105.0)
{
    DestroyChance += from.Skills[SkillName.Inscribe].Value * 0.001;
}
```

If the perk for better Runecrafting is enabled, add 0.1 to DestroyChance.
```
if(perks.BetterRuneCrafting > System.DateTime.UtcNow)
{
    DestroyChance += 0.1;
}
```

If DestroyChance is less than 0.4, OR a second dice roll of a random number between 0-1 is less than 0.02 (2% floating chance to break, no matter what), destroy the item.  If your DestroyChance variable is greater than 0.4 (with it's added bonuses listed), the rune applies to the gear.

## Syllable - Effect List

* aglo - durability bonus
* ahm -	spell channeling
* an -	hit dispel
* arma - use best weapon skill
* bal -	hit leech stam
* beh -	regen stam	
* bet -	hit magic arrow
* cah -	mage armor / weapon
* char - hit lower defence
* corp - inc. spell damage
* del -	resist cold
* des -	hit lower attack
* dium - resist physical bonus
* ex -	bonus stam
* flam - resist fire
* flamus - hit fire area
* frio - hit cold area
* furis - hit energy area
* gra -	hit leech hits
* grav - hit physical area
* hur -	resist energy
* in - 	luck
* jux -	hit harm
* kal -	hit fireball
* lor -	night sight
* lum -	lower stat requirments
* malas - hit poison area
* mani - bonus hits
* mu -	regen hits
* nox -	resist posion bonus
* om -	regen mana
* ort -	bonus mana
* pas -	lower mana cost
* por -	bonus dex
* quas - hit leech mana
* ra -	defend chance
* rel -	self repair
* sanct - reflect physical
* sar -	inc. weapon damage
* summ - cast recovery
* tym -	swingspeed increase
* um - 	cast speed
* uus -	attack chance
* vas -	bonus str
* wis -	bonus int
* xen -	hit lightning
* ylem - lower reg cost
* zu -	enhance potions