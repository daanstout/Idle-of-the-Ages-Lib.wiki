# Combat

Combat is a part of the game where you fight other creatures.

How does combat work:
For combat, you have a load-out that provides you with offensive bonuses, defensive bonuses, and utility bonuses.

Important stats:
- Attack Speed
    - Attack speed  
        The `Attack Speed` stat indicates how long it takes for the next attack to fire after the last attack.
    - Combo AttacK Speed  
        The `Combo Attack Speed` stat indicates how long it takes for the next attack in a combo to fire after the last attack.
    - First Attack Speed  
        The `First Attack Speed` stat indicates how fast the first attack comes out. This value is almost always lower that the normal `Attack Speed` stat, but can sometimes be higher if the weapon is meant to burst more.

- Attacking
    - Accuracy  
        The `Accuracy` stat indicates how likely it is your attacks connect. The accuracy stat is compared to the enemies defense stat to get a hit chance.
    - Attack Combo Count  
        The `Attack Combo Count` stat indicates how many attacks are considered part of 1 combo. A combo is basically how many attacks can be made with a weapon in quick succession. This stat is determined by the weapon and attack style.
    - Attack Strength  
        The `Attack Strength` stat indicates how much damage your attacks can do. This stat is split into a minimum and a maximum hit, which gives a range for where the damage can fall.
    - On Hit Effects  
        The `On Hit Effects` stat indicates what happens on a hit besides damage being done. This can include gaining life, dealing extra damage, or applying status conditions.
    - Armor Penetration  
        The `Armor Penetration` stat indicates how much armor you ignore on a hit. This stat is seperated into flat penetration and percentage penetration, and applies to the respective damage reduction stat.

- Defending
    - Defense  
        The `Defense` stat indicates how likely it is you dodge the enemies attacks. The enemies accuracy stat is compared to your defense stat to get a hit chance.
    - Combo Break Chance  
        The `Combo Break Chance` stat indicates how likely it is to break your opponent's combo if one of their combo attacks misses.
    - Damage Reduction  
        The `Damage Reduction` stat indicates how much damage is reduced by when you are hit.
        - This stat is seperated into:
            - Percentage Reduction
            - Flat Reduction
        - Damage is first reduced by percentage reduction, than by flat reduction.
    - On Hit Effects  
        The `On Hit Effects` stat indicates what happens when the player is hit. This can include gaining buffs or dealing damage back to the attacker.


Damage Calculation:  
Stats required:  
- Weapon Damage Min
- Weapon Damage Max
- Weapon Combo Multiplier
- Weapon Armor Pen
- Defense Damage Reduction

```csharp
float CalculateDamage(AttackerStats attackerStats, DefenderStats defenderStats, AttackData attackData) {
    // Calculate damage based on curve function
    var damage = DamageCurveFunc(attackerStats.Min, attackerStats.Max);

    // Add combo damage modifier
    damage *= attackerStats.ComboMultiplier[attackData.ComboCount];

    // Calculate damage reduction
    var percentReduction = MathF.Clamp(defenderStats.PercentReduction - attackerStats.PercentPenetration, 0.0f, 80.0f)
    var flatReduction = Mathf.Max(defenderStats.FlatReduction - attackerStats.FlatPenetration, 0.0f);

    // Apply damage reduction
    damage *= percentReduction;
    damage -= flatReduction;

    // Return result
    return damage;
}
```

Extra:
- Some weapons have combo attack styles, wherein you do a combo attack on a target. This combo attack typically deals less damage per hit initially, but later attacks deal more damage. This style should be better with higher accuracy values so there are less opportunities for the enemy to break your combo.


Things to think about:
- TTK (Time To Kill)  
    Do we want a high or low TTK
    - Low TTK:  
        Low TTK means the damage values can be high compared to health. This allows us to keep low values for both, since one doesn't have to keep the other in check
    - High TTK:
        High TTK means the damage values need to be quite a bit lower than the health, and we should only allow one-shots to be more prominent once we overlevel the enemy quite a bit. This would probably require us to keep the damage health to be about 10 times as high as the damage values.
    - What it means:  
        Making sure we have a good TTK is important, as it has a direct impact on the enjoyment of the player. Having a high TTK gives the feeling of strength, as you can quickly deal a lot of damage to enemies and can get into the 2 shot range of enemies, but leaves less room to show the difference between a mediocre loadout and an optimized loadout. With a low TTK, there is more room for the player to see the difference between a mediocre loadout and a more optimzed loadout. If the player 2-3 shots the enemy regardless, there is little incentive to optimize the loadout, but if killing an enemy requires 10 hits on average, optimizing to 8 hits on average can be a big improvement.
- How do we curve the Damage roll between Minimum and Maximum damage:  
    - Even curve means the average is in the middle, but every hit can occur just as likely  
        `Random(min, max)`
    - Bell curve means the average is in the middle, and the middle values are also more likely  
        `Random(1, (max - min) / 2) + Random(1, (max - min) / 2)`
    - Bell curve Shifted means the average is above the middle, and the values on the higher end are more likely  
        `Max(Random(min, max), Random(min, max))`
    - Increased curve means the average is above the middle, and the values on the higher end are more likely  
        `(max - min) * Sqrt(Random(0, 1)) + min`
- The way we decide damage can also be a stat on the weapon called `Damage Distribution` or something like that.