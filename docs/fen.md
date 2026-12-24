[Back to Main](index.md)

<span class="championPortraitsRow">
    <span class="championPortraitsColumn">
        <span class="championPortraitsImage">
            ![PC Portrait for Fen](images/fen/portrait.png)
        </span>
        <span>
            Portrait
        </span>
    </span>
</span>

# Fen

Fen is a Drow Dhampir Warlock with a touch of mischief and sneakiness. She's loyal to those she cares for, a fearsome opponent for those who have earned her hate. Above all else, everything she's done has been for Isolde's freedom. Now she needs a new purpose to fight for, and maybe she can find it among the Society.

# Changes

Fen will be a reworked champion in the Grand Revel event on 3 February 2027.

Only abilities that have seen some changes will be displayed here - and be aware that there's a lot of guesswork involved. Some abilities may not have names - some may have the *wrong* names - or specialisations might not be marked as such - etc.. Focus on the effect data itself.

Please do me a favour and don't get all melodramatic about what you find here. I - and CNE - don't appreciate it. These are spoilers and will almost certainly change before release - likely multiple times. That and we don't have access to any upgrade data prior to release. Making assumptions on how the champions will turn out based on this information would be premature.

# Abilities

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Mischievous, but Dangerous** (Guess)
> Fen increases the damage of all Champions in her column by 400%.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3231,
    "flavour_text": "",
    "description": {
        "desc": "$(source_hero) increases the damage of all Champions in her column by $(amount)%."
    },
    "effect_keys": [
        {
            "effect_string": "hero_dps_multiplier_mult,400",
            "targets": [
                "col"
            ]
        }
    ],
    "requirements": "",
    "graphic_id": 17458,
    "large_graphic_id": 17454,
    "properties": {
        "is_formation_ability": true,
        "owner_use_outgoing_description": true
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Warlock Pact** (Guess)
> Fen reduces the normal attack speed of all Warlocks in the formation by 0.1 seconds for each point of Wisdom an adjacent Champion has above 10. For every 0.5 second reduction achieved, the effect of Mischievous, but Dangerous is increased by 400%, stacking multiplicatively.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3232,
    "flavour_text": "",
    "description": {
        "desc": "$(source_hero) reduces the normal attack speed of all Warlocks in the formation by $(seconds_plural amount) for each point of Wisdom an adjacent Champion has above $(subtract_from_stat___2). For every 0.5 second reduction achieved, the effect of Mischievous, but Dangerous is increased by $amount___3%, stacking multiplicatively."
    },
    "effect_keys": [
        {
            "effect_string": "reduce_attack_cooldown,0.1",
            "stacks_on_trigger": "will_stack_manually",
            "targets": [
                "all"
            ],
            "filter_targets": [
                {
                    "type": "by_tags",
                    "tags": "warlock"
                }
            ],
            "stacks_multiply": false,
            "show_bonus": true,
            "amount_updated_listeners": [
                "slot_changed",
                "hero_tags_changed"
            ]
        },
        {
            "effect_string": "fen_warlock_pack",
            "stat": "wis",
            "count_on": "adj",
            "subtract_from_stat": 10,
            "show_bonus": false,
            "skip_effect_key_desc": true,
            "overlay": {
                "manual_graphic": "fen_warlock_pack",
                "y": -40
            }
        },
        {
            "effect_string": "buff_upgrade,400,22239",
            "off_when_benched": true,
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "post_process_expr": "GetUpgradeAmount(22240,0) / 0.5",
            "show_bonus": true,
            "total_title": "Mischievous, but Dangerous Buff",
            "amount_updated_listeners": [
                "slot_changed"
            ]
        }
    ],
    "requirements": "",
    "graphic_id": 17460,
    "large_graphic_id": 17456,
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
**I've Got You, Friends** (Guess)
> Fen gains a Friends stack for each Champion in the formation that is a member of the Black Dice Society, and an additional stack for each Champion in the formation with a WIS score of 15 or higher. For each Friends stack, the effect of Mischievous but Dangerous is increased by 100%, stacking multiplicatively.

<span style="font-size:1.2em;">ⓘ</span> *Note: This ability has a prestack component.*
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3233,
    "flavour_text": "",
    "description": {
        "desc": "Fen gains a Friends stack for each Champion in the formation that is a member of the Black Dice Society, and an additional stack for each Champion in the formation with a WIS score of 15 or higher. For each Friends stack, the effect of Mischievous but Dangerous is increased by $amount%, stacking multiplicatively."
    },
    "effect_keys": [
        {
            "effect_string": "pre_stack,100",
            "skip_effect_key_desc": true
        },
        {
            "off_when_benched": true,
            "effect_string": "buff_upgrade,100,22239,0",
            "amount_expr": "upgrade_amount(22241,0)",
            "stack_title": "Friends Stacks",
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "per_hero_expr": "as_int(HasTag(`blackdicesociety`)) + as_int(GetStat(`wis`) >= 15)",
            "post_process_expr": "input + GetUpgradeStacks(22248,0) + GetUpgradeStacks(22249,0) + GetUpgradeStacks(22250,0)",
            "amount_updated_listeners": [
                "slot_changed",
                "hero_tags_changed",
                "ability_score_changed"
            ],
            "show_bonus": true
        }
    ],
    "requirements": "",
    "graphic_id": 17457,
    "large_graphic_id": 17453,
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
**Shadows of the Underdark** (Guess)
> Fen imbues her blade with eldritch energy, increasing the effect of $(upgrade_name id) by 100% and causing her normal attack to deal an additional 5 seconds of BUD based damage with each hit.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3234,
    "flavour_text": "",
    "description": {
        "desc": "$(source_hero) imbues her blade with eldritch energy, increasing the effect of $(upgrade_name id) by $(amount)% and causing her normal attack to deal an additional 5 seconds of BUD based damage with each hit."
    },
    "effect_keys": [
        {
            "effect_string": "buff_upgrade,100,22239",
            "off_when_benched": true
        },
        {
            "effect_string": "animation_synced_overlay,17499",
            "off_when_benched": true,
            "skin_property_prefix": "spec_1_overlay"
        },
        {
            "effect_string": "change_base_attack,584"
        }
    ],
    "requirements": "",
    "graphic_id": 0,
    "large_graphic_id": 0,
    "properties": {
        "is_formation_ability": true,
        "owner_use_outgoing_description": true,
        "type": "upgrade",
        "formation_circle_icon": false,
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
**Specialisation: Friends With Bad People** (Guess)
> Fen's I've Got You, Friends gains an additional Friends stack for each Evil Champion in the formation.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3235,
    "flavour_text": "",
    "description": {
        "desc": "Fen's I've Got You, Friends gains an additional Friends stack for each Evil Champion in the formation."
    },
    "effect_keys": [
        {
            "off_when_benched": true,
            "effect_string": "additional_friends_stacks,0",
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "per_hero_expr": "HasTag(`evil`)",
            "show_stacks": true,
            "show_bonus": false,
            "amount_updated_listeners": [
                "slot_changed",
                "hero_tags_changed"
            ]
        }
    ],
    "requirements": [],
    "graphic_id": 0,
    "large_graphic_id": 0,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": false,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "spec_option_post_apply_info": "Evil Champions: $num_stacks",
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Specialisation: Friends With Old People** (Guess)
> Fen's I've Got You, Friends gains an additional Friends stack for each Champion in the formation who is 100 years old or older.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3236,
    "flavour_text": "",
    "description": {
        "desc": "Fen's I've Got You, Friends gains an additional Friends stack for each Champion in the formation who is 100 years old or older."
    },
    "effect_keys": [
        {
            "off_when_benched": true,
            "effect_string": "additional_friends_stacks,0",
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "per_hero_expr": "age >= 100",
            "show_stacks": true,
            "show_bonus": false,
            "amount_updated_listeners": [
                "slot_changed",
                "hero_age_changed"
            ]
        }
    ],
    "requirements": [],
    "graphic_id": 0,
    "large_graphic_id": 0,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": false,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "spec_option_post_apply_info": "Old Champions: $num_stacks",
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Specialisation: Friends With Sly People** (Guess)
> Fen's I've Got You, Friends gains an additional Friends stack for each Rogue or Bard Champion in the formation.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3237,
    "flavour_text": "",
    "description": {
        "desc": "Fen's I've Got You, Friends gains an additional Friends stack for each Rogue or Bard Champion in the formation."
    },
    "effect_keys": [
        {
            "off_when_benched": true,
            "effect_string": "additional_friends_stacks,0",
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "per_hero_expr": "HasTag(`rogue`) || HasTag(`bard`)",
            "show_stacks": true,
            "show_bonus": false,
            "amount_updated_listeners": [
                "slot_changed",
                "hero_tags_changed"
            ]
        }
    ],
    "requirements": [],
    "graphic_id": 0,
    "large_graphic_id": 0,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": false,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "spec_option_post_apply_info": "Rogue/Bard Champions: $num_stacks",
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

# Adventures and Variants

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Deadwinter Day (Fen) Icon](images/fen/2003.png) **Unlock Adventure: Deadwinter Day (Fen)** (Complete Area 50)
> Patrol the outskirts of Longsaddle on Deadwinter Day.
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Mirtwinter Day Icon](images/fen/17464.png) **Variant 1: Mirtwinter Day** (Complete Area 75)
> Fen joins the formation. She can be moved, but not removed.  
> Mirt joins the formation. Only Champions in Mirt's column can deal damage.  
> Getting to know Fen:  Fen increases the damage of all Champions in her column, including herself.
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![The Wise and the Warlocks Icon](images/fen/17465.png) **Variant 2: The Wise and the Warlocks** (Complete Area 125)
> Fen joins the formation. She can be moved, but not removed.  
> Vajra and redeemed Zariel join the formation. They're here for moral support.  
> You may only use Warlocks, Black Dice Society Champions, or Champions with WIS 15+.  
> Getting to Know Fen: Surround Fen with Champions that have high Wisdom scores to make her (and other Warlocks) attack faster!
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Oh Great, More Mist! Icon](images/fen/17466.png) **Variant 3: Oh Great, More Mist!** (Complete Area 175)
> Fen joins the formation. She can be moved, but not removed.  
> The weather is foggy.  
> You can't use Champions with ranged attacks, except for Desmond.  
> 1-2 zombies spawn with each wave. They don't drop gold nor count towards quest progress.  
> Strahd spawns as a second boss in each boss area. He must also be defeated to progress.  
> Getting to Know Fen: Now that you've unlocked her, you can use Fen to speed up your progress in Patron challenges!
</div></div>

# Formation

<span class="formationBorder">
    <svg xmlns="http://www.w3.org/2000/svg" id="Fen" fill="#aaa" data-formationName="Fen" data-campaignName="Grand Revel" width="300" height="160"><circle cx="175" cy="105" r="15"/><circle cx="135" cy="85" r="15"/><circle cx="135" cy="125" r="15"/><circle cx="95" cy="25" r="15"/><circle cx="95" cy="65" r="15"/><circle cx="95" cy="105" r="15"/><circle cx="95" cy="145" r="15"/><circle cx="55" cy="85" r="15"/><circle cx="55" cy="125" r="15"/><circle cx="15" cy="105" r="15"/><text x="205" y="25" fill="#dcdcdc" font-size="25" font-family="Arial" font-weight="bold">Fen</text><text x="205" y="65" fill="#dcdcdc" font-size="15" font-family="Arial" font-weight="bold">Grand Revel</text></svg>
</span>

[Back to Top](#top)

*Last Modified: {{ site.time }}*