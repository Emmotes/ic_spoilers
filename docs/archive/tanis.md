[Back to Main](index.md)

<span class="championPortraitsRow">
    <span class="championPortraitsColumn">
        <span class="championPortraitsImage">
            ![PC Portrait for Tanis](images/tanis/portrait.png)
        </span>
        <span>
            Portrait
        </span>
    </span>
    <span class="championPortraitsColumn">
        <span class="championPortraitsImage">
            ![Model WebP of Tanis](images/tanis/model.webp)
        </span>
        <span>
            Model
        </span>
    </span>
</span>

# Tanis

Tanis is the wise and compassionate leader of the Heroes of the Lance, who trust in his ability to analyze a situation and take command. He is a warrior who disdains violence, yet is thrust into the war against Takhisis, the Dragon Queen. A confident but conflicted adventurer of many talents, Tanis is torn between two loves, two bloodlines, and the need to find himself.

# Basic Information

Tanis will be a new champion in the Simril event on 2 December 2026.

<span class="champStatsTableGrid">
  <span>**Seat**:</span>
  <span>10</span>
  <span>**Stat**</span>
  <span>**Value**</span>
  <span>**Day 1 Trials**</span>
  <span>**Patrons**</span>
  <span>**Skylla Patrons**</span>
  <span>**Species**:</span>
  <span>Half-Elf</span>
  <span>**Strength**:</span>
  <span>16</span>
  <span>Yes</span>
  <span>Mirt</span>
  <span>Mirt</span>
  <span>**Class**:</span>
  <span>Fighter</span>
  <span>**Dexterity**:</span>
  <span>17</span>
  <span>Yes</span>
  <span>Vajra (with Feat)</span>
  <span>-</span>
  <span>**Roles**:</span>
  <span>Support</span>
  <span>**Constitution**:</span>
  <span>12</span>
  <span>Yes</span>
  <span>Strahd (with Feat)</span>
  <span>Strahd</span>
  <span>**Age**:</span>
  <span>102</span>
  <span>**Intelligence**:</span>
  <span>12</span>
  <span>Yes</span>
  <span>Zariel</span>
  <span>Zariel</span>
  <span>**Gender**:</span>
  <span>Male</span>
  <span>**Wisdom**:</span>
  <span>13</span>
  <span>Yes</span>
  <span>Elminster</span>
  <span>Elminster</span>
  <span>**Alignment**:</span>
  <span>Neutral Good</span>
  <span>**Charisma**:</span>
  <span>15</span>
  <span>Yes</span>
  <span>&nbsp;</span>
  <span></span>
  <span>**Affiliation**:</span>
  <span>Heroes of the Lance</span>
  <span>**Total**:</span>
  <span>85</span>
  <span>&nbsp;</span>
  <span style="justify-content:flex-end;padding-right:6px;">Champion ID:</span>
  <span>182</span>
</span>

# Formation

<span class="formationBorder">
    <svg xmlns="http://www.w3.org/2000/svg" id="Tanis" fill="#aaa" data-formationName="Tanis" data-campaignName="Simril" width="275" height="120"><circle cx="175" cy="25" r="15"/><circle cx="175" cy="105" r="15"/><circle cx="135" cy="45" r="15"/><circle cx="135" cy="85" r="15"/><circle cx="95" cy="25" r="15"/><circle cx="95" cy="65" r="15"/><circle cx="95" cy="105" r="15"/><circle cx="55" cy="45" r="15"/><circle cx="55" cy="85" r="15"/><circle cx="15" cy="65" r="15"/><text x="205" y="25" fill="#dcdcdc" font-size="25" font-family="Arial" font-weight="bold">Tanis</text><text x="205" y="65" fill="#dcdcdc" font-size="15" font-family="Arial" font-weight="bold">Simril</text></svg>
</span>

# Attacks

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Ranged Icon](images/general/icon_ranged.png) ![Melee Icon](images/general/icon_melee.png) **Base Attack: Rapid Shot** (Ranged / Melee)
> Tanis shoots two arrows at the nearest enemy in quick succession, dealing two hits.  
> Cooldown: 5.5s (Cap 1.375s)
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 1011,
    "name": "Rapid Shot",
    "description": "Tanis shoots two arrows at the nearest enemy in quick succession, dealing two hits.",
    "long_description": "",
    "graphic_id": 0,
    "target": "front",
    "num_targets": 1,
    "aoe_radius": 0,
    "damage_modifier": 1,
    "cooldown": 5.5,
    "animations": [
        {
            "type": "ranged_attack",
            "projectile": "arrow",
            "animation_sequence_name": "attack_b",
            "shoot_frame": 10,
            "projectile_delay_no_pause": 0.18,
            "projectile_count": 2,
            "projectile_speed": 800,
            "projectile_graphic_id": 5946,
            "shoot_offset_x": 45,
            "shoot_offset_y": -25,
            "hold_shoot_frame": false,
            "change_attack_by_target_distance": {
                "near_attack_id": 1010,
                "far_attack_id": 1011
            }
        }
    ],
    "tags": [
        "melee",
        "ranged"
    ],
    "damage_types": [
        "ranged",
        "melee"
    ]
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![For Krynn! Icon](images/tanis/icon_forkrynn.png) **Ultimate Attack: For Krynn!** (Level: 0)
> Tanis rallies his fellow Champions to deal an additional BUD-based hit with their next attack.  
> Cooldown: 180s (Cap 45s)
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 1012,
    "name": "For Krynn!",
    "description": "Tanis rallies his fellow Champions to deal an additional hit with their next attack.",
    "long_description": "Tanis rallies his fellow Champions to deal an additional BUD-based hit with their next attack.",
    "graphic_id": 31596,
    "target": "none",
    "num_targets": 1,
    "aoe_radius": 0,
    "damage_modifier": 0.03,
    "cooldown": 180,
    "animations": [
        {
            "type": "ultimate_attack",
            "ultimate": "tanis",
            "animation_sequence_name": "ultimate",
            "no_damage_display": true
        }
    ],
    "tags": [
        "melee",
        "ultimate"
    ],
    "damage_types": [
        "melee"
    ]
}
</pre>
</p>
</details>
</div></div>

# Abilities

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Heart in Conflict Icon](images/tanis/icon_heartinconflict.png) **Heart in Conflict** (Level: 0)
> Tanis may be used in any adventure or variant if Kitiara is already in the formation, even if the variant restrictions would forbid it. Likewise, when Tanis is already in the formation, Laurana may always be used.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 21567,
    "hero_id": 182,
    "required_level": 0,
    "required_upgrade_id": 0,
    "upgrade_type": "unlock_ability",
    "effect": "effect_def,3095",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": "Heart in Conflict"
}
{
    "id": 3095,
    "flavour_text": "",
    "description": {
        "desc": "Tanis may be used in any adventure or variant if Kitiara is already in the formation, even if the variant restrictions would forbid it. Likewise, when Tanis is already in the formation, Laurana may always be used."
    },
    "effect_keys": [
        {
            "effect_string": "do_nothing",
            "off_when_benched": false,
            "skip_effect_key_desc": false,
            "dev_note": "this FA exists to show the description of this ability while Tanis is benched, without allowing Laurana in. effect #3031 and #3039 are the real effects."
        }
    ],
    "requirements": "",
    "graphic_id": 31590,
    "large_graphic_id": 31589,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": false,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "show_incoming": false,
        "retain_on_slot_changed": true
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Well-Rounded Icon](images/tanis/icon_wellrounded.png) **Well-Rounded** (Level: 60)
> Tanis increases the effect of his Two Worlds Specialization by 100% for each unique Role that is present in your formation.

<span style="font-size:1.2em;">ⓘ</span> *Note: This ability is prestack.*
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 21571,
    "hero_id": 182,
    "required_level": 60,
    "required_upgrade_id": 0,
    "upgrade_type": "unlock_ability",
    "effect": "effect_def,3035",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": "Well-Rounded",
    "tip_text": "Tanis relies on coordinating the many varied talents of his allies to tackle any issue."
}
{
    "id": 3035,
    "flavour_text": "",
    "description": {
        "desc": "Tanis increases the effect of his Two Worlds Specialization by $amount% for each unique Role that is present in your formation."
    },
    "effect_keys": [
        {
            "effect_string": "pre_stack,100"
        },
        {
            "effect_string": "buff_upgrades,0,21568,21569,21570,0",
            "off_when_benched": true,
            "amount_expr": "upgrade_amount(21571,0)",
            "amount_func": "mult",
            "stack_func": "per_unique_role",
            "stack_title": "Unique Roles",
            "show_bonus": true,
            "amount_updated_listeners": [
                "slot_changed",
                "hero_tags_changed"
            ]
        }
    ],
    "requirements": "",
    "graphic_id": 31588,
    "large_graphic_id": 31586,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": false,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "retain_on_slot_changed": true,
        "default_bonus_index": 0,
        "owner_use_outgoing_description": true
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Focused Effort Icon](images/tanis/icon_focusedeffort.png) **Focused Effort** (Level: 90)
> Tanis increases the effect of his Two Worlds Specialization by 100% for each Champion with the non-Support Role that is most popular in your formation.

<span style="font-size:1.2em;">ⓘ</span> *Note: This ability is prestack.*
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 21572,
    "hero_id": 182,
    "required_level": 90,
    "required_upgrade_id": 0,
    "upgrade_type": "unlock_ability",
    "effect": "effect_def,3036",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": "Focused Effort",
    "tip_text": "Tanis knows when to lead his allies in a concerted effort to deal with bigger problems."
}
{
    "id": 3036,
    "flavour_text": "",
    "description": {
        "desc": "Tanis increases the effect of his Two Worlds Specialization by $amount% for each Champion with the non-Support Role that is most popular in your formation.",
        "post": {
            "conditions": [
                {
                    "condition": "not static_desc",
                    "desc": "^^Most Common Non-Support Role(s): $(most_common_non_support_role)"
                }
            ]
        }
    },
    "effect_keys": [
        {
            "effect_string": "pre_stack,100"
        },
        {
            "effect_string": "buff_upgrades,0,21568,21569,21570,0",
            "off_when_benched": true,
            "amount_expr": "upgrade_amount(21572,0)",
            "amount_func": "mult",
            "stack_func": "per_most_common_non_support_role",
            "show_bonus": true,
            "amount_updated_listeners": [
                "slot_changed",
                "hero_tags_changed"
            ]
        }
    ],
    "requirements": "",
    "graphic_id": 31587,
    "large_graphic_id": 31585,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": false,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "retain_on_slot_changed": true,
        "owner_use_outgoing_description": true,
        "default_bonus_index": 0
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![For Krynn! Icon](images/tanis/icon_forkrynn.png) **For Krynn!** (Level: 150)
> Tanis raises his sword high in the air and rallies his fellow formation members. All other Champions deal an additional hit on all enemies they hit with their next 1012 base attack(s). These additional hits deal 1012 seconds worth of BUD-based damage.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 21575,
    "hero_id": 182,
    "required_level": 150,
    "required_upgrade_id": 0,
    "upgrade_type": "unlock_ultimate",
    "effect": "effect_def,3072",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": "For Krynn!"
}
{
    "id": 3072,
    "flavour_text": "",
    "description": {
        "desc": "Tanis raises his sword high in the air and rallies his fellow formation members. All other Champions deal an additional hit on all enemies they hit with their next $attack_count base attack(s). These additional hits deal $seconds_of_bud seconds worth of BUD-based damage."
    },
    "effect_keys": [
        {
            "effect_string": "set_ultimate_attack,1012"
        },
        {
            "off_when_benched": true,
            "effect_string": "tanis_for_krynn",
            "attack_count": 1,
            "seconds_of_bud": 15,
            "overlay_graphic_id": 31578
        }
    ],
    "requirements": "",
    "graphic_id": 31596,
    "large_graphic_id": 31596,
    "properties": {
        "is_formation_ability": true,
        "owner_use_outgoing_description": true,
        "retain_on_slot_changed": true,
        "formation_circle_icon": false
    }
}
</pre>
</p>
</details>
</div></div>

# Specialisations

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Two Worlds: Qualinost Icon](images/tanis/icon_twoworldsqualinost.png) **Two Worlds: Qualinost** (Level: 30)
> Tanis increases the damage of Champions in the tallest column in the formation by 100%. In the event that multiple columns are tied for the tallest, all qualifying columns are buffed.
<details><summary><em>Upgrade Data</em></summary>
<p>
<pre>
Upgrades:
       70: 100%
      110: 100%
      160: 100%
      210: 100%
      310: 100%
      420: 100%
      540: 100%
      680: 100%
      810: 100%
      950: 100%
    1,080: 100%
    1,220: 100%
    1,350: 100%
    1,490: 100%
    1,630: 100%
    1,770: 100%
    1,900: 100%
    2,040: 100%
    2,170: 100%
    2,310: 100%
    2,390: 100%

    Total Upgrade Bonus: 2.10e08%
</pre>
</p>
</details>
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 21568,
    "hero_id": 182,
    "required_level": 30,
    "required_upgrade_id": 0,
    "upgrade_type": "unlock_ability",
    "effect": "effect_def,3032",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": "Two Worlds: Qualinost",
    "specialization_name": "Two Worlds: Qualinost",
    "specialization_description": "Tanis identifies more with the long-lived Qualinesti elves of his homeland.",
    "specialization_graphic_id": 31593
}
{
    "id": 3032,
    "flavour_text": "",
    "description": {
        "desc": "Tanis increases the damage of Champions in the tallest column in the formation by $(amount)%. In the event that multiple columns are tied for the tallest, all qualifying columns are buffed."
    },
    "effect_keys": [
        {
            "effect_string": "hero_dps_multiplier_mult,100",
            "targets": [
                "tallest_column"
            ],
            "use_computed_amount_for_description": true,
            "off_when_benched": true,
            "description": "Unlocks Regis' Ruby Brilliance Ultimate Attack"
        }
    ],
    "requirements": "",
    "graphic_id": 31593,
    "large_graphic_id": 31593,
    "properties": {
        "is_formation_ability": true,
        "owner_use_outgoing_description": true,
        "formation_circle_icon": false,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "retain_on_slot_changed": true,
        "spec_option_post_apply_info": "Slots Targeted: $num_targets"
    }
}
{
    "id": 21576,
    "hero_id": 182,
    "required_level": 70,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21617,
    "hero_id": 182,
    "required_level": 110,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21619,
    "hero_id": 182,
    "required_level": 160,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21621,
    "hero_id": 182,
    "required_level": 210,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21624,
    "hero_id": 182,
    "required_level": 310,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21628,
    "hero_id": 182,
    "required_level": 420,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21631,
    "hero_id": 182,
    "required_level": 540,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21634,
    "hero_id": 182,
    "required_level": 680,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21637,
    "hero_id": 182,
    "required_level": 810,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21641,
    "hero_id": 182,
    "required_level": 950,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21643,
    "hero_id": 182,
    "required_level": 1080,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21647,
    "hero_id": 182,
    "required_level": 1220,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21649,
    "hero_id": 182,
    "required_level": 1350,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21652,
    "hero_id": 182,
    "required_level": 1490,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21656,
    "hero_id": 182,
    "required_level": 1630,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21657,
    "hero_id": 182,
    "required_level": 1770,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21660,
    "hero_id": 182,
    "required_level": 1900,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21662,
    "hero_id": 182,
    "required_level": 2040,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21664,
    "hero_id": 182,
    "required_level": 2170,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21667,
    "hero_id": 182,
    "required_level": 2310,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21670,
    "hero_id": 182,
    "required_level": 2390,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Two Worlds: Betwixt Icon](images/tanis/icon_twoworldsbetwixt.png) **Two Worlds: Betwixt** (Level: 30)
> Tanis increases the damage of Champions in his column in the formation by 100%.
<details><summary><em>Upgrade Data</em></summary>
<p>
<pre>
Upgrades:
       70: 100%
      110: 100%
      160: 100%
      210: 100%
      310: 100%
      420: 100%
      540: 100%
      680: 100%
      810: 100%
      950: 100%
    1,080: 100%
    1,220: 100%
    1,350: 100%
    1,490: 100%
    1,630: 100%
    1,770: 100%
    1,900: 100%
    2,040: 100%
    2,170: 100%
    2,310: 100%
    2,390: 100%

    Total Upgrade Bonus: 2.10e08%
</pre>
</p>
</details>
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 21569,
    "hero_id": 182,
    "required_level": 30,
    "required_upgrade_id": 0,
    "upgrade_type": "unlock_ability",
    "effect": "effect_def,3033",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": "Two Worlds: Betwixt",
    "specialization_name": "Two Worlds: Betwixt",
    "specialization_description": "Tanis struggles to favor either side of his heritage, and instead blazes his own trail.",
    "specialization_graphic_id": 31592
}
{
    "id": 3033,
    "flavour_text": "",
    "description": {
        "desc": "Tanis increases the damage of Champions in his column in the formation by $(amount)%."
    },
    "effect_keys": [
        {
            "effect_string": "hero_dps_multiplier_mult,100",
            "targets": [
                "col"
            ],
            "use_computed_amount_for_description": true,
            "off_when_benched": true
        }
    ],
    "requirements": "",
    "graphic_id": 31592,
    "large_graphic_id": 31592,
    "properties": {
        "is_formation_ability": true,
        "owner_use_outgoing_description": true,
        "formation_circle_icon": false,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "retain_on_slot_changed": true,
        "spec_option_post_apply_info": "Slots Targeted: $num_targets"
    }
}
{
    "id": 21576,
    "hero_id": 182,
    "required_level": 70,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21617,
    "hero_id": 182,
    "required_level": 110,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21619,
    "hero_id": 182,
    "required_level": 160,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21621,
    "hero_id": 182,
    "required_level": 210,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21624,
    "hero_id": 182,
    "required_level": 310,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21628,
    "hero_id": 182,
    "required_level": 420,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21631,
    "hero_id": 182,
    "required_level": 540,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21634,
    "hero_id": 182,
    "required_level": 680,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21637,
    "hero_id": 182,
    "required_level": 810,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21641,
    "hero_id": 182,
    "required_level": 950,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21643,
    "hero_id": 182,
    "required_level": 1080,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21647,
    "hero_id": 182,
    "required_level": 1220,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21649,
    "hero_id": 182,
    "required_level": 1350,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21652,
    "hero_id": 182,
    "required_level": 1490,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21656,
    "hero_id": 182,
    "required_level": 1630,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21657,
    "hero_id": 182,
    "required_level": 1770,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21660,
    "hero_id": 182,
    "required_level": 1900,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21662,
    "hero_id": 182,
    "required_level": 2040,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21664,
    "hero_id": 182,
    "required_level": 2170,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21667,
    "hero_id": 182,
    "required_level": 2310,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21670,
    "hero_id": 182,
    "required_level": 2390,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Two Worlds: Solace Icon](images/tanis/icon_twoworldssolace.png) **Two Worlds: Solace** (Level: 30)
> Tanis increases the damage of Champions in the shortest column in the formation by 100%. In the event that multiple columns are tied for the shortest, all qualifying columns are buffed.
<details><summary><em>Upgrade Data</em></summary>
<p>
<pre>
Upgrades:
       70: 100%
      110: 100%
      160: 100%
      210: 100%
      310: 100%
      420: 100%
      540: 100%
      680: 100%
      810: 100%
      950: 100%
    1,080: 100%
    1,220: 100%
    1,350: 100%
    1,490: 100%
    1,630: 100%
    1,770: 100%
    1,900: 100%
    2,040: 100%
    2,170: 100%
    2,310: 100%
    2,390: 100%

    Total Upgrade Bonus: 2.10e08%
</pre>
</p>
</details>
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 21570,
    "hero_id": 182,
    "required_level": 30,
    "required_upgrade_id": 0,
    "upgrade_type": "unlock_ability",
    "effect": "effect_def,3034",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": "Two Worlds: Solace",
    "specialization_name": "Two Worlds: Solace",
    "specialization_description": "Tanis sees himself better amidst the short-lived humans of his chosen home.",
    "specialization_graphic_id": 31594
}
{
    "id": 3034,
    "flavour_text": "",
    "description": {
        "desc": "Tanis increases the damage of Champions in the shortest column in the formation by $(amount)%. In the event that multiple columns are tied for the shortest, all qualifying columns are buffed."
    },
    "effect_keys": [
        {
            "effect_string": "hero_dps_multiplier_mult,100",
            "targets": [
                "shortest_column"
            ],
            "use_computed_amount_for_description": true,
            "off_when_benched": true
        }
    ],
    "requirements": "",
    "graphic_id": 31594,
    "large_graphic_id": 31594,
    "properties": {
        "is_formation_ability": true,
        "owner_use_outgoing_description": true,
        "formation_circle_icon": false,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "retain_on_slot_changed": true,
        "spec_option_post_apply_info": "Slots Targeted: $num_targets"
    }
}
{
    "id": 21576,
    "hero_id": 182,
    "required_level": 70,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21617,
    "hero_id": 182,
    "required_level": 110,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21619,
    "hero_id": 182,
    "required_level": 160,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21621,
    "hero_id": 182,
    "required_level": 210,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21624,
    "hero_id": 182,
    "required_level": 310,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21628,
    "hero_id": 182,
    "required_level": 420,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21631,
    "hero_id": 182,
    "required_level": 540,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21634,
    "hero_id": 182,
    "required_level": 680,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21637,
    "hero_id": 182,
    "required_level": 810,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21641,
    "hero_id": 182,
    "required_level": 950,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21643,
    "hero_id": 182,
    "required_level": 1080,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21647,
    "hero_id": 182,
    "required_level": 1220,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21649,
    "hero_id": 182,
    "required_level": 1350,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21652,
    "hero_id": 182,
    "required_level": 1490,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21656,
    "hero_id": 182,
    "required_level": 1630,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21657,
    "hero_id": 182,
    "required_level": 1770,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21660,
    "hero_id": 182,
    "required_level": 1900,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21662,
    "hero_id": 182,
    "required_level": 2040,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21664,
    "hero_id": 182,
    "required_level": 2170,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21667,
    "hero_id": 182,
    "required_level": 2310,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
{
    "id": 21670,
    "hero_id": 182,
    "required_level": 2390,
    "required_upgrade_id": 0,
    "upgrade_type": "upgrade_ability",
    "effect": "buff_upgrades,100,21568,21569,21570",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": ""
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![War Hero Icon](images/tanis/icon_warhero.png) **War Hero** (Level: 120)
> Tanis adds 1 stack to all stacking abilities originating from Champions who started the adventure with the Heroes of the Lance affiliation. His Two Worlds Specialization is increased by 100% for each stack added.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 21573,
    "hero_id": 182,
    "required_level": 120,
    "required_upgrade_id": 0,
    "upgrade_type": "unlock_ability",
    "effect": "effect_def,3037",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": "War Hero",
    "specialization_name": "War Hero",
    "specialization_description": "Tanis fearlessly leads his Companions in the War of the Lance, helping them to reach greater heights in the struggle against the forces of Takhisis.",
    "specialization_graphic_id": 31595
}
{
    "id": 3037,
    "flavour_text": "",
    "description": {
        "desc": "Tanis adds 1 stack to all stacking abilities originating from Champions who started the adventure with the Heroes of the Lance affiliation. His Two Worlds Specialization is increased by $(not_buffed amount___2)% for each stack added."
    },
    "effect_keys": [
        {
            "effect_string": "add_stack_count_for_heroes_by_tag,heroeslance",
            "off_when_benched": true
        },
        {
            "effect_string": "buff_upgrades,100,21568,21569,21570",
            "off_when_benched": true,
            "stacks_multiply": true,
            "show_bonus": true,
            "stacks_on_trigger": "will_stack_manually",
            "stack_title": "Extra Stacks Added",
            "amount_updated_listeners": [
                "slot_changed",
                "stacks_changed"
            ]
        },
        {
            "effect_string": "tanis_war_hero_handler",
            "buff_effect_index": 1,
            "tag": "heroeslance",
            "blacklisted_upgrade_ids": [
                19350,
                19352,
                19357,
                20139
            ]
        }
    ],
    "requirements": "",
    "graphic_id": 31595,
    "large_graphic_id": 31595,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": false,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "owner_use_outgoing_description": true,
        "retain_on_slot_changed": true,
        "default_bonus_index": 1
    }
}
</pre>
</p>
</details>
</div></div>

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Tactical Positioning Icon](images/tanis/icon_tacticalpositioning.png) **Tactical Positioning** (Level: 120)
> Tanis' Two Worlds Specialization is increased by 100% for each positional ability affecting him. Tanis also duplicates positional formation abilities affecting him to the nearest DPS Champions, excluding those already receiving it. Tanis does not count against the number of Champions targeted for Raistlin's Savant ability.
<details><summary><em>Raw Data</em></summary>
<p>
<pre>
{
    "id": 21574,
    "hero_id": 182,
    "required_level": 120,
    "required_upgrade_id": 0,
    "upgrade_type": "unlock_ability",
    "effect": "effect_def,3038",
    "static_dps_mult": null,
    "default_enabled": 1,
    "name": "Tactical Positioning",
    "specialization_name": "Tactical Positioning",
    "specialization_description": "Tanis swiftly and skillfully directs the flow of battle for his allies, ensuring that everyone has what they need.",
    "specialization_graphic_id": 31591
}
{
    "id": 3038,
    "flavour_text": "",
    "description": {
        "desc": "Tanis' Two Worlds Specialization is increased by $amount___3% for each positional ability affecting him. Tanis also duplicates positional formation abilities affecting him to the nearest DPS Champions, excluding those already receiving it. Tanis does not count against the number of Champions targeted for Raistlin's Savant ability."
    },
    "effect_keys": [
        {
            "off_when_benched": true,
            "effect_string": "tanis_tactical_positioning_target",
            "targets": [
                "nearest_dps_hero"
            ],
            "filter_targets": [
                {
                    "type": "by_tags",
                    "tags": "dps"
                }
            ],
            "override_key_desc": "$target receives a copy of all positional abilities affecting Tanis.",
            "retarget_when_any_hero_tags_changed": true,
            "hide_amount_rate": true
        },
        {
            "off_when_benched": true,
            "effect_string": "tanis_tactical_positioning",
            "effect_scale_title": "Duplicated",
            "effect_scale_description": "Duplicated by",
            "can_gain_dps_tag_upgrade_ids": [
                19344,
                20139
            ]
        },
        {
            "effect_string": "buff_upgrades,100,21568,21569,21570",
            "off_when_benched": true,
            "amount_func": "mult",
            "stack_func": "per_positional_formation_ability",
            "show_bonus": true,
            "stack_title": "Positional Formation Abilities",
            "amount_updated_listeners": [
                "slot_changed",
                "positional_formation_ability_changed"
            ]
        }
    ],
    "requirements": "",
    "graphic_id": 31591,
    "large_graphic_id": 31591,
    "properties": {
        "is_formation_ability": true,
        "formation_circle_icon": false,
        "indexed_effect_properties": true,
        "per_effect_index_bonuses": true,
        "owner_use_outgoing_description": true,
        "retain_on_slot_changed": true,
        "default_bonus_index": 2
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
        <span class="itemTableSlot">
            <span>**Slot**</span>
        </span>
        <span class="itemTableName">
            **Epic Name**
        </span>
        <span class="itemTableEffect">
            <span>**Effect**</span>
        </span>
    </span>
    <span class="itemTableRow">
        <span class="itemTableIcon">
            <span class="itemTableIcon1">![Frail Fletchings Icon](images/tanis/31567.png)<span class="itemTooltipContents">ID: 4418**Frail Fletchings**War has begun. ~Tanis<br><br><span style="color:var(--Flavescent)">All Champions damage +10%.</span><code>global_dps_multiplier_mult,10<br>allow_ge:true</code></span></span><span class="itemTableIcon2">![Handmade Missiles Icon](images/tanis/31567.png)<span class="itemTooltipContents">ID: 4419**Handmade Missiles**I don't like any of this, Sturm. But it's a matter of necessity. ~Tanis<br><br><span style="color:var(--Flavescent)">All Champions damage +65%.</span><code>global_dps_multiplier_mult,65<br>allow_ge:true</code></span></span><span class="itemTableIcon3">![Finely Crafted Bow Icon](images/tanis/31568.png)<span class="itemTooltipContents">ID: 4420**Finely Crafted Bow**Goblin target practice tonight. ~Caramon<br><br><span style="color:var(--Flavescent)">All Champions damage +120%.</span><code>global_dps_multiplier_mult,120<br>allow_ge:true</code></span></span><span class="itemTableIcon4">![Proof of Peace Icon](images/tanis/31569.png)<span class="itemTooltipContents">ID: 4421**Proof of Peace**The darkness might conquer, but it could never extinguish hope. ~Tanis<br><br><span style="color:var(--Flavescent)">All Champions damage +230%.</span><code>global_dps_multiplier_mult,230<br>allow_ge:true</code></span></span><span class="itemTableGE">&nbsp;</span>
        </span>
        <span class="itemTableSlot">
            <span>1</span>
        </span>
        <span class="itemTableName">
            Proof of Peace
        </span>
        <span class="itemTableEffect">
            <span>All Champions damage +230%.</span>
        </span>
    </span>
    <span class="itemTableRow">
        <span class="itemTableIcon">
            <span class="itemTableIcon1">![Boots of Many Roads Icon](images/tanis/31565.png)<span class="itemTooltipContents">ID: 4422**Boots of Many Roads**I have been in lands that were not friendly to those of elven blood. ~Tanis<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' Two Worlds Specialization by 25%.</span><code>buff_upgrades,25,21568,21569,21570<br>allow_ge:false</code></span></span><span class="itemTableIcon2">![Memorable Boots Icon](images/tanis/31565.png)<span class="itemTooltipContents">ID: 4423**Memorable Boots**It's so good to see you. ~Kitiara<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' Two Worlds Specialization by 87.5%.</span><code>buff_upgrades,87.5,21568,21569,21570<br>allow_ge:false</code></span></span><span class="itemTableIcon3">![Leaves of the Last Home Icon](images/tanis/31564.png)<span class="itemTooltipContents">ID: 4424**Leaves of the Last Home**Tanis doesn't even have a vallenwood tree, much less a home. ~Flint<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' Two Worlds Specialization by 150%.</span><code>buff_upgrades,150,21568,21569,21570<br>allow_ge:false</code></span></span><span class="itemTableIcon4">![Promise Renewed Icon](images/tanis/31566.png)<span class="itemTooltipContents">ID: 4425**Promise Renewed**I love you for the light and the darkness within you. ~Laurana<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' Two Worlds Specialization by 275%.</span><code>buff_upgrades,275,21568,21569,21570<br>allow_ge:false</code></span></span><span class="itemTableGE" style="background-color:unset">&nbsp;</span>
        </span>
        <span class="itemTableSlot">
            <span>2</span>
        </span>
        <span class="itemTableName">
            Promise Renewed
        </span>
        <span class="itemTableEffect">
            <span>Increases the effect of Tanis' Two Worlds Specialization by 275%.</span>
        </span>
    </span>
    <span class="itemTableRow">
        <span class="itemTableIcon">
            <span class="itemTableIcon1">![Basic Tools Icon](images/tanis/31561.png)<span class="itemTooltipContents">ID: 4426**Basic Tools**I need you, Flint. They're all so... so young. ~Tanis<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' Well-Rounded ability by 10%. (Prestack)</span><code>buff_upgrade,10,21571<br>allow_ge:false</code></span></span><span class="itemTableIcon2">![First Knife Icon](images/tanis/31561.png)<span class="itemTooltipContents">ID: 4427**First Knife**Yes, well, you were always sentimental. ~Flint<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' Well-Rounded ability by 30%. (Prestack)</span><code>buff_upgrade,30,21571<br>allow_ge:false</code></span></span><span class="itemTableIcon3">![Recovered Items Icon](images/tanis/31562.png)<span class="itemTooltipContents">ID: 4428**Recovered Items**Tas... My ring... ~Tanis<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' Well-Rounded ability by 50%. (Prestack)</span><code>buff_upgrade,50,21571<br>allow_ge:false</code></span></span><span class="itemTableIcon4">![Oath of the Innfellows Icon](images/tanis/31563.png)<span class="itemTooltipContents">ID: 4429**Oath of the Innfellows**A lot could have happened in five years. ~Tasslehoff<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' Well-Rounded ability by 100%. (Prestack)</span><code>buff_upgrade,100,21571<br>allow_ge:false</code></span></span><span class="itemTableGE" style="background-color:unset">&nbsp;</span>
        </span>
        <span class="itemTableSlot">
            <span>3</span>
        </span>
        <span class="itemTableName">
            Oath of the Innfellows
        </span>
        <span class="itemTableEffect">
            <span>Increases the effect of Tanis' Well-Rounded ability by 100%. (Prestack)</span>
        </span>
    </span>
    <span class="itemTableRow">
        <span class="itemTableIcon">
            <span class="itemTableIcon1">![Spiced Spuds Icon](images/tanis/31573.png)<span class="itemTooltipContents">ID: 4430**Spiced Spuds**I seem to recall spicy potatoes... ~Fizban<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' Focused Effort ability by 10%. (Prestack)</span><code>buff_upgrade,10,21572<br>allow_ge:false</code></span></span><span class="itemTableIcon2">![Rustic Delicacy Icon](images/tanis/31573.png)<span class="itemTooltipContents">ID: 4431**Rustic Delicacy**Could I have some more potatoes? ~Caramon<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' Focused Effort ability by 30%. (Prestack)</span><code>buff_upgrade,30,21572<br>allow_ge:false</code></span></span><span class="itemTableIcon3">![Footman's Lance Icon](images/tanis/31574.png)<span class="itemTooltipContents">ID: 4432**Footman's Lance**There is your dragonlance, knight. ~Raistlin<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' Focused Effort ability by 50%. (Prestack)</span><code>buff_upgrade,50,21572<br>allow_ge:false</code></span></span><span class="itemTableIcon4">![The Miceram Icon](images/tanis/31575.png)<span class="itemTooltipContents">ID: 4433**The Miceram**One of us will rule by day and by night - me. ~Tanis<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' Focused Effort ability by 100%. (Prestack)</span><code>buff_upgrade,100,21572<br>allow_ge:false</code></span></span><span class="itemTableGE" style="background-color:unset">&nbsp;</span>
        </span>
        <span class="itemTableSlot">
            <span>4</span>
        </span>
        <span class="itemTableName">
            The Miceram
        </span>
        <span class="itemTableEffect">
            <span>Increases the effect of Tanis' Focused Effort ability by 100%. (Prestack)</span>
        </span>
    </span>
    <span class="itemTableRow">
        <span class="itemTableIcon">
            <span class="itemTableIcon1">![Old Jerkin Icon](images/tanis/31558.png)<span class="itemTooltipContents">ID: 4434**Old Jerkin**Why the beard? You were ugly enough. ~Flint<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' second set of Specializations by 25%.</span><code>buff_upgrades,25,21573,21574<br>allow_ge:false</code></span></span><span class="itemTableIcon2">![Ranger's Leather Icon](images/tanis/31558.png)<span class="itemTooltipContents">ID: 4435**Ranger's Leather**Wind's switched. There'll be rain by morning. We've got to find shelter. ~Tanis<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' second set of Specializations by 87.5%.</span><code>buff_upgrades,87.5,21573,21574<br>allow_ge:false</code></span></span><span class="itemTableIcon3">![Forest Cloak Icon](images/tanis/31559.png)<span class="itemTooltipContents">ID: 4436**Forest Cloak**What will become of those I'm leaving behind? ~Tanis<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' second set of Specializations by 150%.</span><code>buff_upgrades,150,21573,21574<br>allow_ge:false</code></span></span><span class="itemTableIcon4">![Dragon Army Plate Icon](images/tanis/31560.png)<span class="itemTooltipContents">ID: 4437**Dragon Army Plate**The less you know the better, Tanis. ~Kitiara<br><br><span style="color:var(--Flavescent)">Increases the effect of Tanis' second set of Specializations by 275%.</span><code>buff_upgrades,275,21573,21574<br>allow_ge:false</code></span></span><span class="itemTableGE" style="background-color:unset">&nbsp;</span>
        </span>
        <span class="itemTableSlot">
            <span>5</span>
        </span>
        <span class="itemTableName">
            Dragon Army Plate
        </span>
        <span class="itemTableEffect">
            <span>Increases the effect of Tanis' second set of Specializations by 275%.</span>
        </span>
    </span>
    <span class="itemTableRow">
        <span class="itemTableIcon">
            <span class="itemTableIcon1">![Forgettable Sword Icon](images/tanis/31570.png)<span class="itemTooltipContents">ID: 4438**Forgettable Sword**I doubt there are many who'd remember us. ~Tanis<br><br><span style="color:var(--Flavescent)">Reduces the cooldown on Tanis' Ultimate Attack by 5 seconds.</span><code>reduce_ultimate_cooldown,5<br>allow_ge:false</code></span></span><span class="itemTableIcon2">![Ill-Fated Blade Icon](images/tanis/31570.png)<span class="itemTooltipContents">ID: 4439**Ill-Fated Blade**A slug! But look at the size of that thing! ~Tasslehoff<br><br><span style="color:var(--Flavescent)">Reduces the cooldown on Tanis' Ultimate Attack by 9 seconds.</span><code>reduce_ultimate_cooldown,9<br>allow_ge:false</code></span></span><span class="itemTableIcon3">![Wyrmslayer Icon](images/tanis/31571.png)<span class="itemTooltipContents">ID: 4440**Wyrmslayer**I brought you the scabbard. For the sword. ~Tasslehoff<br><br><span style="color:var(--Flavescent)">Reduces the cooldown on Tanis' Ultimate Attack by 18 seconds.</span><code>reduce_ultimate_cooldown,18<br>allow_ge:false</code></span></span><span class="itemTableIcon4">![Wyrmsbane Icon](images/tanis/31572.png)<span class="itemTooltipContents">ID: 4441**Wyrmsbane**Farewell, until your life's journey's end. ~Alhana<br><br><span style="color:var(--Flavescent)">Reduces the cooldown on Tanis' Ultimate Attack by 45 seconds.</span><code>reduce_ultimate_cooldown,45<br>allow_ge:false</code></span></span><span class="itemTableGE" style="background-color:unset">&nbsp;</span>
        </span>
        <span class="itemTableSlot">
            <span>6</span>
        </span>
        <span class="itemTableName">
            Wyrmsbane
        </span>
        <span class="itemTableEffect">
            <span>Reduces the cooldown on Tanis' Ultimate Attack by 45 seconds.<br/><span style="font-size:0.9em;color:var(--Bouquet)">Cap: 501 dull / 251 shiny / 126 golden.</span></span>
        </span>
    </span>
</span>

<details><summary><em>Item Names and Descriptions</em></summary>
<p>
<pre>
Slot 1:
       Frail Fletchings: War has begun. ~Tanis
      Handmade Missiles: I don't like any of this, Sturm. But it's a matter of necessity.
                         ~Tanis
     Finely Crafted Bow: Goblin target practice tonight. ~Caramon
         Proof of Peace: The darkness might conquer, but it could never extinguish hope. ~Tanis

Slot 2:
    Boots of Many Roads: I have been in lands that were not friendly to those of elven blood.
                         ~Tanis
        Memorable Boots: It's so good to see you. ~Kitiara
Leaves of the Last Home: Tanis doesn't even have a vallenwood tree, much less a home. ~Flint
        Promise Renewed: I love you for the light and the darkness within you. ~Laurana

Slot 3:
            Basic Tools: I need you, Flint. They're all so... so young. ~Tanis
            First Knife: Yes, well, you were always sentimental. ~Flint
        Recovered Items: Tas... My ring... ~Tanis
 Oath of the Innfellows: A lot could have happened in five years. ~Tasslehoff

Slot 4:
           Spiced Spuds: I seem to recall spicy potatoes... ~Fizban
        Rustic Delicacy: Could I have some more potatoes? ~Caramon
        Footman's Lance: There is your dragonlance, knight. ~Raistlin
            The Miceram: One of us will rule by day and by night - me. ~Tanis

Slot 5:
             Old Jerkin: Why the beard? You were ugly enough. ~Flint
       Ranger's Leather: Wind's switched. There'll be rain by morning. We've got to find
                         shelter. ~Tanis
           Forest Cloak: What will become of those I'm leaving behind? ~Tanis
      Dragon Army Plate: The less you know the better, Tanis. ~Kitiara

Slot 6:
      Forgettable Sword: I doubt there are many who'd remember us. ~Tanis
        Ill-Fated Blade: A slug! But look at the size of that thing! ~Tasslehoff
             Wyrmslayer: I brought you the scabbard. For the sword. ~Tasslehoff
              Wyrmsbane: Farewell, until your life's journey's end. ~Alhana
</pre>
</p>
</details>
<br>

# Feats

This list will only show feats that are going to be available on the release of this champion. The separate [Feats](feats.md){:target="_blank"} page may show others that could be available later if they exist.

<span class="featTableColumn">
    <span class="featTableRowHeader">
        <span class="featTableIcon1">
            <span style="margin-left:8px;">**Feat**</span>
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">**Effect**</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">**Source**</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon2">
            ![Selflessness Icon](images/featicons/globaldps.png)<span class="featTooltipContents">ID: 2876**Selflessness (Tanis)**We are grateful. You risk your lives for us, and we are strangers. ~Goldmoon<code>global_dps_multiplier_mult,10</code></span>Selflessness
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">All Champions damage +10%.</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">Free</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon3">
            ![Inspiring Leader Icon](images/featicons/globaldps.png)<span class="featTooltipContents">ID: 2877**Inspiring Leader (Tanis)**Though not the eldest, you are the wisest. We follow you, as always. ~Sturm<code>global_dps_multiplier_mult,25</code></span>Inspiring Leader
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">All Champions damage +25%.</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">12,500 Gems</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon3">
            ![Versatile Tactics Icon](images/featicons/upgradefa.png)<span class="featTooltipContents">ID: 2878**Versatile Tactics (Tanis)**Well, have you got a better plan? ~Tanis<code>buff_upgrade,40,21571</code></span>Versatile Tactics
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">Increases the effect of Tanis' Well-Rounded ability by 40%. (Prestack)</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">Gold Chest</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon4">
            ![Improvised Tactics Icon](images/featicons/upgradefa.png)<span class="featTooltipContents">ID: 2879**Improvised Tactics (Tanis)**My decision was made a long time ago, Kitiara. ~Tanis<code>buff_upgrade,80,21571</code></span>Improvised Tactics
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">Increases the effect of Tanis' Well-Rounded ability by 80%. (Prestack)</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">3,830 Platinum<br>50,000 Gems</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon3">
            ![Reliable Tactics Icon](images/featicons/upgradefa.png)<span class="featTooltipContents">ID: 2880**Reliable Tactics (Tanis)**We stick to the original plan. ~Tanis<code>buff_upgrade,40,21572</code></span>Reliable Tactics
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">Increases the effect of Tanis' Focused Effort ability by 40%. (Prestack)</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">12,500 Gems</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon2">
            ![Contested Heritage Icon](images/featicons/upgradefa.png)<span class="featTooltipContents">ID: 2881**Contested Heritage (Tanis)**Why is it that you are called half-elf and not half-man? ~Riverwind<code>buff_upgrades,20,21568,21569,21570</code></span>Contested Heritage
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">Increases the effect of Tanis' Two Worlds Specialization by 20%.</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">Free</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon3">
            ![Internal Conflict Icon](images/featicons/upgradefa.png)<span class="featTooltipContents">ID: 2882**Internal Conflict (Tanis)**I'm proud of my heritage. You're not! You're ashamed of it! Why? ~Laurana<code>buff_upgrades,40,21568,21569,21570</code></span>Internal Conflict
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">Increases the effect of Tanis' Two Worlds Specialization by 40%.</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">12,500 Gems</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon2">
            ![Blood of the Field Icon](images/featicons/upgradefa.png)<span class="featTooltipContents">ID: 2883**Blood of the Field (Tanis)**Tanis! I didn't recognize you with a beard! ~Tasslehoff<code>effect_def,3096</code></span>Blood of the Field
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">Increases the effect of Tanis' Two Worlds Specialization by 3096% for each human Champion in the formation, stacking additively.</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">Free</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon3">
            ![Blood of Huma Icon](images/featicons/upgradefa.png)<span class="featTooltipContents">ID: 2884**Blood of Huma (Tanis)**The beard - a gift from my human father - did much to hide my heritage. ~Tanis<code>effect_def,3097</code></span>Blood of Huma
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">Increases the effect of Tanis' Two Worlds Specialization by 10% for each human Champion in the formation, stacking additively.</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">Event Bonus</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon2">
            ![Blood of the Forest Icon](images/featicons/upgradefa.png)<span class="featTooltipContents">ID: 2886**Blood of the Forest (Tanis)**Tanis cannot hide his elven blood beneath a beard. ~Goldmoon<code>effect_def,3099</code></span>Blood of the Forest
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">Increases the effect of Tanis' Two Worlds Specialization by 5% for each elf Champion in the formation, stacking additively.</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">Free</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon3">
            ![Blood of Kith-Kanan Icon](images/featicons/upgradefa.png)<span class="featTooltipContents">ID: 2887**Blood of Kith-Kanan (Tanis)**There is more elven in you than you care to admit, Tanthalas! ~Laurana<code>effect_def,3100</code></span>Blood of Kith-Kanan
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">Increases the effect of Tanis' Two Worlds Specialization by 10% for each elf Champion in the formation, stacking additively.</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">Event Bonus</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon2">
            ![Dubious Leadership Icon](images/featicons/upgradefa.png)<span class="featTooltipContents">ID: 2889**Dubious Leadership (Tanis)**You have allowed us to be led this far. There can be turning back. ~Raistlin<code>buff_upgrades,20,21573,21574</code></span>Dubious Leadership
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">Increases the effect of Tanis' second set of Specializations by 20%.</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">Free</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon3">
            ![Decisive Leadership Icon](images/featicons/upgradefa.png)<span class="featTooltipContents">ID: 2890**Decisive Leadership (Tanis)**Xak Tsaroth. That is my decision. ~Tanis<code>buff_upgrades,40,21573,21574</code></span>Decisive Leadership
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">Increases the effect of Tanis' second set of Specializations by 40%.</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">Gold Chest</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon4">
            ![Moment of Truth Icon](images/featicons/upgradefa.png)<span class="featTooltipContents">ID: 2891**Moment of Truth (Tanis)**Strike, Tanis! Do not fear his magic! I will aid you! ~Raistlin<code>change_upgrade_data,21575,1</code></span>Moment of Truth
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">Champions affected by Tanis' ultimate deal bonus damage on their next two attacks instead of one.</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">Event Bonus</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon3">
            ![Keen Mind Icon](images/featicons/attributeboost.png)<span class="featTooltipContents">ID: 2892**Keen Mind (Tanis)**How do we know if the life of any creature has fulfilled its destiny? ~Tanis<code>increase_ability_score,int,1</code></span>Keen Mind
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">Increases the Intelligence score of Tanis by 1.</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">Gold Chest</span>
        </span>
    </span>
    <span class="featTableRow">
        <span class="featTableIcon4">
            ![Tenacious Icon](images/featicons/attributeboostx2.png)<span class="featTooltipContents">ID: 2893**Tenacious (Tanis)**Trust me. This is not our time to die. ~Tanis<code>increase_ability_score,con,2</code></span>Tenacious
        </span>
        <span class="featTableEffect">
            <span class="featTableInner">Increases the Constitution score of Tanis by 2.</span>
        </span>
        <span class="featTableSource">
            <span class="featTableInner">Event Bonus</span>
        </span>
    </span>
</span>

# Legendaries

* Increases the damage of all Champions by 100%.
* Increases the damage of all Male Champions by 125%.
* Increases the damage of all Champions by 30% for each Human Champion in the formation.
* Increases the damage of all Champions by 45% for each Elf Champion in the formation.
* Increases the damage of all Champions by 20% for each Champion in the formation with a NEUTRAL alignment.
* Increases the damage of all Magic Champions by 150%.

<details><summary><em>DPS Applicable</em></summary>
<p>
<pre>
         Arkhan: 3 / 6 (Potentially 5 / 6)
        Artemis: 4 / 6 (Potentially 5 / 6)
        Asharra: 3 / 6 (Potentially 5 / 6)
          Azaka: 3 / 6 (Potentially 4 / 6)
         Binwin: 3 / 6 (Potentially 5 / 6)
       Birdsong: 2 / 6 (Potentially 4 / 6)
    Black Viper: 3 / 6 (Potentially 4 / 6)
          Bobby: 4 / 6 (Potentially 5 / 6)
     Catti-brie: 3 / 6 (Potentially 4 / 6)
         D'hani: 2 / 6 (Potentially 4 / 6)
      Dark Urge: 3 / 6 (Potentially 5 / 6)
         Delina: 4 / 6 (Potentially 5 / 6)
        Dhadius: 5 / 6 (Potentially 6 / 6)
         Drizzt: 4 / 6 (Potentially 5 / 6)
        Farideh: 3 / 6 (Potentially 5 / 6)
            Fen: 3 / 6 (Potentially 4 / 6)
          Grimm: 4 / 6 (Potentially 5 / 6)
         Gromma: 3 / 6 (Potentially 5 / 6)
           Ishi: 2 / 6 (Potentially 4 / 6)
        Jaheira: 2 / 6 (Potentially 4 / 6)
        Jamilah: 3 / 6 (Potentially 4 / 6)
       Jarlaxle: 4 / 6 (Potentially 5 / 6)
            Jim: 5 / 6 (Potentially 6 / 6)
        Karlach: 2 / 6 (Potentially 4 / 6)
            Kas: 4 / 6 (Potentially 5 / 6)
           Kent: 3 / 6 (Potentially 5 / 6)
King of Shadows: 4 / 6 (Potentially 5 / 6)
          Krond: 3 / 6 (Potentially 5 / 6)
           Krux: 3 / 6 (Potentially 5 / 6)
        Lae'zel: 2 / 6 (Potentially 4 / 6)
         Lucius: 5 / 6 (Potentially 6 / 6)
          Makos: 4 / 6 (Potentially 6 / 6)
          Minsc: 4 / 6 (Potentially 5 / 6)
          NERDS: 2 / 6 (Potentially 4 / 6)
         Nahara: 3 / 6 (Potentially 5 / 6)
          Nixie: 3 / 6 (Potentially 5 / 6)
         Orisha: 3 / 6 (Potentially 5 / 6)
       Prudence: 3 / 6 (Potentially 5 / 6)
       Raistlin: 5 / 6 (Potentially 6 / 6)
          Strix: 3 / 6 (Potentially 5 / 6)
         Warden: 2 / 6 (Potentially 4 / 6)
        Warduke: 4 / 6 (Potentially 5 / 6)
       Windfall: 2 / 6 (Potentially 4 / 6)
           Wren: 2 / 6 (Potentially 4 / 6)
          Zorbu: 3 / 6 (Potentially 5 / 6)
</pre>
</p>
</details>
<details><summary><em>Non-DPS Applicable</em></summary>
<p>
<pre>
          Aila: 3 / 6 (Potentially 4 / 6)
       Alyndra: 4 / 6 (Potentially 5 / 6)
         Anson: 4 / 6 (Potentially 5 / 6)
       Antrius: 5 / 6 (Potentially 6 / 6)
         Avren: 4 / 6 (Potentially 6 / 6)
          BBEG: 5 / 6 (Potentially 6 / 6)
       Baeloth: 5 / 6 (Potentially 6 / 6)
       Baldric: 3 / 6 (Potentially 5 / 6)
        Beadle: 3 / 6 (Potentially 5 / 6)
       Blooshi: 3 / 6 (Potentially 5 / 6)
          Brig: 4 / 6 (Potentially 5 / 6)
          Briv: 3 / 6 (Potentially 5 / 6)
       Bruenor: 3 / 6 (Potentially 5 / 6)
      Calliope: 3 / 6 (Potentially 5 / 6)
       Caramon: 4 / 6 (Potentially 5 / 6)
       Celeste: 4 / 6 (Potentially 5 / 6)
     Certainty: 3 / 6 (Potentially 5 / 6)
       Corazón: 4 / 6 (Potentially 5 / 6)
        Deekin: 3 / 6 (Potentially 5 / 6)
       Desmond: 4 / 6 (Potentially 5 / 6)
         Diana: 3 / 6 (Potentially 4 / 6)
           Dob: 4 / 6 (Potentially 6 / 6)
        Donaar: 4 / 6 (Potentially 6 / 6)
    Dragonbait: 3 / 6 (Potentially 5 / 6)
Dungeon Master: 5 / 6 (Potentially 6 / 6)
      Dynaheir: 3 / 6 (Potentially 4 / 6)
        Egbert: 3 / 6 (Potentially 5 / 6)
          Eric: 4 / 6 (Potentially 5 / 6)
       Evandra: 2 / 6 (Potentially 4 / 6)
        Evelyn: 3 / 6 (Potentially 4 / 6)
     Ezmerelda: 4 / 6 (Potentially 5 / 6)
         Flint: 3 / 6 (Potentially 5 / 6)
        Freely: 4 / 6 (Potentially 6 / 6)
          Gale: 5 / 6 (Potentially 6 / 6)
       Gazrick: 4 / 6 (Potentially 6 / 6)
        Halsin: 5 / 6 (Potentially 6 / 6)
          Hank: 4 / 6 (Potentially 5 / 6)
      Hew Maan: 4 / 6 (Potentially 5 / 6)
         Hitch: 4 / 6 (Potentially 5 / 6)
         Imoen: 3 / 6 (Potentially 4 / 6)
      Jang Sao: 2 / 6 (Potentially 4 / 6)
      K'thriss: 5 / 6 (Potentially 6 / 6)
         Kalix: 3 / 6 (Potentially 5 / 6)
       Kitiara: 3 / 6 (Potentially 4 / 6)
         Korth: 3 / 6 (Potentially 5 / 6)
         Krull: 3 / 6 (Potentially 5 / 6)
        Krydle: 3 / 6 (Potentially 5 / 6)
          Kyre: 4 / 6 (Potentially 5 / 6)
          Lark: 4 / 6 (Potentially 6 / 6)
       Laurana: 3 / 6 (Potentially 4 / 6)
       Lazaapz: 2 / 6 (Potentially 4 / 6)
         Mehen: 3 / 6 (Potentially 5 / 6)
          Melf: 4 / 6 (Potentially 5 / 6)
      Merilwen: 4 / 6 (Potentially 5 / 6)
      Minthara: 3 / 6 (Potentially 4 / 6)
         Miria: 4 / 6 (Potentially 5 / 6)
         Morte: 4 / 6 (Potentially 5 / 6)
        Môrgæn: 3 / 6 (Potentially 4 / 6)
        Nayeli: 3 / 6 (Potentially 4 / 6)
         Nerys: 3 / 6 (Potentially 4 / 6)
        Nordom: 2 / 6 (Potentially 4 / 6)
          Nova: 2 / 6 (Potentially 4 / 6)
         Nrakk: 3 / 6 (Potentially 5 / 6)
          Omin: 3 / 6 (Potentially 5 / 6)
        Orkira: 3 / 6 (Potentially 5 / 6)
       Paultin: 4 / 6 (Potentially 5 / 6)
      Penelope: 2 / 6 (Potentially 4 / 6)
        Presto: 5 / 6 (Potentially 6 / 6)
         Pwent: 3 / 6 (Potentially 5 / 6)
        Qillek: 4 / 6 (Potentially 6 / 6)
     Ravengard: 4 / 6 (Potentially 5 / 6)
         Regis: 3 / 6 (Potentially 5 / 6)
          Reya: 3 / 6 (Potentially 4 / 6)
          Rust: 3 / 6 (Potentially 5 / 6)
        Selise: 3 / 6 (Potentially 4 / 6)
        Sentry: 2 / 6 (Potentially 4 / 6)
     Sgt. Knox: 4 / 6 (Potentially 5 / 6)
   Shadowheart: 3 / 6 (Potentially 5 / 6)
         Shaka: 4 / 6 (Potentially 6 / 6)
       Shandie: 2 / 6 (Potentially 4 / 6)
        Sheila: 3 / 6 (Potentially 4 / 6)
      Sisaspia: 3 / 6 (Potentially 5 / 6)
        Skylla: 3 / 6 (Potentially 4 / 6)
        Solaak: 3 / 6 (Potentially 5 / 6)
         Spurt: 3 / 6 (Potentially 5 / 6)
         Stoki: 2 / 6 (Potentially 4 / 6)
   Strongheart: 4 / 6 (Potentially 5 / 6)
         Talin: 3 / 6 (Potentially 5 / 6)
         Tanis: 3 / 6
    Tasslehoff: 3 / 6 (Potentially 5 / 6)
       Tatyana: 2 / 6 (Potentially 4 / 6)
          Tess: 3 / 6 (Potentially 4 / 6)
      Thellora: 2 / 6 (Potentially 4 / 6)
        Trixie: 2 / 6 (Potentially 4 / 6)
        Turiel: 4 / 6 (Potentially 6 / 6)
       Umberto: 5 / 6 (Potentially 6 / 6)
         Uriah: 5 / 6 (Potentially 6 / 6)
     Valentine: 3 / 6 (Potentially 5 / 6)
            Vi: 2 / 6 (Potentially 4 / 6)
       Viconia: 3 / 6 (Potentially 4 / 6)
      Vin Ursa: 2 / 6 (Potentially 4 / 6)
       Vlahnya: 4 / 6 (Potentially 5 / 6)
      Vlithryn: 2 / 6 (Potentially 4 / 6)
          Volo: 5 / 6 (Potentially 6 / 6)
      Voronika: 4 / 6 (Potentially 5 / 6)
        Walnut: 3 / 6 (Potentially 4 / 6)
        Widdle: 3 / 6 (Potentially 5 / 6)
          Wyll: 4 / 6 (Potentially 5 / 6)
        Xander: 4 / 6 (Potentially 5 / 6)
      Xerophon: 2 / 6 (Potentially 4 / 6)
</pre>
</p>
</details>
<br />

# Adventures and Variants

<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![The Simril Spoilsport (Tanis) Icon](images/tanis/31597.png) **Unlock Adventure: The Simril Spoilsport (Tanis)** (Complete Area 50)
> Simril is ruined! Someone has pilfered the food supplies!
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Taking Solace Icon](images/tanis/31598.png) **Variant 1: Taking Solace** (Complete Area 75)
> Tanis starts in the formation. He can be moved, but not removed.  
> You may only use Champions who are Humans, Elves, Half-Elves, or members of the Heroes of the Lance affiliation.  
> 1-2 Goblins spawn in each wave in all non-boss areas.  
> Starting in area 250, in boss areas, an Aurak Draconian spawns alongside the normal boss. It must also be defeated in order to progress.  
> <b>Getting to Know Tanis:</b> Tanis is conflicted between his human and elf sides, but can work well no matter which side you choose.
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Chosen Path Icon](images/tanis/31599.png) **Variant 2: Chosen Path** (Complete Area 125)
> Tanis starts in the formation. He can be moved, but not removed.  
> Only Tanis and Champions buffed by his Two Worlds specialization can deal damage.  
> Fizban joins the formation. Champions adjacent to him have their base attack cooldown decreased by 1.0 seconds.  
> <b>Getting to Know Tanis:</b> Tanis will buff either his column, the tallest column, or the shortest column in the formation, depending on which specialization you choose.
</div></div>
<div markdown="1" class="abilityBorder"><div markdown="1" class="abilityBorderInner">
![Role For Initiative Icon](images/tanis/31600.png) **Variant 3: Role For Initiative** (Complete Area 175)
> Tanis starts in the formation. He can be moved, but not removed.  
> Other than Tanis, you may not use Champions who only have the Support Role.  
> Only Champions with the formation's most present non-Support Role can deal damage.  
> <b>Getting to Know Tanis:</b> Tanis's buffs are greatly increased based on the roles of the Champions in your formation. A wide variety of roles, but with one over-represented, will give the best possible boost.
</div></div>

# Other Champion Images

<span class="championImagesColumn">
    <span class="championImagesRow">
        <span class="championImagesPortrait">
            ![Tanis Console Portrait](images/tanis/console.png)Console Portrait
        </span>
    </span>
    <span class="championImagesRow">
        <span class="championImagesChests">
            ![Tanis Gold Chest Icon](images/tanis/chest_gold.png)Gold Chest Icon
        </span>
        <span class="championImagesChests">
            ![Tanis Silver Chest Icon](images/tanis/chest_silver.png)Silver Chest Icon
        </span>
    </span>
</span>

[Back to Top](#top)

*Last Modified: {{ site.time }}*