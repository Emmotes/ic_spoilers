[Back to Main](index.md)

<span class="championPortraitsRow">
    <span class="championPortraitsColumn">
        <span class="championPortraitsImage">
            ![PC Portrait for Vi](images/vi/portrait.png)
        </span>
        <span>
            Portrait
        </span>
    </span>
</span>

# Vi

Artificer, entrepreneur, and planeswalker, the gnome Vi hails from the world of Eberron. Seeking to atone for her part in creating devastating weapons for the Last War, she established the Fixers, a business dedicated to fixing problems others deem unfixable. Born with an aberrant dragonmark that allows her to travel from one plane of existence to another, she's brought her genius, warm heart, and love for a stiff drink to many worlds. Headquartered in Sigil, the City of Doors, the Fixers now have offices throughout the multiverse.

# Changes

Vi will be a reworked champion in the Grand Revel event on 3 February 2027.

Only abilities that have seen some changes will be displayed here - and be aware that there's a lot of guesswork involved. Some abilities may not have names - some may have the *wrong* names - or specialisations might not be marked as such - etc.. Focus on the effect data itself.

Please do me a favour and don't get all melodramatic about what you find here. I - and CNE - don't appreciate it. These are spoilers and will almost certainly change before release - likely multiple times. That and we don't have access to any upgrade data prior to release. Making assumptions on how the champions will turn out based on this information would be premature.

# Abilities

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**A Good Example** (Guess)
> Neutral (Good/Evil axis) Champions' damage is increased by 400% for each Good, Acquisitions Incorporated, or "C" Team Champion in the formation, stacking multiplicatively.

<span style="font-size:1.2em;">ⓘ</span> *Note: This ability has a prestack component.*
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3224,
    "flavour_text": "",
    "description": {
        "conditions": [
            {
                "condition": "upgrade_purchased 22233",
                "desc": "Evil and Neutral (Good/Evil axis) Champions' damage is increased by $(amount)% for each Good, Acquisitions Incorporated, or \"C\" Team Champion in the formation, stacking multiplicatively."
            },
            {
                "condition": "upgrade_purchased 22234",
                "desc": "Good and Neutral (Good/Evil axis) Champions' damage is increased by $(amount)% for each Good, Acquisitions Incorporated, or \"C\" Team Champion in the formation, stacking multiplicatively."
            },
            {
                "desc": "Neutral (Good/Evil axis) Champions' damage is increased by $(amount)% for each Good, Acquisitions Incorporated, or \"C\" Team Champion in the formation, stacking multiplicatively."
            }
        ]
    },
    "effect_keys": [
        {
            "effect_string": "pre_stack,400",
            "skip_effect_key_desc": true
        },
        {
            "off_when_benched": true,
            "effect_string": "hero_dps_multiplier_mult,400",
            "amount_expr": "upgrade_amount(22229,0)",
            "targets": [
                "all"
            ],
            "filter_targets": [
                {
                    "type": "by_tags",
                    "tags": "geneutral"
                }
            ],
            "amount_func": "mult",
            "stack_func": "per_hero",
            "stack_func_data": {
                "tag": "good|acqinc|cteam"
            },
            "show_bonus": true,
            "amount_updated_listeners": [
                "slot_changed"
            ],
            "formation_arrows_for_effected_only": true,
            "retarget_when_any_hero_slot_changed": true,
            "retarget_when_hero_tags_changed": true,
            "use_computed_amount_for_description": true
        }
    ],
    "requirements": [],
    "graphic_id": 12899,
    "large_graphic_id": 12896,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": false,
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
**Catch and Release** (Guess)
> Instead of a base attack with her pistol, there is a 10% chance Vi takes out her comically oversized blunderbuss and fires it at a random normal enemy. This instantaneously transforms the enemy into a small glowing crystal sphere that has 1% of a normal enemy's health and is worth an additional 1000% gold when defeated. When changing areas, any remaining spheres are automatically killed and the gold from them is collected.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3230,
    "flavour_text": "",
    "description": {
        "desc": "Instead of a base attack with her pistol, there is a $(amount)% chance Vi takes out her comically oversized blunderbuss and fires it at a random normal enemy. This instantaneously transforms the enemy into a small glowing crystal sphere that has 1% of a normal enemy's health and is worth an additional $(amount___2)% gold when defeated. When changing areas, any remaining spheres are automatically killed and the gold from them is collected."
    },
    "effect_keys": [
        {
            "effect_string": "chance_to_change_base_attack,10,665,488,491",
            "off_when_benched": true,
            "filter_attack_targets_by_tags": "!vi_creation^!boss^!armor_based^!hits_based^!static",
            "show_outgoing_desc_when_benched": false
        },
        {
            "effect_string": "increase_monster_with_tags_gold,1000,vi_creation",
            "off_when_benched": true,
            "show_outgoing_desc_when_benched": false
        }
    ],
    "requirements": [],
    "graphic_id": 12900,
    "large_graphic_id": 12897,
    "properties": {
        "is_formation_ability": true,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "default_bonus_index": 1
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**I'm Too Old For This #*&!** (Guess)
> If there are 5 or fewer enemies on screen, Vi waits impatiently instead of attacking with her base attack, and there is a 25% chance that the second monster in each wave will spawn alongside the first one. She will still occasionally use her Catch and Release ability while waiting.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3225,
    "flavour_text": "",
    "description": {
        "desc": "If there are $(max_monsters) or fewer enemies on screen, Vi waits impatiently instead of attacking with her base attack, and there is a $(amount)% chance that the second monster in each wave will spawn alongside the first one. She will still occasionally use her Catch and Release ability while waiting."
    },
    "effect_keys": [
        {
            "off_when_benched": true,
            "effect_string": "vi_im_too_old_for_this_v2,25",
            "sassisfaction_upg_id": 22232,
            "max_monsters": 5
        },
        {
            "effect_string": "change_base_attack,491",
            "apply_manually": true
        },
        {
            "effect_string": "simultaneous_monster_spawn_chance_mult,0",
            "amount_expr": "upgrade_amount(22231,0)",
            "apply_manually": true
        }
    ],
    "requirements": [],
    "graphic_id": 12901,
    "large_graphic_id": 12898,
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
**I Can't Get No Sass-isfaction** (Guess)
> Vi gains 1 Sass stack for each second she spends impatiently waiting. A Good Example is increased by 0.5% for each Sass stack, stacking multiplicatively, and Catch and Release's gold bonus is increased by 10% for every 50 Sass stacks, stacking multiplicatively. Sass stacks are capped at 10 times the highest area unlocked in the current adventure.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3226,
    "flavour_text": "",
    "description": {
        "desc": "Vi gains $(stacks_per_second) Sass stack for each second she spends impatiently waiting. A Good Example is increased by $(not_buffed amount)% for each Sass stack, stacking multiplicatively, and Catch and Release's gold bonus is increased by $amount___5% for every 50 Sass stacks, stacking multiplicatively. Sass stacks are capped at $(max_stack_mult___2) times the highest area unlocked in the current adventure."
    },
    "effect_keys": [
        {
            "off_when_benched": true,
            "effect_string": "buff_upgrade,0.5,22229,1",
            "stacks_multiply": true,
            "manual_stacking": true,
            "show_bonus": true,
            "stack_title": "Sass stacks",
            "stacks_per_second": 1
        },
        {
            "off_when_benched": true,
            "effect_string": "stacks_max_stack_expr,0,highest_available_area*10",
            "max_stack_mult": 10,
            "skip_effect_key_desc": true
        },
        {
            "off_when_benched": true,
            "effect_string": "stacks_data_binder_safe,0,vi_sassisfaction_stacks",
            "is_instanced_stat": true,
            "use_stat_defs": true,
            "skip_effect_key_desc": true
        },
        {
            "effect_string": "vi_sassisifcation_offline_handler",
            "sassification_index": 0,
            "sassification_offline_mult": 0.3
        },
        {
            "effect_string": "buff_upgrade,10,22230",
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "post_process_expr": "floor(GetUpgradeStacks(22232, 0) / 50)",
            "total_title": "Catch and Release Gold Bonus",
            "show_stacks": false,
            "hide_stack_description": true,
            "show_stack_type": true,
            "show_bonus": true
        }
    ],
    "requirements": [],
    "graphic_id": 20470,
    "large_graphic_id": 20462,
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

# Specialisations

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Specialisation: Bless Their Hearts** (Guess)
> Evil Champions also benefit from A Good Example's damage increase and the effect is increased by 100%.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3227,
    "flavour_text": "",
    "description": {
        "desc": "Evil Champions also benefit from A Good Example's damage increase and the effect is increased by $amount___3%."
    },
    "effect_keys": [
        {
            "off_when_benched": true,
            "effect_string": "change_upgrade_data,22229,1",
            "data": {
                "filter_targets": [
                    {
                        "type": "by_tags",
                        "tags": "evil|geneutral"
                    }
                ]
            }
        },
        {
            "off_when_benched": true,
            "effect_string": "just_for_stacks",
            "stack_func": "per_hero_attribute",
            "per_hero_expr": "HasTag(`evil`)"
        },
        {
            "off_when_benched": true,
            "effect_string": "buff_upgrade,100,22229,1"
        }
    ],
    "requirements": [],
    "graphic_id": 0,
    "large_graphic_id": 0,
    "properties": {
        "is_formation_ability": true,
        "owner_use_outgoing_description": true,
        "formation_circle_icon": false,
        "spec_option_post_apply_info": "Evil Champions in Formation: $num_stacks___2",
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "default_bonus_index": 2
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Specialisation: Positive Reinforcement** (Guess)
> Good Champions also benefit from A Good Example's damage increase and the effect is increased by 100%.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3228,
    "flavour_text": "",
    "description": {
        "desc": "Good Champions also benefit from A Good Example's damage increase and the effect is increased by $amount___3%."
    },
    "effect_keys": [
        {
            "off_when_benched": true,
            "effect_string": "change_upgrade_data,22229,1",
            "data": {
                "filter_targets": [
                    {
                        "type": "by_tags",
                        "tags": "good|geneutral"
                    }
                ]
            }
        },
        {
            "off_when_benched": true,
            "effect_string": "just_for_stacks",
            "stack_func": "per_hero_attribute",
            "per_hero_expr": "HasTag(`good`)"
        },
        {
            "off_when_benched": true,
            "effect_string": "buff_upgrade,100,22229,1"
        }
    ],
    "requirements": [],
    "graphic_id": 0,
    "large_graphic_id": 0,
    "properties": {
        "is_formation_ability": true,
        "owner_use_outgoing_description": true,
        "formation_circle_icon": false,
        "spec_option_post_apply_info": "Good Champions in Formation: $num_stacks___2",
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "default_bonus_index": 2
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Specialisation: A Nudge In The Right Direction** (Guess)
> Increases the effect of A Good Example by 400%.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3229,
    "flavour_text": "",
    "description": {
        "desc": "Increases the effect of A Good Example by $(amount)%."
    },
    "effect_keys": [
        {
            "off_when_benched": true,
            "effect_string": "buff_upgrade,400,22229,1"
        },
        {
            "off_when_benched": true,
            "effect_string": "just_for_stacks",
            "stack_func": "per_hero_attribute",
            "per_hero_expr": "HasTag(`geneutral`)"
        }
    ],
    "requirements": [],
    "graphic_id": 0,
    "large_graphic_id": 0,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": false,
        "spec_option_post_apply_info": "Neutral Champions in Formation: $num_stacks___2",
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

# Adventures and Variants

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![The Missing Merchants (Vi) Icon](images/vi/2089.png) **Unlock Adventure: The Missing Merchants (Vi)** (Complete Area 50)
> Discover the fate of some merchants in the jungles of Chult.
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Timing is Everything Icon](images/vi/12892.png) **Variant 1: Timing is Everything** (Complete Area 75)
> Vi starts in the formation. She can be moved to other slots, but she can't be removed from the formation.  
> Vi's Arcane Cannon ultimate starts out unlocked.  
> All Champion Base Attack cooldown speeds are increased by 8 seconds.  
> If you activate Vi's second use of her Arcane Cannon ultimate in the last 5 seconds of the ultimate's duration, it's cooldown is immediately reset.  
> Getting to know Vi: Vi's ultimate has a second stage that you might lose if you forget to activate it. Learn how to get the most out of it!
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Time For a Good Hug Icon](images/vi/12893.png) **Variant 2: Time For a Good Hug** (Complete Area 125)
> Vi starts in the formation. She can't be moved or removed from the formation.  
> You can only use Neutral on good/evil axis and Evil Champions that have the DPS role, and you can only use Good Champions that have the Support role.  
> Getting to know Vi: Vi likes formations where you surround a neutral Champion with good ones. Figure out how to use it to your advantage!
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Double Our Efforts Icon](images/vi/12894.png) **Variant 3: Double Our Efforts** (Complete Area 175)
> Two Explorers join the formation. They deal no damage and can't be moved.  
> Good Champions deal no damage with their base attacks.  
> All non-boss area quest requirements are doubled, twice as many monsters spawn with each wave, and monsters drop half the amount of gold.
</div></div>

# Formation

<span class="formationBorder">
    <svg xmlns="http://www.w3.org/2000/svg" id="Vi" fill="#aaa" data-formationName="Vi" data-campaignName="Grand Revel" width="300" height="120"><circle cx="175" cy="65" r="15"/><circle cx="135" cy="45" r="15"/><circle cx="135" cy="85" r="15"/><circle cx="95" cy="25" r="15"/><circle cx="95" cy="65" r="15"/><circle cx="95" cy="105" r="15"/><circle cx="55" cy="45" r="15"/><circle cx="55" cy="85" r="15"/><circle cx="15" cy="25" r="15"/><circle cx="15" cy="105" r="15"/><text x="205" y="25" fill="#dcdcdc" font-size="25" font-family="Arial" font-weight="bold">Vi</text><text x="205" y="65" fill="#dcdcdc" font-size="15" font-family="Arial" font-weight="bold">Grand Revel</text></svg>
</span>

[Back to Top](#top)

*Last Modified: {{ site.time }}*