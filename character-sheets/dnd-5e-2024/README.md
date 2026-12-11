# D&D 5th Edition (2024)

A character sheet for the 2024 revision of D&D 5th Edition, with a custom HTML
layout that follows the shape of the published sheet.

On a phone the sheet has its own layout, `dnd-5e-2024.mobile.html` and
`.mobile.css`, with the same content in one column across seven tabs:
**Main** (hit points, AC, initiative, speed, proficiency, active effects,
heroic inspiration, resources with the hit dice, death saves, and each
ability's modifier, score and save - what play reaches for), **Skills**
(passive Perception and every skill, then each ability's base and bonus),
**Combat** (attack bonuses, weapons, class features, feats, species traits and
equipment training), **Spells**, **Gear**, **Story** (background,
species, the other details, portrait, appearance and backstory) and **Notes**.

## What it covers

- **Level-ups**: one row per level (class, hit die, HP rolled or the average,
  and a choice: Ability Score Improvement as +2 / +1 / +1 columns, feat,
  subclass, spells). The level, maximum hit points (first level at the full
  die) and the Proficiency Bonus follow the rows; a sheet with no rows keeps
  using the Level field. The ASI picks add to the ability scores
- **Automatic features**: Jack of All Trades adds half the Proficiency Bonus
  (rounded down) to skills without proficiency; Draconic Resilience adds one hit
  point per Sorcerer level to the maximum; Elven Chain never counts as armour
  worn without training. A ↺ button beside the maximum hit points, shown when
  they were adjusted by hand, takes the adjustment back to 0
- **Temporary ability changes**: − and + beside each ability score raise or
  lower it for a while (a curse, a potion, a drained score), modifier, saves,
  skills and Constitution hit points following; the score shows Temp and a ↺
  button that takes the change back to 0
- **Level up button** under Level: asks for the hit points rolled (0 = the
  average), then, on the levels your class grants one, an Ability Score
  Improvement (+2, or +1/+1) or a feat you qualify for (General, or an Epic
  Boon from level 19; level, ability score, spellcasting and armour training
  are checked), and a subclass at the class's subclass level. It adds the
  level-up row and the feat for you
- **Class feature choices** right after Level up, only on a level that has
  them: a Fighting Style feat (Fighter 1, Paladin 2, Ranger 2, Champion 7;
  Blessed Warrior and Druidic Warrior only for their class), one option of
  Divine Order, Primal Order, Blessed Strikes or Elemental Fury (added as a
  class feature whose effects the sheet works out: Heavy or Medium armour and
  Martial weapons for Protector and Warden, Wisdom added to Arcana, Religion or
  Nature checks for Thaumaturge and Magician), Expertise in skills you are
  proficient in, and the skill, language and tool proficiencies a class or
  subclass feature lets you choose. The levels come from the class and
  subclass entries (`*_by_level` fields)
- **Metamagic, Eldritch Invocations and Maneuvers**: a *Class Option* catalogue
  type (`option`, with its prerequisites as fields: `prereq_level`,
  `prereq_option` for an invocation that needs a Pact or another invocation,
  `repeatable`) and a list under Class Features. Class feature choices asks
  for the new ones on each level that grants them (`option_type` and
  `options_by_level` on the class or subclass: Sorcerer, Warlock, Battle
  Master), up to three, leaving out those you have unless repeatable and those
  whose prerequisite you lack; on any later level you may replace one with
  another, each question naming the kind (Metamagic, Eldritch Invocation,
  Maneuver). Replacing needs `unpick`, the headings `label_formula`, from the
  Grimoire fork
- **Subclass feature choices** (land of the Circle of the Land, Hunter's Prey and
  Defensive Tactics, Aspect of the Wilds, Elemental Affinity, Primal Companion,
  Dread Allegiance): a *Choice* on the feature's row in Class Features, offering
  only that feature's options (`choice_options`). Level up asks for the first
  one among the *Class Option* entries of that feature (`option_type` is the
  feature's name), each opening to show what it does (`choice_by_level` and
  `choice_label_by_level` on the subclass); those you may change after a rest
  you change on the row. A feature with no choice made is flagged. Writing the
  answer onto the row needs `row._ref` in an `each` step, the row's own options
  `options_filter` and `width` on a per-entry select, from the Grimoire fork
- **A new character** (no class, no level-up rows) opens the Level up window by
  itself (`start_prompt`, from the Grimoire fork); put off, it waits under
  *Choices to make*
- **Abilities** with live modifiers, and saving throws that add proficiency
  where you have it
- **Armour class, initiative, passive Perception and proficiency bonus**, all
  derived — proficiency scales `2 + floor((level - 1) / 4)`, and passive
  Perception picks up your Perception proficiency automatically
- **Armour class from what you wear**: the best equipped armour (Dexterity
  added in full for light armour, up to +2 for medium, not at all for heavy),
  equipped shields, and the AC bonus of magic items that are equipped (and
  attuned, where they need it). With no armour: 10 + Dexterity, plus
  Constitution for a Barbarian or Wisdom for a Monk (Unarmored Defense, picked
  as a class feature; the Monk's version is lost with a shield). Bracers of
  Defense count only with no armour and no shield. Magic armour such as +1
  Armor is added as a magic item next to the ordinary armour it enchants.
  *Armour Class Bonus* in Other details is for anything else (a fighting style,
  a spell). Needs the per-row forms (`sum_each`, `max_each`) of the Grimoire
  fork. Freeform items (typed in rather than picked) never add to AC, saves,
  attacks or spells: bonuses come only from catalogue entries.
  With a shield in the equipment, a *Shield* box under the armour class equips
  or unequips it without opening the list (`<g-check>`, also from the fork)
- **Skill proficiency tiers** — none, half (`floor(proficiency / 2)`), proficient,
  or expertise — via the skill ladder (useful for Jack of All Trades-style half
  proficiency on individual skills)
- **Spellcasting** that only appears for casters: pick the ability and the save
  DC and attack bonus follow
- **Spells** in one list, each with its origin (Class, Subclass, Spellbook,
  Feat, Species, Item, or Other for a spell added by hand; only Other and
  Spellbook can be changed, and Spellbook only for a Wizard), drawn by level,
  each level under its own gold rule: one **Spells** list (every spell, with the
  box to prepare it and ● on the always-prepared ones) or, for a Wizard,
  **Prepared** (cantrips, prepared and always-prepared spells, with
  components), **Known** and **Spellbook**; each row opens on its description (`<g-value
  markdown>`, from the Grimoire fork); the catalog filters spells by Spell List. Counters for cantrips, prepared spells and
  the spellbook come from the class's `cantrips_by_level`, `prepared_by_level`
  and `spellbook_by_level`. Past the class maximum the Prepared box can no
  longer be ticked; always-prepared spells (subclass, feat, species, item) do
  not count, a Bard's, Sorcerer's or Warlock's class spells change only on level
  up. Warnings: too many or too few cantrips and prepared spells, too few spells
  in a Wizard's book, a spell above the highest slot level (or Mystic Arcanum),
  a class or spellbook spell off the class list (any list for a Bard from
  Magical Secrets on), a spell taken at a level the character no longer has.
  **Level up** asks, in a Spells step after the class choices, for the new
  cantrips, the new spells (a Bard, Sorcerer or Warlock learns them, any other
  caster prepares them), a Wizard's new spellbook spells, a Warlock's Mystic
  Arcanum, and lets the character replace one class cantrip and, for a Bard,
  Sorcerer or Warlock, one class spell; only spells of the class list (and the
  Magical Secrets lists), up to the highest slot level and not already taken
  are offered, each with its level beside the name (`entries` prompt step and
  its `entry_note`, from the Grimoire fork). **Prepare
  spells**, in Spells for a Cleric, Druid, Paladin or Ranger, swaps prepared
  spells for others of the class list. **Choose missing spells** appears in Spells while
  cantrips, a Bard's, Sorcerer's or Warlock's spells, a Wizard's spellbook or a
  Mystic Arcanum are missing (a Level up skipped), and asks only for those. A
  **Choose missing species spells** grants the lineage spells (and asks for the chosen ones) that a skipped lineage prompt left out, skipping the ones already held. Skills picked from the class (at the class pick and at Level up) are also recorded in **Skills From Class**, and a warning shows when there are fewer than the class and subclass give by that level (a character made before 1.40.0 has the field empty: fill it by hand). Languages and tools chosen at Level up (Thieves' Cant, Deft Explorer, Student of War...) are recorded the same way in **Languages From Class** and **Tools From Class**, with the same warning (fields empty before 1.41.0: fill by hand). With Ritual Caster, Level up at 5, 9, 13 and 17 asks for one more level 1 Ritual spell (always prepared); the feat's casting ability is asked only while none of its spells has one, then taken from them. Bard's, Sorcerer's or Warlock's class spells show a fixed ✓ instead of the box. The spells a class or subclass always
  has prepared (domain, oath, circle, patron spells; Hunter's Mark, Divine
  Smite) arrive at the level that grants them: those of the level the class or
  subclass is chosen at with the pick, the later ones with Level up, from the
  converter's `auto_spell_*` and `auto_spell_*_N` lists. Spells of feats,
  species and items come the same way, always prepared and outside the limits:
  a feat asks for its spells when it is picked (Magic Initiate: the list, the
  ability, two cantrips and one level 1 spell; Fey-Touched and Shadow-Touched:
  the ability and one level 1 spell of the right schools, the fixed spell
  coming with it; Ritual Caster, Blessed Warrior, Druidic Warrior, Telepathic,
  Telekinetic), and so does a background that gives Magic Initiate; a species
  with a fixed spell (Aasimar: Light) and a magic item (Magic Items, from the
  catalogue's `granted_spell_*`, with the charge cost as its free uses) add
  theirs on pick, and removing the row takes them back. An item's spells show
  only while the item is active (equipped, and attuned if it needs attunement;
  a potion, which has no Eq. box, counts while it is on the list; the full list
  under «Add, remove or edit spells» still shows every row): a spell picked before 1.42.0 does
  not know its item and always shows, until the item is removed and picked
  again. A spell with a free
  use per rest gets a line in Resources (long rest, or short or long rest),
  cleared by the rest buttons, and a spell cast with another ability than the
  class's has its own save DC and attack under the spell counts
- **Equipment** picked from the catalogue or typed in, each with a quantity,
  and carried weight - counting quantity - against a `Strength × 15` capacity
- **Magic items**, each marked equipped and, only for those that need it,
  attuned: past three attuned items the box can no longer be ticked
  (`visible_if` and `disabled_if` on per-entry fields, from the Grimoire
  fork). Items equipped (and attuned, where they need it) add their bonuses:
  saving throws (Cloak of Protection), spell attack and save DC (Rod of the
  Pact Keeper), attack and damage on a line of their own under the attack
  bonuses (+1 Weapon, Staff of Power, Bracers of Archery on ranged damage
  only, Sword of Kas's critical range), ability scores set to a value
  (Amulet of Health, Belts of Giant Strength) or raised up to a maximum (Ioun
  Stones, Belt of Dwarvenkind, Manuals and Tomes while they are in the list
  and equipped), proficiency bonus (Ioun Stone of Mastery), ability checks
  (Stone of Good Luck), walking speed (Boots of Striding and Springing), other
  speeds as a line under Speed and resistances and immunities among the
  active effects. Potions never count, and neither do items that let you
  choose the ability (Book of Vile Darkness, Deck of Many Things). The item
  lines need `<g-repeat>` over a content list and `<g-value formula>` from the
  Grimoire fork
- **Active effects**: exhaustion (0-6), concentration, the fourteen other
  conditions and a list for anything else (Bless, a potion, a curse). Each
  active one is summarised in one line, and the numbers follow: exhaustion
  lowers saves, skills, initiative, AC, spell save DC and the attack bonuses,
  and Grappled, Restrained, Paralyzed, Petrified, Unconscious or exhaustion
  level 6 bring the current speed to 0. Losing concentration while
  incapacitated, and exhaustion level 6, raise a warning. Concentrating is a box (1.44.0): ticking it
  opens a window with the character's own Concentration spells, and the one
  picked shows beside the box until it is unticked; putting the window aside
  unticks it, and a rest or Current HP at 0 ends Concentration by itself
  (both need the Grimoire fork's field `on_change` and prompt `on_skip`)
- **Campaign house rules switch** (set by the campaign, 1.65.0; 1.67.0): exhaustion as a table
  rule - −1 per level to AC, spell save DC, saving throws, ability checks,
  attack rolls and damage, −10 ft of speed from level 3, a long rest removes
  two levels. Switched off, the 2024 rule: −2 per level to every d20 Test and
  −5 ft of speed per level. Switched on (1.67.0), also: the background's
  increases go to any abilities and its Origin feat is any Origin feat (the
  background's own already chosen, to keep or change); every feat taken in a
  Level up in place of an Ability Score Improvement gives +1 to any ability (up to 20; not the background's Origin feat, 1.68.0), on top of its own
  +1, which goes to any ability too; no Ability Score Improvement, a feat in its
  place; the spellcasting ability of a feat whose spells use the ability it
  raised is the highest of Intelligence, Wisdom and Charisma when it is taken
- **Resources**: one list of what the character spends - uses, maximum, how it
  comes back (short rest, long rest, dawn) and where it comes from - shown
  under the hit dice
- **Class feature uses**: each feature with uses (Rage, Channel Divinity,
  Bardic Inspiration, Superiority Dice and so on) gets a line under the
  resources with one box per use, ticked as they are spent - as many as the
  character's level (`uses_by_level`) and ability modifier (`uses_ability`)
  allow, with how many are left - and how it comes back. Past 20 (Lay on
  Hands) the boxes give way to a number. Features without uses get no box,
  in the tracker or in the Class Features list. The Short rest button resets the short-rest ones and gives back
  `short_regain` uses of the ones that return one use on a short rest (Rage,
  Channel Divinity, Wild Shape, Second Wind); Long rest resets all. The level
  is the character's level, until the sheet tracks classes one by one. Needs
  `by_level` and `<g-pips formula per>` from the Grimoire fork
- **Species trait uses**: species traits with uses (Breath Weapon,
  Stonecunning, Giant Ancestry, Adrenaline Rush, Healing Hands and so on)
  get the same boxes - `uses`, `uses_by_level` or `uses_pb` (as many as the
  Proficiency Bonus) - reset by the rest buttons
- **From the class and species**: armour training and weapon proficiencies
  start from the class; the HP maximum adds Dwarven Toughness (+1 per level)
  and the Tough feat (+2 per level)
- **Magic item charges**: each equipped or attuned magic item with `charges`
  gets a line under the feature uses, one box per charge (a number past 20),
  with how many are left and its `recharge`. Short rest resets the
  short-rest ones; Long rest resets short, long and dawn ones in full (a
  dawn item that regains only some charges is corrected by hand)
- **Lineage**: a species with a sub-choice (Elf, Dragonborn, Goliath, Gnome,
  Tiefling) shows a Lineage picker under it, labelled with the species' own
  name for the choice (Elven Lineage, Draconic Ancestry...); a lineage of
  another species is flagged. Catalogue type `lineage` (`species`, `label`,
  `damage_type`, `darkvision`, `speed`, cantrips and level 1/3/5 spells with
  their ids, uses and recovery); species carry `lineage_label` and `lineages`.
  Under the picker, the lineage's damage type, darkvision and speed; its
  speed becomes the base speed; its spells come with the lineage (level 1)
  and with Level up (levels 3 and 5), always prepared, after one question for
  the spellcasting ability (Intelligence, Wisdom or Charisma, kept in
  `species_spell_ability`) and, for the High Elf, the Wizard cantrip
- **A feat of a category instead of the background's** (1.45.0): a background
  with `feat_category` (Ravenloft's Haunted One and Investigator: Survivor or
  Sharp Eye, or a Dark Gift feat; Mist Wanderer and Spirit Medium: a Dark Gift
  feat) grants no feat on its own; a window offers the feats of that category
  and the ones listed in `feat_options`, and the feat chosen goes away with
  the background
- **What feats and species grant** (1.45.0): skill proficiencies, Expertise,
  languages and damage resistances, immunities and condition immunities, fixed
  (`skill_proficiencies`, `expertise`, `language_proficiencies`,
  `resistances`, `immunities`, `condition_immunities`) or chosen in the feat's
  or species' window (`skill_options`/`skill_count`, `expertise_count` among
  the skills you have, `language_count`, `resist_options`/`resist_count`); a
  lineage's damage type is a resistance. What a feat adds goes away with it.
  **Defenses** box under Languages (Resistances, Immunities, Condition
  immunities, editable by hand) and a line for each among the active effects;
  darkvision (the larger of the species' and the lineage's) and the senses of
  feats (`senses`: Blindsight, Truesight) under Speed
- **Subclass spellcasters** (1.46.0): an Eldritch Knight or Arcane Trickster
  casts from its subclass, which carries the class's spellcasting fields
  (`spellcasting`, `caster_type` `third`, `caster_from_level`, `spell_list`
  Wizard, `cantrips_by_level`, `prepared_by_level`, `prepare_change`,
  `slot_max_by_level`). Caster Level is a third of the class level rounded up
  from level 3, so the slots follow the subclass table; Level up offers the
  cantrips and the spells learned from the Wizard list; spells off that list
  get the ⚠ mark; the subclass counts as Spellcasting for feat prerequisites
  (War Caster). The formulas `sub_caster` and `spell_class` pick the class or
  the subclass
- **Layout** (1.46.1): Level up heads the Main page on a phone; Heroic Inspiration is a checkbox beside the character name; the Campaign house rules switch sits under Other details (Story); Other Attacks & Damage Cantrips shows only when it holds text; the Metamagic / Invocations / Maneuvers box shows only for a class or subclass that has such options and takes their name; on a phone Initiative, Speed, Proficiency and Passive Perception share one style
- **Layout** (1.46.2): Short and Long rest sit in the Hit Points box; Exhaustion, Concentrating and Raging share one row and Exhaustion has only its six boxes; resistances, immunities and condition immunities are read-only text; armour training is text of the categories held; darkvision and feat senses are lines among the active effects; the pack item ids, names and quantities of a pack are hidden in the entry detail
- **Layout** (1.46.3): on the desktop sheet Level up sits under XP; armour training is stacked like weapons and tools; Exhaustion, Concentrating and Raging are rows of one column; read-only effect text shares the 12px of the other effects
- **Layout** (1.46.4): Equipment Training & Proficiencies moves to the Story page, before Languages; the languages known (`language_profs`) are read-only text
- **Layout** (1.46.5): Level up is a larger gold button with a glow, on the desktop sheet too; the rest buttons are no longer all capitals
- **Layout** (1.46.6): the text of the rest buttons and of Level up is centred; the Level box is wider so Level up fits
- **Layout** (1.46.7): on the desktop sheet XP folds under its caption (closed by default), the "follows your levels" mark beside Level is hidden, and Level up sits at the foot of the Level box, its text centred
- **Layout** (1.46.8): the stylesheet passes the app's style check again (no `content` property; the arrow beside XP is text in the summary)
- **Layout** (1.46.9): on the desktop sheet the Level figure sits on the row of the Hit Points figures and Level up has the size and row of the rest buttons
- **Layout** (1.46.10): saving-throw proficiency boxes are read-only (they follow the class; `*_save_prof` stays a field for the formulas); the "follows your class" mark beside Hit Dice Max is hidden
- **Layout** (1.46.11): the read-only text of resistances and immunities among the active effects takes the size of the effect line around it
- **Origin read-only** (1.47.0): Class, Subclass, Species, Lineage and Background are read-only on the sheet and open their entry's detail in a window (a fork feature); they are chosen in Level up, which now offers the Lineage of a species that has lineages, filtered to that species, and asks for it again while it is missing; the Level-ups rows cannot be reordered
- **Class tools and species size** (1.48.0): picking a class that lets you choose tools (Bard: three Musical Instruments; Monk: one Artisan's Tools or Musical Instrument) asks for them with the class skills; they go to the chosen tools and Tools From Class, and the Tools text lists them instead of the choice. Picking a species of more than one size (Human, Aasimar, Tiefling...) asks for the size, which Size then shows until the species changes
- **Armour effects** (1.49.0): wearing armour you lack training with shows, among the active effects, Disadvantage on Strength and Dexterity checks, saves and attacks and no spellcasting; armour with Stealth Disadvantage (also as the base of magic armour, except Mithral) shows it there too
- **Shield training and armour Strength** (1.50.0): a shield carried without Shield training adds nothing to AC (also a magic shield) and says so among the active effects; armour whose Strength requirement is above your Strength score (also as the base of magic armour, except Mithral) takes 10 ft from the current Speed, shown there too
- **Speed under heavy armour** (1.50.2): while armour above your Strength is worn, the Speed box shows the figure 10 ft lower in place of its input, with no "Now" line beneath (1.50.1 tried this in the field's default and was invalid)
- **Speed read-only** (1.51.0): Speed is a figure like Initiative and AC, not an input: the species' (or lineage's) speed, 10 ft lower under armour above your Strength; shown with "ft" (1.51.1)
- **Undo level up** (1.52.0): Level up keeps a record of what each level adds (a Grimoire fork feature), and an "Undo level up" button takes the last level back: its row, the class and subclass features, spells, feats with what they granted, and skills, Expertise, languages and tools chosen at it, and the class, subclass, species, lineage or background picked at it; current HP drop to the new maximum. To change a level's choices, undo it and level up again. A level taken before 1.52.0 kept no record: Undo takes off only its row. Level-ups is read-only: its rows are written by Level up and taken off by Undo
- **HP from the Constitution score** (1.52.1): HP Maximum reads Constitution with its increases from the background, Ability Score Improvements and feats, not the base alone, so a Constitution increase raises HP for every level; Undo level up takes back an increase made at the undone level for every level too. Magic items setting Constitution are not counted (a field's default cannot read computed values)
- **Undo Last Level** (1.52.2): the Undo button sits under the Level-ups, named Undo Last Level
- **Multiclass data on classes** (1.53.0): each class carries `mc_armor`, `mc_weapons`, `mc_tools`, `mc_tool_options`, `mc_tool_count`, `mc_skill_count`, `mc_skill_options` and `mc_req` (the reduced proficiencies of a class taken after the first, and the 13 requirement: `str|dex` either, `dex+wis` both); hidden, read by the multiclass steps that come next
- **Multiclass** (1.54.0): up to four classes, `klass` (the first, as before) and `klass2`-`klass4`, each with its subclass slot. From level 2 Level up asks which class to advance: a class you have, or a new one when you have 13 in the primary abilities of the new class and of all your classes (base score plus increases, items left out; offered while a slot is free). Each class keeps its own level (the Level-ups rows that name it; a row without a class counts for the first), and the ASI, the subclass, the features and the class feature choices follow the level of the class advanced; the character level still drives the Proficiency Bonus, feats and Epic Boons. A new class gives its first-level features, its hit die and the reduced proficiencies (armour, weapons, Thieves' Tools, and the skill or instrument it lets you choose), not its saving throws. Hit Dice read by type (`5d10 + 1d8`); feature uses and recovery read the level of the feature's class; Rage, Sneak Attack, Martial Arts and the other class dice read their class's level; Draconic Resilience joins the unarmoured AC alternatives (the best one counts). Undo Last Level also brings feature, trait and lineage uses and spell slots spent above the new maximum down to it. Spells still follow the first class at its own level (shared slots come in a later version); warnings for a Level-ups row naming a class the character lacks, and for a missing subclass in any slot
- **Chosen Fighting Style** (1.54.1): the Fighting Style feat picked in the class feature choices is also written beside the Fighting Style feature in Class Features (a read-only Chosen column; Additional Fighting Style too); the Metamagic, invocations or maneuvers box shows for any of the classes that has them
- **Choices in the Level-ups** (1.55.0): each Level-ups row written by Level up carries its level, and the class feature choices made right after it (Fighting Style, Divine Order and the other feature options, Expertise, skills, languages, tools, subclass feature choices, Metamagic, invocations or maneuvers and their replacements) and the skill or tool of a new class are added to that row's Choice; rows from before 1.55.0 have no level and keep their text
- **Chosen style in the feature's name** (1.55.1): instead of a Chosen column, the Fighting Style feature reads "Fighting Style: Defense", and opening it shows the chosen feat's text beneath the feature's (needs the Grimoire fork's per-entry `in_title` and `detail_entry`)
- **Fixed subclass proficiencies and feature saves** (1.56.0): picking a subclass in Level up adds the skills, tools and languages it gives outright (the subclass's `grant_skills`, `grant_tools`, `grant_languages`, e.g. Warrior of Mercy, Assassin, College of Spirits, College of the Moon), recorded so Undo Last Level takes them back; any feature's `save_profs` now gives every saving throw, not only Wisdom (Slippery Mind, Disciplined Survivor, Unfettered Mind), and a feature's `armor_training` can give Shields (College of Valor)
- **Weapon Mastery kinds** (1.59.0): the classes carry `weapon_mastery_total_by_level` (Barbarian 2 to 4, Fighter 3 to 6, Paladin, Ranger and Rogue 2), the Weapon Master feat adds one. Level up asks for the kinds still missing with checkboxes (Barbarian melee weapons, Rogue Simple weapons and Martial ones with Finesse or Light, the others any weapon with a mastery property); they go to the read-only Weapon Mastery box, and Undo Last Level takes them back. The box button chooses missing kinds or, after a Long Rest, replaces one. An attack row shows its mastery only for a chosen kind (a magic weapon through its base weapon); warnings for fewer or more kinds than due
- **Ability scores in Story** (1.60.0): the page keeps only each Modifier and Score. Starting score, Bonus and the item adjustment sit in an Ability Scores box on the Story tab. Bonus is read-only: background, Ability Score Improvements and feats write it, and only the Level up prompts and Undo Last Level change it.
- **One pick for class options** (1.60.0): Metamagic, Eldritch Invocations and Maneuvers are chosen in a single checkbox step with a count, in place of the three one-at-a-time steps. An option whose prerequisite is another option taken in the same Level up is not offered until that one is on the sheet.
- **Prompts a page at a time** (1.61.0): every prompt with more than one step is asked a page at a time (Back, Next, Confirm on the last page; the swap, drop and new steps share a page). A new character is made in the Player's Handbook order, Class, then Background, then Species with its lineage; from level 2 Level up asks Class, Subclass, Hit points, then Ability Score Improvement or Feat. Needs the Nickramone fork (`paged`, `pages`, `page`).
- **Choose later** (1.61.0): the Background, Species and Ability Score Improvement or Feat pages of Level up can be skipped; the choice waits among the choices to make as Background (chosen later), Species (chosen later) or Ability Score Improvement or Feat (chosen later), kept with that level so Undo Last Level takes it back. Class, Subclass and Hit points cannot be skipped. A species chosen later grants its lineage's spells up to the current level and does not show in the Choice column; a skipped Ability Score Improvement reads "Chosen later" there, and the one chosen later goes in a hidden Choices made later list (`late_asi`) that Bonus counts. A feat chosen later uses the current level for its prerequisite. An option whose prerequisite is ticked in the same step of the class options is offered at once.
- **Sheet tidy-up** (1.62.0): Metamagic, Invocations and Maneuvers sit right under Feats. Weapon Mastery has Browse catalog (only weapons with a mastery) and Add custom. Level is read-only text. In Story each starting score reads like HP max, bold with − and + beside it, and Bonus as text; the old Starting/Bonus/Score table of the mobile sheet is gone. Ability modifiers on the main page carry their sign.
- **Lineage on its own page, a tidier top** (1.63.0): Level up asks the lineage on a page after the species, which can be skipped too (it waits as Species (chosen later)), and the species choices no longer ask a lineage already chosen. Bookkeeping properties of the catalogue (ids, granted and automatic spells, spell choices, per-level tables) are hidden from an entry's detail. The species box reads "Elf - High Elf", each name opening its entry, and the boxes go Species, Class, then Background, Subclass. Current and temporary hit points read like HP max, with − and +; at 0 hit points concentration ends. Level lines up with Hit Points. The weapon browser shows each weapon's mastery beside its name (needs the Nickramone fork's `entry_note` on a field) and changing a mastery is a quiet button on the row of Browse catalog and Add custom. Concentrating shows only with a prepared, always-prepared or cantrip Concentration spell, or while concentrating.
- **Stylesheet fix** (1.63.1): the quiet mastery button sits right of the list's own buttons without `pointer-events`, which a sheet stylesheet may not use.
- **Feat ability increase as text** (1.63.2): a feat's Ability increase reads as plain text in Feats; it changes with Undo Last Level and a new Level up.
- **Spells per class in multiclass** (1.64.0): each class keeps its own list, spellcasting ability, cantrips, prepared spells and highest spell level; a class spell belongs to the class that chose it (a hidden `class_slot` on the row; rows added by hand count for the first class). Level up, Choose missing spells and the swaps read the class of the level; Prepare spells asks which class when more than one prepares after a long rest. Save DC and attack of a second class with another ability show under the casting box. Spell slots: with Spellcasting from one class its own table, from two or more the Multiclass Spellcaster count (full casters, half of Paladin and Ranger rounded up, a third of Eldritch Knight and Arcane Trickster rounded down); Pact Magic from the Warlock level apart. Undo Last Level brings expended slots down to the slots of the level before. Spell rows taken now record the character level as From level.
- **XP in Story, Hit Points on one line each** (1.64.1): XP sits in Story under Alignment, always visible, and leaves the Level box; Current, Temp and Max hit points never break their digits: on a narrow box the last one moves to a row below.
- **Level and Hit Points centred** (1.64.2): their contents sit in the middle of the box with the same space above and below as Hit Dice and Death Saves.
- **House rules from the campaign** (1.65.0): the House rules switch is no longer the player's: it reads whether the character's campaign plays its house rules (switched by the GM on the campaign page), shown read-only under Other details with the campaign's name; a character in no campaign plays the 2024 rules. Needs the Nickramone fork with `from_campaign`.
- **Choices put off, marked where they belong** (1.66.0): a Background, Species or lineage left for later shows ⚠ Chosen later beside the field with a button that opens its choice; an Ability Score Improvement or feat left for later shows the same in Ability Scores and Feats, and the Level up button becomes Choose ASI or feat until it is chosen: it must be chosen before the next level. Chosen later, it belongs to the level it was put off at, so Undo Last Level takes it back (the late Ability Score Improvement too, which it used to leave). The fork's Choices to make bar stays.
- **Choices put off open from their mark** (1.66.1): the ⚠ mark is itself the button that opens the choice; with the Grimoire fork from `5ab21f23`, a choice a pick put off (a feat's tools or spells, a background's ability increases, a species' or class's choices) is marked on its feat row or beside the field and opens from there too, and Undo Last Level drops the choices its level had put off.
- **No late choice without one to make** (1.66.3): the ASI or feat chosen later writes nothing when no level has one waiting - opened from a stale entry of Choices to make after an Undo, it used to add an Ability Score Improvement to a level without one.
- **House rules that read the campaign** (1.67.0): with the campaign's house rules, the choices above; switched off, what they alone allowed stays and counts, marked ⚠ to bring back to the 2024 rules (background increases outside its three abilities, an Origin feat other than the background's, a feat's own +1 outside its abilities), and the house rules' +1 of feats stops counting but stays saved; switched on, an Ability Score Improvement already taken stays and counts, marked ⚠ to take a feat in its place. Needs the Nickramone fork 9e1fd2c6 (an entry step's `default`, `unpick` by id).
- **Campaign first** (1.67.1): a new character's first Level up opens on the campaign it is played in (or none), so the background, feats and Level up that follow already read its house rules; changing the campaign on the sheet refreshes them at once. Needs the Nickramone fork 62916a17 (a `campaign` prompt step).
- **Ability scores at level 1** (1.68.0): after the background's languages a window sets the base scores - Dice Generation (the values typed, as in Story), Point Cost (8-15, 27 points, the PHB costs) or the Standard array of the class (the PHB table; typed by hand for a class not in it); it opens once, at level 1. A Level up's feat may also be an Origin feat (2024: any feat you qualify for). Needs the Nickramone fork 64ef7704 (a step's `valid_if`).
- **Ability scores as a grid** (1.68.1): Dice Generation and Point Cost set the scores in one grid - each ability with − and +, the bonuses already chosen (the background's) and the total; Point Cost shows the points left on top and a + that would spend past them stays off, so the 27 points are never overspent. The Standard array shows each score with its total. Needs the Nickramone fork 14ca3ccb (a `scores` prompt step).
- **Rolled scores within the dice** (1.68.2): Dice Generation takes scores from 3 to 18, what the dice can give.
- **Smaller sheet file** (1.68.3): the class, subclass and class level of the last Level up are read from the computed values `last_klass`, `last_subclass` and `lu_level` instead of being spelled out in each prompt step (about 40 KB less).
- **Spell rows worked out once** (1.69.0): the spell list's class, highest level, Magical Secrets, prepare-on-level-up and full-preparation values of each row's class, and whether its Prepared box is locked, are `row_computed` values on `spells` that the layouts and the Prepared box read as `row.slot_*` and `row.prep_locked` (layouts about 35 KB smaller each). Needs the Nickramone fork 44c9978c (a content_list's `row_computed`).
- **Feat resources** (1.70.0): a feat with uses of its own (the catalogue's `resource`, `uses`, `uses_pb`, `recovery`: Lucky's Luck Points, Bloodlust's Sanguine Feast, Mage Slayer's Guarded Mind...) has a line in Resources with one box per use, cleared by the rest buttons and cut back by Undo Last Level; the free casts of a feat's spells stay on the spell rows. Needs the Nickramone fork 44c9978c (`row_computed`).
- **Class option resources** (1.71.0): an invocation with uses of its own (Gift of the Protectors, and Gift of the Depths' free Water Breathing) has a line in Resources with one box per use, cleared by the rest buttons. Needs the class options imported with `resource`, `uses` and `recovery` (converter 3c6443f).
- **Short-rest regain from a level** (1.72.0): a feature that gives back uses on a short rest only from a given class level (`short_regain_level`: Bloodthirst of Scion of the Three, one use from Rogue 17) gets them back from that level on; below it the Short rest button leaves it alone and the recovery line shows the long rest only. Needs the converter's `short_regain_level`.
- **Magic item uses** (1.73.0): a magic item can carry up to three counters of its own besides `charges` (`use_N_name`, `use_N_count`, `use_N_pb` as a multiple of the Proficiency Bonus, `use_N_ability` adding that modifier with a minimum of 1, `use_N_recovery`: short, long, dawn, manual, or none for a single use). Each has a line in Resources, shown while the item is equipped and attuned where needed (potions and scrolls always); the rest buttons clear them, Undo Last Level brings them back under the new maximum. A spell an item grants shows the item's own save DC and attack bonus when it has them (`spell_dc`, `spell_attack`; `spell_dc_ability`: the higher of your spell save DC and 8 + PB + that modifier).
- **Concentration DC house rule** (1.74.0): with house rules on, the Concentrating window also asks for the spell slot level (the spell's own level by default, never lower), and the sheet shows the minimum Concentration DC, 10 + that level, beside the spell. A magic item can let you concentrate on a spell it doesn't add to your list (`concentration_spell_ids`, entry ids separated by commas): while it is equipped, and attuned if it needs attunement, the spell appears in the window at its own level.
- **Poisoner, Boon of Irresistible Offense, Genie's Splendor, Unfettered Mind** (1.75.0): the Extra damage box shows Poisoner's 2d8 Poison with its save DC (8 + PB + the modifier of the ability the feat increased) and Overwhelming Strike's extra damage on a 20 (the score the boon increased); Genie's Splendor gives an unarmoured AC of 10 + Dex + Cha, shield allowed; a Knowledge cleric whose first class already has Intelligence saves picks another save for Unfettered Mind under the Charisma saving throw (`unfettered_save`).
- **Armour and weapon training from feats** (1.75.1): Lightly, Moderately and Heavily Armored tick the armour and Shields boxes from the feat's `armor_proficiencies`, Martial Weapon Training adds Martial weapons and Tavern Brawler Improvised weapons to Weapons, from `weapon_proficiencies` (a campaign version of the feat can grant more, such as Medium armour and Shields).
- **Spells from invocations** (1.76.0): an Eldritch Invocation that grants a spell adds it to Spells when picked, always prepared and with origin Class: at will for Armor of Shadows, Ascendant Step, Fiendish Vigor, Mask of Many Faces, Master of Myriad Forms, Misty Visions, One with Shadows, Otherworldly Leap, Visions of Distant Realms and Whispers of the Grave, as a ritual for Pact of the Chain's Find Familiar, and once per Long Rest for Gift of the Depths' Water Breathing (no longer a separate line in Resources). Giving the invocation up takes the spell away. Needs the option entries' `granted_spell_*` fields; invocations picked before 1.76.0 must be removed and picked again.
- **Subclass spell choices and Circle of the Land** (1.77.0): Level up asks, after the class spells, for the spells a subclass lets you choose: a Wizard Savant's free spells of its school for the spellbook (two at level 3, then one at each new spell level), College of Lore's Magical Discoveries (always prepared), College of the Moon's Druid cantrip and Scion of the Three's cantrip (Intelligence). Circle of the Land grants the Circle spells of all four lands and shows only those of the land in the Circle of the Land field (Spells); Level up asks for it the first time and Long rest asks again, with Keep the current land. A class spell you already had becomes always prepared (origin Subclass) when your subclass grants it, freeing its place. The Druid's Find Familiar (Wild Companion) carries a Wild Shape mark. Needs the subclass entries' `spell_pick_N_kind` and `variant_spell_*` fields; subclass choices missed before 1.77.0 are added by hand.
- **Advantage and Disadvantage marks** (1.78.0): an A or D badge next to Initiative, each ability modifier (its checks), skill, saving throw and Death Saves. Advantage comes from features, species traits, feats and magic items that grant it without a situation attached (Remarkable Athlete, Feral Instinct, Assassinate, Survivor, Gnomish Cunning, Durable, Order's Resilience; Sentinel Shield, Boots and Cloak of Elvenkind, Rod of Alertness... worn, and attuned if required) through the catalogue fields `advantages` and `adv_state`; Rage, Danger Sense (not while Incapacitated), Bladesong, Peerless Athlete, Living Legend and Large Form count only while their state is on (new switches beside Raging). Disadvantage comes from Poisoned and Frightened (checks), Restrained (Dexterity saves), Incapacitated (Initiative), armour without training (Strength and Dexterity) and Stealth-disadvantage armour; Invisible gives Advantage on Initiative. Both at once cancel out, as in the rules.
- **Pact of the Tome, invocation spells by class, class spells first** (1.79.0): picking Pact of the Tome asks for its three cantrips and two level 1 Ritual spells from any class's list (not ones you already have), added always prepared as Warlock spells; giving the invocation up takes them away. Spells from invocations count for the Warlock even when it is not the first class (spells granted before 1.79.0 included). Add a spell opens the catalogue on the spell lists of your spellcasting classes; set Spell List back to Any for every spell. Needs the option entries' `spell_pick_*` fields (Compendio reimported) and, for the preset list, a Grimoire with `filter_default_from`.
- **Concentration house rule and Pact Magic** (1.80.0): with the house rules on, a Warlock spell of level 1-5 (class or patron spell of the Warlock, Pact of the Tome rituals included) is taken as cast with a Pact Magic slot: Concentrating uses the Pact slot level without asking when the character has no other spell slots, and starts the question from it in a multiclass with other slots. At-will invocation spells and Mystic Arcanum keep the spell's own level.
- **Source on every entry** (1.81.0): each content type has a `source` field, the book's abbreviation (XPHB, XDMG, FRHoF...; `Custom` for a table's own entries). The catalogue browser filters by Source and shows it in each entry's summary ("evocation 3 · XPHB"), as do the rows of the lists and the choices in Level up and the other prompts.
- **Campaign sources** (1.82.0): classes, subclasses, species, lineages, backgrounds, feats, class options, spells, equipment and magic items declare `source_field: "source"`, so a GM can choose which books a campaign admits (Grimoire's campaign Sources); lineages share the species list (`source_group: "species"`), traits and class features are never restricted. A spell picked from a book the campaign no longer admits stays on the sheet and is marked "out of source" on its row.
- **Defences from subclass features** (1.83.0, 1.84.0): subclasses carry the permanent damage resistances, damage immunities and condition immunities of their features. Those of the level the subclass is chosen at (`resistances`, `immunities`, `condition_immunities`) are granted when it is picked; later ones (`res_N`, `imm_N`, `cimm_N`) are added by Level up and taken back by its Undo. A character made before 1.83.0 gets them from the Add subclass defences button in Defenses (shown when the subclass gives any at the character's level), which adds what the sheet is missing. Winter Walker: Cold resistance at 3; Aberrant Sorcery: Psychic at 6; Celestial Patron: Radiant at 6; Psi Warrior and Great Old One Patron: Psychic at 10; Undead Patron: Necrotic at 10, Bludgeoning, Piercing and Slashing at 14; Circle of the Land: immunity to Poisoned at 10; Hollow Warden: immunity to Exhaustion at 15. Defences that depend on Rage, an aura, a form or a choice stay in the feature's text.
- **Carrying, Innate Sorcery, bound weapons and Magic Initiate** (1.85.0): an equipment pack whose contents are on the sheet weighs nothing itself, so its weight is not counted twice; carrying capacity is Strength × 15 scaled by size (Tiny ×0.5, Large ×2, Huge ×4, Gargantuan ×8), one size larger with Powerful Build and with Large Form on. An Innate Sorcery checkbox, shown to Sorcerers beside Raging, adds +1 to the save DC of the Sorcerer class and marks its spell attacks with Advantage. A magic item can be bound to a weapon (`bound_weapon_ref`, chosen on the row as Bound Weapon): each of its uses with extra damage or a note (`use_N_damage` or `use_N_die_pb` with `use_N_damage_type`, `use_N_note`) gets its own attack row with that weapon, the uses left and the extra damage. With house rules on, Magic Initiate taken as the Origin feat lets you choose the Cleric, Druid or Wizard list even when it is the background's own feat, and is no longer asked about when the house-rule Origin feat replaced it.
- **Feat levels checked per class** (1.64.3): the warning for a feat taken at a level without an Ability Score Improvement works in multiclass too, reading the level reached in the class taken at that character level (Fighter 4 / Wizard 2: a feat at level 6 is Wizard 2 and is flagged).
- **Catalogue data for weapon rows**: weapons (equipment and magic items) carry
  `damage_dice`, `damage_type`, `damage_versatile`, `range_normal`,
  `range_long` and the `ranged`, `thrown`, `finesse`, `light`, `heavy`,
  `two_handed`, `reach` flags; magic weapons with a known base carry
  `base_item`, and magic weapons and armour with a known base `base_item_ref`
  (the base's id); feats carry `resource`, `uses`, `uses_pb` and `recovery`;
  species traits carry a saving throw (`save_ability`, `dc_ability`) and an
  effect (`effect_label`, `effect_die`, `effect_dice_pb`,
  `effect_dice_by_level`, `effect_flat_pb`)
- **Base of a generic magic weapon or armour** (+1 Weapon, +1 Armor): a Base
  Weapon or Base Armor pick on the Magic Items row, from the weapons or the
  armour only, filled in from `base_item_ref` when the item names its base.
  The attack row uses the base's dice and properties, and the AC the base's
  armour with the item's bonus on top; equip the magic item, not the base.
  Needs a Grimoire with per-entry picks (catalogue picks inside a row)
- **Attacks** in one box: Unarmed Strike (with the die of Unarmed Fighting, Tavern Brawler or the Monk's Martial Arts, which also takes the better of Strength and Dexterity; Unarmed Fighting drops to a d6 while a weapon or Shield is held); a row for each equipped weapon and
  magic weapon (with a Versatile two-handed row and a thrown row where they
  apply), with the attack bonus (proficiency where the weapon training
  covers the weapon, Finesse (and a Monk weapon, with no armor or Shield) taking the better of Strength and Dexterity and, for a Monk weapon, the Martial Arts die when larger than the weapon's, a weapon ticked Pact (Pact of the Blade) taking Charisma when higher,
  ranged weapons Dexterity, Archery's +2), damage dice, modifier and type,
  range or reach, and a magic weapon's own bonuses and critical range; magic
  items with attack or damage bonuses and no weapon data keep a Strength and a
  Dexterity row; the spell attack and save DC for a caster, and for each other casting ability that a feat, species or item spell uses (a non-caster with a Magic Initiate spell gets its row too); Dueling (+2, one-handed melee weapon with no other weapon held), Thrown Weapon Fighting (+2 on thrown attacks),
  Great Weapon Master (+proficiency with a Heavy weapon) and Rage (a Raging box next to Concentrating On for a Barbarian: +2/+3/+4 on Strength attacks,
  cleared by a rest) are added to the damage; notes for
  Great Weapon Fighting, Two-Weapon Fighting,
  Heavy Armor Master, Defensive Duelist and Defense, with the proficiency
  bonus filled in. The typed list below is for other attacks and damage
  cantrips
- **Extra damage** (1.43.0): damage a hit can add but the row's number leaves
  out, because its type differs or it depends on the moment, is listed once in
  an Extra damage box under the attack rows, with its dice worked out for the
  character, and each attack row it can apply to shows its name in small type
  (Sneak Attack*): Sneak Attack (Finesse or Ranged weapons; Assassinate, and
  the cost of Cunning Strike and Devious Strikes in small type), Colossus
  Slayer (the Hunter's Prey choice), Divine Strike and Primal Strike (2d8 with
  the level 14 and 15 improvements), Radiant Strikes, Divine Fury and Frenzy
  (while raging), Brutal Strike (with its cost), Dreadful Strikes (Fey
  Wanderer) and Dreadful Strike (Gloom Stalker, with its uses), Hunter's Mark
  (d10 with Foe Slayer) and Hex while you are Concentrating on them, Divine Favor
  (an Active box, cleared by a rest), Eldritch Smite and Lifedrinker on the
  pact weapon, and the Smite spells the character has prepared (Divine,
  Searing, Thunderous, Wrathful, Shining, Blinding, Staggering, Banishing),
  each with its dice for every free slot level up to 5th and Paladin's Smite's
  free cast while unused. Critical hits are not worked out
- **Short feat and trait pages**: the entry shown in a pick or the Compendium keeps only the prerequisites and the description; the fields the sheet's formulas read are marked `visible_if: "false"`, which needs a Grimoire that hides them (the fork's `ContentEntryDetail`)
- **Feats worked into the numbers**: Alert adds proficiency to initiative,
  Speedy (+10 ft) and Boon of Speed (+30 ft) add to the current speed,
  Boon of Fortitude adds 40 to the HP maximum, Defense +1 AC in armour
- **Where a score comes from**: under each ability, the starting score, the
  background bonus and what magic items add; the base box is labelled
  Starting score; the Bonus box holds the background, level-up and feat increases, and the player can still add more there by hand, up to +10
- **Background increases**: picking a background opens a window to spread
  +2 and +1, or +1 to each of the three, over the abilities it lists; the
  result fills the Bonus boxes, together with the level-up rows and the
  ability increase set on a feat. Tools come from the class and the
  background
- **Attack rows**: damage as large as the hit bonus, with "to hit" and the
  damage type beneath; Unarmed Strike last. **Subclass** from level 3;
  cantrips have no Prepared box
- **Extra damage of magic weapons**: a magic item's Extra Damage (Sword of
  Wounding: 2d6 necrotic) shows beneath the weapon's damage in its attack row;
  Conditional Extra Damage (Flame Tongue, Slayer) shows as a note, not added.
  The explanations of Attacks and Resources sit behind the ⓘ beside the
  heading; the Resources headings appear only when they have rows
- **Your own order**: drag the ⋮⋮ handle beside an attack or a resource to
  move it (Spell and Unarmed Strike too; a weapon moves with its two-handed and
  thrown lines). Something newly equipped or gained comes first. Resources of
  every kind mix in one list; your own are added, removed and edited under
  "Add, remove or edit resources". Needs Grimoire with `<g-order>`
- **Generic magic weapons** are named after their base (+1 Weapon on a
  Quarterstaff reads +1 Quarterstaff; Weapon of Warning reads Weapon of Warning
  (Quarterstaff)); a weapon's **mastery** shows beneath its name when the class
  has Weapon Mastery (or with the Weapon Master feat)
- **Attacks list**, feats, and a catalogue of classes, subclasses, species,
  backgrounds, feats
  and spells
- **Custom class, species, or background** — type a homebrew name when the
  catalogue entry is missing (or you prefer not to pick one)
- **Picking a class** adds its level 1 features, and **picking a subclass** adds
  the features it grants at the level it is chosen
- **Your character's art, large** on the Story page, beside their
  appearance - framed the way you chose (click it to choose)

## With the SRD 5.2 pack

The [`dnd-5e-srd`](../../content-packs/dnd-5e-srd/) pack carries the SRD's
classes, its subclasses and every class and subclass feature, species and
their traits,
backgrounds, feats, all of its spells, its equipment (weapons with damage,
properties and mastery; armour with its AC, Strength and Stealth) and its
magic items.

## Licence

The SRD 5.2 is published under **CC BY 4.0**, which permits redistribution and
adaptation with attribution.

The credit Grimoire displays, reproduced in `attribution`:

> This work includes material from the System Reference Document 5.2 ("SRD 5.2")
> by Wizards of the Coast LLC, available at https://www.dndbeyond.com/srd. The
> SRD 5.2 is licensed under the Creative Commons Attribution 4.0 International
> License, available at https://creativecommons.org/licenses/by/4.0/legalcode.

- Licence: <https://creativecommons.org/licenses/by/4.0/>
- SRD: <https://www.dndbeyond.com/srd>

This sheet reproduces the *structure* of a character, not the text of the rules.
No artwork or page scans are included. A content pack carrying SRD entries
themselves is a separate download and carries the same notice.
- **What the party shares** (1.88.0): Coins is now Personal coins. For a
  character in a campaign with a GM besides its player, the sheet adds Party
  coins (shared by the whole table, with who changed them last and a history)
  and Party Magic Items (every magic item on the party's active characters,
  with its owner and whether it is attuned). Needs the Grimoire fork from
  `2f8f2640`

- **Phone layout and species spells** (1.89.0): on a phone, Gear leaves the
  catalogue columns to the row details so names and Qty read, and each level
  of Level-ups is a small card. *Species (chosen later)* no longer carries
  spell grants of its own (picking the lineage already gives them), and the
  missing species spells action no longer reads the list it adds to.

- **Temporary ability changes** (1.90.0): − and + beside each ability score
  change it for a while (`<ability>_temp`, added to the score, never below 1);
  while it is not 0 the caption shows Temp with the change and a ↺ button that
  takes it back. The Items column in Story leaves it out. Needs the Grimoire
  fork from `660c4c92` (up to 60 actions).
