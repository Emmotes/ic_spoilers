[Back to Main](index.md)

<span class="championPortraitsRow">
    <span class="championPortraitsColumn">
        <span class="championPortraitsImage">
            ![PC Portrait for Paultin](images/paultin/portrait.png)
        </span>
        <span>
            Portrait
        </span>
    </span>
</span>

# Paultin

Paultin and his 'son' Simon (AKA Murderbot) have been adventuring as part of the Waffle Crew for many years. Paultin is a wise-cracking adventurer who is more at home at a tavern than anywhere else. He cares deeply for those he considers his friends and will leap into action if anyone hurts them.

# Changes

Paultin will be a reworked champion in the Grand Revel event on 3 February 2027.

Only abilities that have seen some changes will be displayed here - and be aware that there's a lot of guesswork involved. Some abilities may not have names - some may have the *wrong* names - or specialisations might not be marked as such - etc.. Focus on the effect data itself.

Please do me a favour and don't get all melodramatic about what you find here. I - and CNE - don't appreciate it. These are spoilers and will almost certainly change before release - likely multiple times. That and we don't have access to any upgrade data prior to release. Making assumptions on how the champions will turn out based on this information would be premature.

# Abilities

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Lucky** (Guess)
> Paultin increases the party's gold find by 100% for each Champion adjacent to them, stacking multiplicatively.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3215,
    "flavour_text": "",
    "description": {
        "desc": "$source increases the party's gold find by $(not_buffed amount)% for each Champion adjacent to them, stacking multiplicatively."
    },
    "effect_keys": [
        {
            "off_when_benched": true,
            "effect_string": "gold_multiplier_mult,100",
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "per_hero_targets": [
                "adj"
            ],
            "per_hero_expr": "true",
            "show_bonus": true,
            "amount_updated_listeners": [
                "slot_changed"
            ]
        }
    ],
    "requirements": [],
    "graphic_id": 4850,
    "large_graphic_id": 0,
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
**Magical Secrets** (Guess)
> Paultin gains one stack of Magical Secrets for each Champion adjacent to him. The damage of Champions not adjacent to Paultin is increased by 100% for each Magical Secrets stack, stacking multiplicatively.

<span style="font-size:1.2em;">ⓘ</span> *Note: This ability has a prestack component.*
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3216,
    "flavour_text": "",
    "description": {
        "desc": "Paultin gains one stack of Magical Secrets for each Champion adjacent to him. The damage of Champions not adjacent to Paultin is increased by $amount% for each Magical Secrets stack, stacking multiplicatively."
    },
    "effect_keys": [
        {
            "effect_string": "pre_stack,100",
            "skip_effect_key_desc": true
        },
        {
            "off_when_benched": true,
            "effect_string": "hero_dps_multiplier_mult,100",
            "amount_expr": "upgrade_amount(22220,0)",
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "targets": [
                "non_adj"
            ],
            "per_hero_targets": [
                "adj"
            ],
            "per_hero_expr": "true",
            "post_process_expr": "input * max(GetUpgradeStacks(22221,0), 1)",
            "stack_title": "Magical Secrets",
            "show_bonus": true,
            "amount_updated_listeners": [
                "late_slot_changed"
            ]
        }
    ],
    "requirements": [],
    "graphic_id": 4851,
    "large_graphic_id": 0,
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
**Edgy** (Guess)
> Triple the number of stacks of Magical Secrets Paultin has if he is on the edge of the formation.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3217,
    "flavour_text": "",
    "description": {
        "desc": "Triple the number of stacks of Magical Secrets Paultin has if he is on the edge of the formation."
    },
    "effect_keys": [
        {
            "effect_string": "do_nothing,0",
            "off_when_benched": true,
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "per_hero_targets": [
                "self_slot"
            ],
            "per_hero_expr": "is_at_edge_slot * 3",
            "amount_updated_listeners": [
                "slot_changed"
            ],
            "show_bonus": false
        }
    ],
    "requirements": [],
    "graphic_id": 4849,
    "large_graphic_id": 0,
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
**Unknown** (Guess)
> Increases the effect of Lucky by 100% for each stack of Magical Secrets that Paultin has, stacking multiplicatively.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3219,
    "flavour_text": "",
    "description": {
        "desc": "Increases the effect of Lucky by $(not_buffed amount)% for each stack of Magical Secrets that Paultin has, stacking multiplicatively."
    },
    "effect_keys": [
        {
            "off_when_benched": true,
            "effect_string": "buff_upgrade,100,22219",
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "post_process_expr": "GetUpgradeStacks(22220,1)",
            "stack_title": "Magical Secrets",
            "show_bonus": true,
            "amount_updated_listeners": [
                "slot_changed",
                "stacks_changed"
            ],
            "changing_stack_upgade_ids": [
                22220
            ]
        }
    ],
    "requirements": [],
    "graphic_id": 4851,
    "large_graphic_id": 0,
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
**Unknown** (Guess)
> Increases the effect of Magical Secrets by 100% of the total gold find bonus being provided by Lucky.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3220,
    "flavour_text": "",
    "description": {
        "desc": "Increases the effect of Magical Secrets by $(amount)% of the total gold find bonus being provided by Lucky."
    },
    "effect_keys": [
        {
            "effect_string": "base_amount,100",
            "skip_effect_key_desc": true
        },
        {
            "off_when_benched": true,
            "effect_string": "buff_upgrade,0,22220,1",
            "amount_func": "by_expr",
            "amount_by_expr": "(GetUpgradeAmount(22224,0) / 100) * GetUpgradeAmount(22219,0)",
            "listen_for_computed_changes": true,
            "hide_stack_description": true,
            "show_stack_type": false,
            "show_bonus": true,
            "amount_updated_listeners": [
                "slot_changed"
            ]
        }
    ],
    "requirements": [],
    "graphic_id": 4851,
    "large_graphic_id": 0,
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

# Specialisations

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Specialisation: Stronger Together** (Guess)
> Increase the effect of Magical Secrets by 100% for each member of the Wafflecrew, C-Team, or Acquisitions Incorporated in the formation, stacking multiplicatively.

<span style="font-size:1.2em;">ⓘ</span> *Note: This ability has a prestack component.*
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3221,
    "flavour_text": "",
    "description": {
        "desc": "Increase the effect of Magical Secrets by $amount% for each member of the Wafflecrew, C-Team, or Acquisitions Incorporated in the formation, stacking multiplicatively."
    },
    "effect_keys": [
        {
            "effect_string": "pre_stack,100",
            "skip_effect_key_desc": true
        },
        {
            "off_when_benched": true,
            "effect_string": "buff_upgrade,100,22220,1",
            "amount_expr": "upgrade_amount(22225,0)",
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "per_hero_expr": "HasTag(`wafflecrew`) || HasTag(`acqinc`) || HasTag(`cteam`)",
            "show_bonus": true,
            "amount_updated_listeners": [
                "slot_changed",
                "hero_tags_changed"
            ]
        }
    ],
    "requirements": [],
    "graphic_id": 4851,
    "large_graphic_id": 0,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": false,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "spec_option_post_apply_info": "Affiliated Champions: $num_stacks___2",
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Specialisation: Play That Tune** (Guess)
> Increase the effect of Magical Secrets by 100% for each Bard or Champion with a CHA score of 16 or higher in the formation, stacking multiplicatively.

<span style="font-size:1.2em;">ⓘ</span> *Note: This ability has a prestack component.*
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3222,
    "flavour_text": "",
    "description": {
        "desc": "Increase the effect of Magical Secrets by $amount% for each Bard or Champion with a CHA score of 16 or higher in the formation, stacking multiplicatively."
    },
    "effect_keys": [
        {
            "effect_string": "pre_stack,100",
            "skip_effect_key_desc": true
        },
        {
            "off_when_benched": true,
            "effect_string": "buff_upgrade,100,22220,1",
            "amount_expr": "upgrade_amount(22226,0)",
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "per_hero_expr": "GetStat(`cha`) >= 16 || HasTag(`bard`)",
            "show_bonus": true,
            "amount_updated_listeners": [
                "slot_changed",
                "hero_tags_changed"
            ]
        }
    ],
    "requirements": [],
    "graphic_id": 4851,
    "large_graphic_id": 0,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": false,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "spec_option_post_apply_info": "Qualified Champions: $num_stacks___2",
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
**Specialisation: Simons Dream** (Guess)
> Increase the effect of Magical Secrets by 100% for each non-Good Champion in the formation, stacking multiplicatively.

<span style="font-size:1.2em;">ⓘ</span> *Note: This ability has a prestack component.*
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 3223,
    "flavour_text": "",
    "description": {
        "desc": "Increase the effect of Magical Secrets by $amount% for each non-Good Champion in the formation, stacking multiplicatively."
    },
    "effect_keys": [
        {
            "effect_string": "pre_stack,100",
            "skip_effect_key_desc": true
        },
        {
            "off_when_benched": true,
            "effect_string": "buff_upgrade,100,22220,1",
            "amount_expr": "upgrade_amount(22227,0)",
            "amount_func": "mult",
            "stack_func": "per_hero_attribute",
            "per_hero_expr": "!HasTag(`good`)",
            "show_bonus": true,
            "amount_updated_listeners": [
                "slot_changed",
                "hero_tags_changed"
            ]
        }
    ],
    "requirements": [],
    "graphic_id": 4851,
    "large_graphic_id": 0,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": false,
        "owner_use_outgoing_description": true,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "spec_option_post_apply_info": "Non-Good Champions: $num_stacks___2",
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

# Adventures and Variants

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![The Missing Merchants (Paultin) Icon](images/paultin/2089.png) **Unlock Adventure: The Missing Merchants (Paultin)** (Complete Area 50)
> Discover the fate of some merchants in the jungles of Chult.
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Flowers for Nanny Pu-pu Icon](images/paultin/4834.png) **Variant 1: Flowers for Nanny Pu-pu** (Complete Area 75)
> Four slots in the formation are taken up by a magical shipment of flowers.
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Grand Revel Rock Band Icon](images/paultin/4835.png) **Variant 2: Grand Revel Rock Band** (Complete Area 125)
> Only Bards or Champions with a CHA score of 15 or higher can be used. Paultin starts the adventure unlocked and in the formation.
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Love Hurts Icon](images/paultin/4836.png) **Variant 3: Love Hurts** (Complete Area 175)
> Hordes of adoring fans attack the formation, each with a unique and annoying ability.
</div></div>

# Formation

<span class="formationBorder">
    <svg xmlns="http://www.w3.org/2000/svg" id="Paultin" fill="#aaa" data-formationName="Paultin" data-campaignName="Grand Revel" width="260" height="140"><circle cx="135" cy="65" r="15"/><circle cx="135" cy="105" r="15"/><circle cx="95" cy="45" r="15"/><circle cx="95" cy="85" r="15"/><circle cx="95" cy="125" r="15"/><circle cx="55" cy="25" r="15"/><circle cx="55" cy="65" r="15"/><circle cx="55" cy="105" r="15"/><circle cx="15" cy="45" r="15"/><circle cx="15" cy="85" r="15"/><text x="165" y="25" fill="#dcdcdc" font-size="25" font-family="Arial" font-weight="bold">Paultin</text><text x="165" y="65" fill="#dcdcdc" font-size="15" font-family="Arial" font-weight="bold">Grand Revel</text></svg>
</span>

[Back to Top](#top)

*Last Modified: {{ site.time }}*