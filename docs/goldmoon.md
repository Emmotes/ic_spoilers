[Back to Main](index.md)

<span class="championPortraitsRow">
    <span class="championPortraitsColumn">
        <span class="championPortraitsImage">
            ![PC Portrait for Goldmoon](images/goldmoon/portrait.png)
        </span>
        <span>
            Portrait
        </span>
    </span>
    <span class="championPortraitsColumn">
        <span class="championPortraitsImage">
            ![Model WebP of Goldmoon](images/goldmoon/model.webp)
        </span>
        <span>
            Model
        </span>
    </span>
</span>

# Goldmoon

[Goldmoon - Dragonlace Fandom Wiki](https://dragonlance.fandom.com/wiki/Goldmoon){:target="_blank"}

# Basic Information

Goldmoon will be a new champion in the Grand Revel event on 3 February 2027.

<span class="champStatsTableGridSmall">
  <span>**Seat**:</span>
  <span>Unknown</span>
  <span>**Species**:</span>
  <span>Human (Guess)</span>
  <span>**Class**:</span>
  <span>Cleric (Guess)</span>
  <span>**Roles**:</span>
  <span>Support / Healing / Control (Guess)</span>
  <span>**Age**:</span>
  <span>Unknown</span>
  <span>**Gender**:</span>
  <span>Female (Guess)</span>
  <span>**Alignment**:</span>
  <span>Unknown</span>
  <span>**Affiliation**:</span>
  <span>Heroes of the Lance (Guess)</span>
</span>

# Formation

<span class="formationBorder">
    <svg xmlns="http://www.w3.org/2000/svg" id="Goldmoon" fill="#aaa" data-formationName="Goldmoon" data-campaignName="Grand Revel" width="372" height="120"><circle cx="215" cy="65" r="15"/><circle cx="175" cy="65" r="15"/><circle cx="135" cy="45" r="15"/><circle cx="135" cy="85" r="15"/><circle cx="95" cy="25" r="15"/><circle cx="95" cy="65" r="15"/><circle cx="95" cy="105" r="15"/><circle cx="55" cy="45" r="15"/><circle cx="55" cy="85" r="15"/><circle cx="15" cy="65" r="15"/><text x="245" y="25" fill="#dcdcdc" font-size="25" font-family="Arial" font-weight="bold">Goldmoon</text><text x="245" y="65" fill="#dcdcdc" font-size="15" font-family="Arial" font-weight="bold">Grand Revel</text></svg>
</span>

# Attacks

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Base Attack: Staff Strike** (Melee and Magic)
> Goldmoon leaps out and strikes a random enemy with her staff.  
> Cooldown: 6s (Cap 1.5s)
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 1022,
    "name": "Staff Strike",
    "description": "Goldmoon leaps out and strikes a random enemy with her staff.",
    "long_description": "",
    "graphic_id": 0,
    "target": "random",
    "num_targets": 1,
    "aoe_radius": 0,
    "damage_modifier": 1,
    "cooldown": 6,
    "animations": [
        {
            "type": "melee_attack",
            "target_offset_x": -34,
            "damage_frame": 2
        }
    ],
    "tags": [
        "melee",
        "magic"
    ],
    "damage_types": [
        "melee",
        "magic"
    ]
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Base Attack: Healing Strike** (Melee and Magic)
> Goldmoon leaps out and strikes a random enemy with her staff, triggering Healing Hand on a random Champion (even if they are not damaged).  
> Cooldown: 6s (Cap 1.5s)
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 1023,
    "name": "Healing Strike",
    "description": "Goldmoon leaps out and strikes a random enemy with her staff, triggering Healing Hand on a random Champion (even if they are not damaged).",
    "long_description": "",
    "graphic_id": 0,
    "target": "random",
    "num_targets": 1,
    "aoe_radius": 0,
    "damage_modifier": 1,
    "cooldown": 6,
    "animations": [
        {
            "type": "melee_attack",
            "attack_seq": "attack_b",
            "target_offset_x": -34,
            "damage_frame": 2
        }
    ],
    "tags": [
        "melee",
        "magic"
    ],
    "damage_types": [
        "melee",
        "magic"
    ]
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Ultimate Attack: Miracle of Mishakal** (Guess)
> The power of Mishakal breathes life into the fallen, shelters the faithful, and casts out their foes. Goldmoon stuns and knocks back all enemies, then revives all Champions and NPCs in the formation and makes them invulnerable for a short time.  
> Cooldown: 1000s (Cap 250s)
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 1024,
    "name": "Miracle of Mishakal",
    "description": "Goldmoon pushes away all enemies, then revives everyone in the formation and makes them briefly invulnerable.",
    "long_description": "The power of Mishakal breathes life into the fallen, shelters the faithful, and casts out their foes. Goldmoon stuns and knocks back all enemies, then revives all Champions and NPCs in the formation and makes them invulnerable for a short time.",
    "graphic_id": 31982,
    "target": "none",
    "num_targets": 1,
    "aoe_radius": 0,
    "damage_modifier": 0.03,
    "cooldown": 1000,
    "animations": [
        {
            "type": "ultimate_attack",
            "ultimate": "goldmoon",
            "animation_sequence_name": "ultimate",
            "no_damage_display": true
        }
    ],
    "tags": [
        "magic",
        "ultimate"
    ],
    "damage_types": [
        "magic"
    ]
}
</pre>
</p>
</details>
</div></div>

# Abilities

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Blue Crystal Benediction** (Guess)
> Goldmoon gains one stack of Benediction for each Champion adjacent to her. She increases the damage of those Champions by 100% for each stack of Benediction she has, stacking multiplicatively. Other abilities also increase her Benediction stacks.

<span style="font-size:1.2em;">ⓘ</span> *Note: This ability has a prestack component.*
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3193,
    "flavour_text": "",
    "description": {
        "desc": "Goldmoon gains one stack of Benediction for each Champion adjacent to her. She increases the damage of those Champions by $amount% for each stack of Benediction she has, stacking multiplicatively. Other abilities also increase her Benediction stacks."
    },
    "effect_keys": [
        {
            "effect_string": "pre_stack,100",
            "off_when_benched": true
        },
        {
            "effect_string": "hero_dps_multiplier_mult,0",
            "targets": [
                "adj"
            ],
            "off_when_benched": true,
            "amount_expr": "upgrade_amount(22039,0)",
            "stack_title": "Benediction Stacks",
            "amount_func": "mult",
            "show_bonus": true,
            "stack_func": "per_hero_attribute",
            "per_hero_expr": "NumUpgradeEffectsAppliedToHero(22039,1) > 0",
            "___post_process_expr": "input + 3",
            "post_process_expr": "input + as_int(GetUpgradeStacks(22041,7))",
            "amount_updated_listeners": [
                "slot_changed"
            ],
            "use_computed_amount_for_description": true,
            "dev_note": "If Benediction stacks need to be added from another source later, add it to this post_process expression."
        }
    ],
    "requirements": "",
    "graphic_id": 31966,
    "large_graphic_id": 31962,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": true,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Healing Hand** (Guess)
> Goldmoon heals damaged Champions for $(active_upgrade_value 22040,0)% of her own maximum health each second.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3194,
    "flavour_text": "",
    "description": {
        "desc": "Goldmoon heals damaged Champions for $(active_upgrade_value 22040,0)% of her own maximum health each second."
    },
    "effect_keys": [
        {
            "off_when_benched": true,
            "use_computed_amount_for_description": true,
            "effect_string": "do_nothing,2",
            "show_bonus": false
        },
        {
            "effect_string": "do_nothing,0",
            "off_when_benched": true,
            "amount_func": "by_expr",
            "amount_by_expr": "round(GetHeroHP(184))/round((100/GetUpgradeAmount(22040,0)))",
            "listen_for_computed_changes": true,
            "amount_updated_listeners": [
                "max_health_changed,184"
            ],
            "show_bonus": false
        },
        {
            "effect_string": "heal,0",
            "off_when_benched": true,
            "amount_expr": "upgrade_amount(22040,1)",
            "targets": [
                "all_slots"
            ],
            "use_computed_amount_for_description": true,
            "heal_only_when_injured": true,
            "show_bonus": true,
            "graphic_id": 31942
        }
    ],
    "requirements": "",
    "graphic_id": 31967,
    "large_graphic_id": 31963,
    "properties": {
        "is_formation_ability": true,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Light Bringer** (Guess)
> Goldmoon remembers each and every life she has restored through the power of Mishakal. Each time she heals a Champion, she gains one stack of Compassion. At various thresholds, she permanently gains the listed benefits. Stacks persist between resets and cap at 3200000000.  
> - 1,000 - +1 Benediction stack, and additive +1% to Healing Hand.  
> - 10,000 - +1 Benediction stack, and Goldmoon's base attack becomes Healing Strike.  
> - 100,000 - +1 Benediction stack, and additive +1% to Healing Hand.  
> - 1,000,000 - +1 Benediction stack, and Mantle of Protection threshold halved.  
> - 10,000,000 - +1 Benediction stack, and additive +1% to Healing Hand.  
> - 100,000,000 - +1 Benediction stack, and Mantle of Protection threshold halved.  
> - Every 2x after that: +1 Benediction stack.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3195,
    "flavour_text": "",
    "description": {
        "desc": "Goldmoon remembers each and every life she has restored through the power of Mishakal. Each time she heals a Champion, she gains one stack of Compassion. At various thresholds, she permanently gains the listed benefits. Stacks persist between resets and cap at $max_stacks.^- 1,000 - +1 Benediction stack, and additive +1% to Healing Hand.^- 10,000 - +1 Benediction stack, and Goldmoon's base attack becomes Healing Strike.^- 100,000 - +1 Benediction stack, and additive +1% to Healing Hand.^- 1,000,000 - +1 Benediction stack, and Mantle of Protection threshold halved.^- 10,000,000 - +1 Benediction stack, and additive +1% to Healing Hand.^- 100,000,000 - +1 Benediction stack, and Mantle of Protection threshold halved.^- Every 2x after that: +1 Benediction stack."
    },
    "effect_keys": [
        {
            "effect_string": "goldmoon_light_bringer_handler",
            "off_when_benched": true,
            "stacks_on_trigger": "will_stack_manually",
            "amount_updated_listeners": [
                "slot_changed",
                "collection_and_guide_quest_changed"
            ],
            "show_stacks": true,
            "bonus_effect_indexes": [
                1,
                2,
                3,
                4,
                5,
                6
            ],
            "compassion_stack_milestones": [
                1000,
                10000,
                100000,
                1000000,
                10000000,
                100000000,
                200000000,
                400000000,
                800000000,
                1600000000,
                3200000000
            ],
            "healing_strike_attack_id": 1023,
            "max_stacks": 3200000000,
            "bonus_benediction_stack_index": 7,
            "stack_title": "Compassion Stacks",
            "stack_string_newline": true,
            "improved_offline_stacking_adventure_ids": [
                65,
                441,
                1236,
                1624,
                1804,
                1830,
                1844,
                1860,
                1878,
                1885,
                1988,
                1998,
                2042,
                2047
            ],
            "healing_hand_upgrade_id": 22040,
            "healing_hand_upgrade_index": 2,
            "mishakal_favor_upgrade_id": 22042,
            "mishakal_favor_upgrade_index": 0,
            "achievement_compassion_stacks": 20000,
            "achievement_favor_stacks": 200,
            "dev_note": "Adventures that damage champions in ways not already covered within the handler should be added to the improved_offline_stacking_adventure_ids list for a slight boost to Goldmoon's offline stacking."
        },
        {
            "effect_string": "buff_upgrade_add_flat_amount,1,22040",
            "apply_manually": true
        },
        {
            "effect_string": "change_base_attack,1023",
            "apply_manually": true
        },
        {
            "effect_string": "buff_upgrade_add_flat_amount,1,22040",
            "apply_manually": true
        },
        {
            "effect_string": "buff_upgrade_subtract_flat_amount,20,22043",
            "apply_manually": true
        },
        {
            "effect_string": "buff_upgrade_add_flat_amount,1,22040",
            "apply_manually": true
        },
        {
            "effect_string": "buff_upgrade_subtract_flat_amount,10,22043",
            "apply_manually": true
        },
        {
            "effect_string": "extra_benediction_stacks",
            "off_when_benched": true,
            "stacks_on_trigger": "will_stack_manually",
            "stack_title": "Bonus Benediction Stacks",
            "show_stacks": true,
            "stack_string_newline": true
        }
    ],
    "requirements": "",
    "graphic_id": 31968,
    "large_graphic_id": 31964,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": true,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Mishakals Favour** (Guess)
> Goldmoon gains personal favor with Mishakal. For each permanent campaign in the game, she gains stacks of Mishakal's Favor based on the order of magnitude of that campaign's total earned favor. Each stack of Mishakal's Favor increases the effect of Blue Crystal Benediction by 10%, stacking multiplicatively.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3196,
    "flavour_text": "",
    "description": {
        "desc": "Goldmoon gains personal favor with Mishakal. For each permanent campaign in the game, she gains stacks of Mishakal's Favor based on the order of magnitude of that campaign's total earned favor. Each stack of Mishakal's Favor increases the effect of Blue Crystal Benediction by $(not_buffed amount)%, stacking multiplicatively."
    },
    "effect_keys": [
        {
            "off_when_benched": true,
            "effect_string": "buff_upgrade,10,22039,1",
            "stack_title": "Total Permanent Campaign Favor",
            "amount_func": "mult",
            "stack_func": "per_permanent_favor_order_of_magnitude",
            "stacks_multiply": true,
            "show_bonus": true,
            "amount_updated_listeners": [
                "blessings_changed"
            ]
        }
    ],
    "requirements": "",
    "graphic_id": 31969,
    "large_graphic_id": 31965,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": true,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Mantle of Protection** (Guess)
> Goldmoon blesses her allies with a Mantle of Protection. When any Champion in the formation is damaged, they can't take damage greater than $(active_upgrade_value 22043,0)% of their maximum health in a single hit.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3197,
    "flavour_text": "",
    "description": {
        "desc": "Goldmoon blesses her allies with a Mantle of Protection. When any Champion in the formation is damaged, they can't take damage greater than $(active_upgrade_value 22043,0)% of their maximum health in a single hit."
    },
    "effect_keys": [
        {
            "effect_string": "max_health_percent_per_hit,40",
            "off_when_benched": true,
            "use_computed_amount_for_description": true,
            "targets": [
                "all"
            ],
            "show_bonus": false
        }
    ],
    "requirements": "",
    "graphic_id": 32106,
    "large_graphic_id": 32105,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": true,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

# Specialisations

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Banish the Darkness** (Guess)
> The effect of Blue Crystal Benediction is increased by 100%, and it now targets non-adjacent Champions instead of adjacent.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3198,
    "flavour_text": "",
    "description": {
        "desc": "The effect of Blue Crystal Benediction is increased by $amount%, and it now targets non-adjacent Champions instead of adjacent."
    },
    "effect_keys": [
        {
            "effect_string": "buff_upgrade,100,22039,1"
        },
        {
            "effect_string": "change_upgrade_targets,22039",
            "off_when_benched": true,
            "new_targets": "non_adj",
            "effect_index": 1
        }
    ],
    "requirements": "",
    "graphic_id": 31970,
    "large_graphic_id": 31970,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": true,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Defend the Endangered** (Guess)
> The effect of Blue Crystal Benediction is increased by 100%, and the threshold of Mantle of Protection is additively decreased by 5%.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3199,
    "flavour_text": "",
    "description": {
        "desc": "The effect of Blue Crystal Benediction is increased by $amount%, and the threshold of Mantle of Protection is additively decreased by $amount___2%."
    },
    "effect_keys": [
        {
            "effect_string": "buff_upgrade,100,22039,1"
        },
        {
            "effect_string": "buff_upgrade_subtract_flat_amount,5,22043"
        }
    ],
    "requirements": "",
    "graphic_id": 31972,
    "large_graphic_id": 31972,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": true,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Nuture the World** (Guess)
> The effect of Blue Crystal Benediction is increased by 100%, and for each area completed with Goldmoon in the formation and with this spec chosen, you gain a 0.01% bonus to the divine favor you earn when you complete your adventure.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3200,
    "flavour_text": "",
    "description": {
        "desc": "The effect of Blue Crystal Benediction is increased by $amount%, and for each area completed with Goldmoon in the formation and with this spec chosen, you gain a $(not_buffed amount___2)% bonus to the divine favor you earn when you complete your adventure."
    },
    "effect_keys": [
        {
            "effect_string": "buff_upgrade,100,22039,1"
        },
        {
            "off_when_benched": true,
            "effect_string": "goldmoon_nurture_the_world_handler,0.01",
            "stacks_on_trigger": "will_stack_manually",
            "stack_title": "Areas Completed With Goldmoon",
            "total_title": "Total Bonus",
            "stacks_multiply": false,
            "show_bonus": true,
            "upgrade_id": 22046,
            "reset_if_respec_used": true
        }
    ],
    "requirements": "",
    "graphic_id": 31977,
    "large_graphic_id": 31977,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": true,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Bearers of Light** (Guess)
> The effect of Blue Crystal Benediction is increased by 100% for each Cleric, Druid, Paladin, and Ranger in the formation.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3201,
    "flavour_text": "",
    "description": {
        "desc": "The effect of Blue Crystal Benediction is increased by $(not_buffed amount)% for each Cleric, Druid, Paladin, and Ranger in the formation."
    },
    "effect_keys": [
        {
            "effect_string": "buff_upgrade,100,22039,1",
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "per_hero_expr": "HasTag(`cleric`) || HasTag(`druid`) || HasTag(`paladin`) || HasTag(`ranger`)",
            "stacks_multiply": true,
            "amount_updated_listeners": [
                "slot_changed",
                "hero_tags_changed"
            ],
            "show_bonus": true
        }
    ],
    "requirements": "",
    "graphic_id": 31971,
    "large_graphic_id": 31971,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": true,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "default_bonus_index": 0,
        "spec_option_post_apply_info": "Qualified Champions: $num_stacks"
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Leaders of Community** (Guess)
> The effect of Blue Crystal Benediction is increased by 150% for each Champion with a WIS score of 16 or higher in the formation.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3202,
    "flavour_text": "",
    "description": {
        "desc": "The effect of Blue Crystal Benediction is increased by $(not_buffed amount)% for each Champion with a WIS score of 16 or higher in the formation."
    },
    "effect_keys": [
        {
            "effect_string": "buff_upgrade,150,22039,1",
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "per_hero_expr": "GetStat(`wis`)>=16",
            "stacks_multiply": true,
            "amount_updated_listeners": [
                "slot_changed",
                "ability_score_changed"
            ],
            "show_bonus": true
        }
    ],
    "requirements": "",
    "graphic_id": 31976,
    "large_graphic_id": 31976,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": true,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "default_bonus_index": 0,
        "spec_option_post_apply_info": "Wise Champions: $num_stacks"
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Saviors of Krynn** (Guess)
> The effect of Blue Crystal Benediction is increased by 200% for each Heroes of the Lance Champion or Champion with the Lawful Good alignment in the formation.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3203,
    "flavour_text": "",
    "description": {
        "desc": "The effect of Blue Crystal Benediction is increased by $(not_buffed amount)% for each Heroes of the Lance Champion or Champion with the Lawful Good alignment in the formation."
    },
    "effect_keys": [
        {
            "effect_string": "buff_upgrade,200,22039,1",
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "per_hero_expr": "HasTag(`heroeslance`) || (HasTag(`lawful`) && HasTag(`good`))",
            "stacks_multiply": true,
            "amount_updated_listeners": [
                "slot_changed",
                "hero_tags_changed"
            ],
            "show_bonus": true
        }
    ],
    "requirements": "",
    "graphic_id": 31981,
    "large_graphic_id": 31981,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": true,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "default_bonus_index": 0,
        "spec_option_post_apply_info": "Qualified Champions: $num_stacks"
    }
}
</pre>
</p>
</details>
</div></div>

# Items

<span class="itemTableColumn">
    <span class="itemTableRowHeader">
        <span class="itemTableIcon" style="justify-content:flex-start">
            <span style="margin-left:8px;">**Icons**</span>
        </span>
        <span class="itemTableNameSmall">
            **Name**
        </span>
    </span>
    <span class="itemTableRow">
        <span class="itemTableIcon">
            <span class="itemTableIcon1">![Clothingand Armor Icon](images/goldmoon/31925.png)</span><span class="itemTableIcon2">![Clothingand Armor Icon](images/goldmoon/31925.png)</span><span class="itemTableIcon3">![Clothingand Armor Icon](images/goldmoon/31926.png)</span><span class="itemTableIcon4">![Clothingand Armor Icon](images/goldmoon/31927.png)</span>
        </span>
        <span class="itemTableNameSmall">
            Clothingand Armor
        </span>
    </span>
    <span class="itemTableRow">
        <span class="itemTableIcon">
            <span class="itemTableIcon1">![Lovefor Riverwind Icon](images/goldmoon/31928.png)</span><span class="itemTableIcon2">![Lovefor Riverwind Icon](images/goldmoon/31928.png)</span><span class="itemTableIcon3">![Lovefor Riverwind Icon](images/goldmoon/31929.png)</span><span class="itemTableIcon4">![Lovefor Riverwind Icon](images/goldmoon/31930.png)</span>
        </span>
        <span class="itemTableNameSmall">
            Lovefor Riverwind
        </span>
    </span>
    <span class="itemTableRow">
        <span class="itemTableIcon">
            <span class="itemTableIcon1">![Practical Needs Icon](images/goldmoon/31931.png)</span><span class="itemTableIcon2">![Practical Needs Icon](images/goldmoon/31931.png)</span><span class="itemTableIcon3">![Practical Needs Icon](images/goldmoon/31932.png)</span><span class="itemTableIcon4">![Practical Needs Icon](images/goldmoon/31933.png)</span>
        </span>
        <span class="itemTableNameSmall">
            Practical Needs
        </span>
    </span>
    <span class="itemTableRow">
        <span class="itemTableIcon">
            <span class="itemTableIcon1">![Que Shu Gear Icon](images/goldmoon/31934.png)</span><span class="itemTableIcon2">![Que Shu Gear Icon](images/goldmoon/31934.png)</span><span class="itemTableIcon3">![Que Shu Gear Icon](images/goldmoon/31935.png)</span><span class="itemTableIcon4">![Que Shu Gear Icon](images/goldmoon/31936.png)</span>
        </span>
        <span class="itemTableNameSmall">
            Que Shu Gear
        </span>
    </span>
    <span class="itemTableRow">
        <span class="itemTableIcon">
            <span class="itemTableIcon1">![Staff Icon](images/goldmoon/31937.png)</span><span class="itemTableIcon2">![Staff Icon](images/goldmoon/31937.png)</span><span class="itemTableIcon3">![Staff Icon](images/goldmoon/31938.png)</span><span class="itemTableIcon4">![Staff Icon](images/goldmoon/31951.png)</span>
        </span>
        <span class="itemTableNameSmall">
            Staff
        </span>
    </span>
    <span class="itemTableRow">
        <span class="itemTableIcon">
            <span class="itemTableIcon1">![Tokensof Mishakal Icon](images/goldmoon/31939.png)</span><span class="itemTableIcon2">![Tokensof Mishakal Icon](images/goldmoon/31939.png)</span><span class="itemTableIcon3">![Tokensof Mishakal Icon](images/goldmoon/31940.png)</span><span class="itemTableIcon4">![Tokensof Mishakal Icon](images/goldmoon/31941.png)</span>
        </span>
        <span class="itemTableNameSmall">
            Tokensof Mishakal
        </span>
    </span>
</span>

# Feats

Unknown.

# Legendaries

Unknown.

# Adventures and Variants

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![The Missing Merchants (Goldmoon) Icon](images/goldmoon/2089.png) **Unlock Adventure: The Missing Merchants (Goldmoon)** (Complete Area 50)
> Discover the fate of some merchants in the jungles of Chult.
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Flight into Darkness Icon](images/goldmoon/31958.png) **Variant 1: Flight into Darkness** (Complete Area 75)
> Goldmoon starts in the formation with Blue Crystal Benediction unlocked. She can be moved, but not removed.  
> Only Goldmoon and Champions being buffed by Goldmoon's Blue Crystal Benediction can deal damage.  
> Additional 1-2 goblin enemies spawn in each wave. They do not drop gold nor quest items.  
> <b>Getting to Know Goldmoon:</b> Goldmoon's main buff increases in power based on the number of affected Champions. Surround her with allies to get the most out of her power!
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![The Burning Plains Icon](images/goldmoon/31959.png) **Variant 2: The Burning Plains** (Complete Area 125)
> Goldmoon starts in the formation. She can be moved, but not removed.  
> You may only use Champions who are Clerics, Druids, Paladins, Rangers, have a WIS of 16 or higher, are members of the Heroes of the Lance affiliation, or are Lawful Good.  
> Champions in the formation other than Goldmoon take damage equal to 1% of their max health every second.  
> After area 150, when a boss appears, a fireball descends upon the formation, dealing damage to all Champions equal to 100% of their max health.  
> <b>Getting to Know Goldmoon:</b> Goldmoon constantly heals damaged Champions based on her own maximum health, and ensures they can endure massive damage!
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Khisanth of Xak Tsaroth Icon](images/goldmoon/31960.png) **Variant 3: Khisanth of Xak Tsaroth** (Complete Area 175)
> Goldmoon starts in the formation. She can be moved, but not removed.  
> Riverwind starts in the formation.  
> You may once again only use Champions who are Clerics, Druids, Paladins, Rangers, have a WIS of 16 or higher, are members of the Heroes of the Lance affiliation, or are Lawful Good.  
> An extra Black Dragon armored boss appears every 50 areas, and must be defeated in order to progress. It breathes a gout of acid upon the entire formation when it appears, instantly defeating all Champions (and NPCs) other than Goldmoon.  
> <b>Getting to Know Goldmoon:</b> Goldmoon's Miracle of Mishakal ultimate can undo even the gravest of fates!
</div></div>

# Other Champion Images

<span class="championImagesColumn">
    <span class="championImagesRow">
        <span class="championImagesPortrait">
            ![Goldmoon Console Portrait](images/goldmoon/console.png)Console Portrait
        </span>
    </span>
    <span class="championImagesRow">
        <span class="championImagesChests">
            ![Goldmoon Gold Chest Icon](images/goldmoon/chest_gold.png)Gold Chest Icon
        </span>
        <span class="championImagesChests">
            ![Goldmoon Silver Chest Icon](images/goldmoon/chest_silver.png)Silver Chest Icon
        </span>
    </span>
</span>

[Back to Top](#top)

*Last Modified: {{ site.time }}*