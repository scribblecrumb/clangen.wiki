# Event Format:
```
  {
    "event_id": "",
    "biome": [],
    "camp": [],
    "season": [],
    "tags": [],
    "weight": 0,
    "event_text": "event text here",
    "new_accessory": [],
    "cat": {
      "age": [],
      "status": [],
      "relationship_status": [],
      "skill": [],
      "not_skill": [],
      "trait": [],
      "not_trait": [],
      "backstory": [],
      "dies": false
    },
    "other_cat": {
      "age": [],
      "status": [],
      "relationship_status": [],
      "skill": [],
      "not_skill": [],
      "trait": [],
      "not_trait": [],
      "backstory": [],
      "dies": false
    },
    "new_cat": [
      []
    ],
    "injury": [{
      "cats": [],
      "injuries": [],
      "scars": [],
      "history:": {
        "scar": "",
        "reg_death": "",
        "lead_death": ""
      }
    }
    ],
    "relationships": [
      {
        "cats_from": [],
        "cats_to": [],
        "mutual": false,
        "values": [],
        "amount": 0
      }
    ],
    "outsider": {
      "current_rep": [],
      "changed": 0
    },
    "other_clan": {
      "current_rep": [],
      "changed": 0
    }

  }
```

***

## event_id:str
>
the event_id is a unique string used to identify the event. It does not affect event behavior, but it allows us to easily find events.

> An event_id is formatted as following: `biome_type_enemy_seasondescription#`, enemy and season are optional (some events do not have a specific enemy or season), # is a number at the end of the descriptive section starting at 1 and incrementing up as you create new versions of that event. 
>- If you are making new_cat or other_clan events, please include if the event is hostile/neutral/welcoming or hostile/neutral/allies in the ID
>- If the event is under some kind of constraint, like being skill locked or relationship locked, please indicate that in the ID 

| Abbreviations |      Meaning                     |
|---------------|----------------------------------|
| mtn           | appears in the mountainous biome |
| pln           | appears in the plains biome      |
| fst           | appears in the forest biome      |
| bch           | appears in the beach biome       |
| wtlnd         | appears in the wetlands biome    |
| dst           | appears in the desert biome      |
| gen           | appears in any biome             |
| death         | death type event                 |
| injury        | injury type event                |
| new_cat       | new_cat type event               |
| misc          | any event type that does not fit into the preceding three       |

Example:
##TODO: write example

How to make sure your patrol_id is unique:
> ctrl (or command) + f through the .json file you're writing the event into. As each event_id contains the biome & type within it and we have different jsons for different biomes/patrol types/seasons, if your potential event_id isn't in the json already, your event_id will be unique.

>[!WARNING]
>No NSFW event_ids. No exceptions.

***
## biome:list[str]
>This controls the biome the event appears in. 

| string        | use                              |
|---------------|----------------------------------|
| "mountainous" | appears in the mountainous biome |
| "plains"      | appears in the plains biome      |
| "forest"      | appears in the forest biome      |
| "beach"       | appears in the beach biome       |
| "wetlands"    | appears in the wetlands biome    |
| "desert"      | appears in the desert biome      |
| "any"         | appears in any biome             |

Please have a look at the [full biome differences list](https://github.com/ClanGenOfficial/clangen/wiki/%5BWriting%5D-%E2%80%90-Basic#clangen-biomes) when thinking about writing patrols. 

***

## camp:list[str]
>This controls the camp that the event can appear in.  Some camps have very unique locales that can provide inspiration for new events, however, events appropriate for the Tidal Caves may not be appropriate for the Shipwreck, thus we want to specify.

##TODO: insert table listing various camps

***

## season:list[str]
>List of seasons in which the event may occur.

*** 

## tags:list[str]
>Tags are used for some filtering purposes.

| string        | use                                                                                                                                                                                |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| war           | event can only occur if a war is ongoing                                                                                                                                           |
| classic       | event only occurs in classic mode                                                                                                                                                  |
| murder        | event is a murder                                                                                                                                                                  |
| murder_reveal | event is a murder reveal                                                                                                                                                           |
| all_lives     | used for leader deaths, leader loses all lives to this event                                                                                                                       |
| some_lives    | used for leader deaths, leader loses some, but not all, lives in this event                                                                                                        |
| low_lives     | used for leader deaths, event only occurs if leader is already low on lives                                                                                                        |
| clan_kits     | event only occurs if the clan has living cats, use for events where the kit is not the m_c or r_c, but rather is mentioned in some other manner (i.e. two cats watching kits play) |
| adoption      | marks the event as a kit adoption                                                                                                                                                  |
| old_age       | use for death by old age, only allows the event if the cat is sufficiently old                                                                                                     |

***

## weight:int
>Controls how common an event is.  A "normal" event would be ~20.  A lower number makes the event less common, and a higher number makes the event more common.

***

## event_text:str
>The text that appears within the event list when the event occurs.

## new_accessory:list[str]
>If the event gives a new accessory, list possible new accessories here (one will be chosen from the list).

##TODO: need to make an accessory tag list

## cat:dict[str, various]
>Specifies the requirements for the main cat of the event. 
>
>**age:[list]** : a list of ages the cat can be - as events are already separated by rank, this is most useful for specifying things like young elders or old apprentices.
>
>**status:[list]** : a list of statuses a cat can be - as events are already separated by rank, this is most useful for specifying things like warriors vs. deputies or med cats vs. med cat apprentices.
>
>**relationship_status:[list]** : dictates what relationships this cat must have towards the other_cat.  Do not use this section if there is no other_cat in the event.

| string                |                                                                                                                                   |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| siblings              | cat and other_cat are siblings                                                                                                    |
| mates                 | cat and other_cat are mates                                                                                                       |
| parent/child          | cat is the parent of other_cat                                                                                                    |
| child/parent          | cat is the child of other_cat                                                                                                     |
| app/mentor            | cat is the apprentice of other_cat                                                                                                |
| mentor/app            | other_cat is the mentor of cat                                                                                                    |
| "romantic_{value}"    | Value is an integer between 0 and 100. Every patrol member must have more than {value} romantic-like to all other patrol members. |
| "platonic_{value}"    | Value is an integer between 0 and 100. Every patrol member must have more than {value} platonic-like to all other patrol members. |
| "dislike_{value}"     | Value is an integer between 0 and 100. Every patrol member must have more than {value} dislike to all other patrol members.       |
| "comfortable_{value}" | Value is an integer between 0 and 100. Every patrol member must have more than {value} comfort to all other patrol members.       |
| "jealousy_{value}"    | Value is an integer between 0 and 100. Every patrol member must have more than {value} jealousy to all other patrol members.      |
| "trust_{value}"       | Value is an integer between 0 and 100. Every patrol member must have more than {value} trust to all other patrol members.         |

>**skill[list]** : cat must possess at least one skill from this list
>
>**not_skill[list]** : cat cannot possess any of the skills on this list
>This is mostly useful in cases where a cat can have any skill except one or two, in which case you would need to list those few skills here, but would not have to list all the other skills in the skill parameter.  Cats are also capable of having multiple skills, so it can be valuable to specify if a cat with an allowed skill should still be prevented from this event due to possessing a second, un-allowed skill.
>
>**trait[list]** : cat must possess at least one trait from this list
>
>**not_trait[list]** : cat cannot possess any of the traits on this list
>This is mostly useful in cases where a cat can have any trait except one or two, in which case you would need to list those few traits here, but would not have to list all the other traits in the skill parameter.  
>
>**backstory[list]** : cat must possess a backstory from this list
>
>**dies[bool]** : the cat will die due to this event

***

## other_cat:dict[str, various]
>Specifies the requirements for the other cat of the event.  If there is no other_cat in the event, then do not include this parameter. 
>
>**age:[list]** : a list of ages the cat can be - as events are already separated by rank, this is most useful for specifying things like young elders or old apprentices.
>
>**status:[list]** : a list of statuses a cat can be - as events are already separated by rank, this is most useful for specifying things like warriors vs. deputies or med cats vs. med cat apprentices.
>
>**relationship_status:[list]** : dictates what relationships the other_cat must have towards the main cat.  Note that this is not identical to the tag list from the cat block.  If you wish to dictate relationships like "siblings", "mates", ect. then you must do so within the cat blck, not the other_cat block.

| string                |                                                                                                                                   |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| "romantic_{value}"    | Value is an integer between 0 and 100. Every patrol member must have more than {value} romantic-like to all other patrol members. |
| "platonic_{value}"    | Value is an integer between 0 and 100. Every patrol member must have more than {value} platonic-like to all other patrol members. |
| "dislike_{value}"     | Value is an integer between 0 and 100. Every patrol member must have more than {value} dislike to all other patrol members.       |
| "comfortable_{value}" | Value is an integer between 0 and 100. Every patrol member must have more than {value} comfort to all other patrol members.       |
| "jealousy_{value}"    | Value is an integer between 0 and 100. Every patrol member must have more than {value} jealousy to all other patrol members.      |
| "trust_{value}"       | Value is an integer between 0 and 100. Every patrol member must have more than {value} trust to all other patrol members.         |

>**skill[list]** : cat must possess at least one skill from this list
>
>**not_skill[list]** : cat cannot possess any of the skills on this list
>This is mostly useful in cases where a cat can have any skill except one or two, in which case you would need to list those few skills here, but would not have to list all the other skills in the skill parameter.  Cats are also capable of having multiple skills, so it can be valuable to specify if a cat with an allowed skill should still be prevented from this event due to possessing a second, un-allowed skill.
>
>**trait[list]** : cat must possess at least one trait from this list
>
>**not_trait[list]** : cat cannot possess any of the traits on this list
>This is mostly useful in cases where a cat can have any trait except one or two, in which case you would need to list those few traits here, but would not have to list all the other traits in the skill parameter.  
>
>**backstory[list]** : cat must possess a backstory from this list
>
>**dies[bool]** : the cat will die due to this event

***

## new_cat:list[list[str]]
>Optional. Adds a new cat, either joining the clan or as an outside cat. 
>
>Format:
>
>```
>[
>	[cat details],
>	[cat 2 details]
>]
>```
>
>You are able to refer to new-cats in several places, including injuries, relationships, ect. The {index} value  corresponds to their index value on this list. Remember, computers start counting from 0. So the first entry in the list is 0, the second is 1, and so on. 
>
>You can include the following details:

| string                                      | effect                                                                                                                                                                                                                                                                                                                                                               |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| "male"                                      | Makes the cat male                                                                                                                                                                                                                                                                                                                                                   |
| "female"                                    | Makes the cat female                                                                                                                                                                                                                                                                                                                                                 |
| "can_birth"                                 | If same-sex breeding is OFF, make the cat female. Otherwise, 50 - 50 gender-roll.                                                                                                                                                                                                                                                                                    |
| "new_name"                                  | Ensure the cat takes on a clan-like name                                                                                                                                                                                                                                                                                                                             |
| "old_name"                                  | Ensure the cat keeps their old (maybe loner or kittypet) name. Doesn't work for kittens or litters.                                                                                                                                                                                                                                                                  |
| "kittypet"                                  | Gives the cat a kitty-pet type backstory. If "meeting" is also included, this tag will make the cat an kittypet outsider                                                                                                                                                                                                                                             |
| "loner"                                     | Gives the cat a loner type backstory. If "meeting" is also included, this tag will make the cat an loner outsider                                                                                                                                                                                                                                                    |
| "clancat"                                   | Gives the cat a former-clancat type backstory. If "meeting" is also included, this tag will make the cat a former Clancat outsider.                                                                                                                                                                                                                                  |
| "meeting"                                   | Make the cat an outsider (the patrol just met them, but they didn't join). That cat will never take a new clan-like name.                                                                                                                                                                                                                                            |
| "litter"                                    | Turns a single cat generation into a litter of kittens or newborns. Make sure to have a parent for them!                                                                                                                                                                                                                                                             |
| "status:{some_status}"                      | Cats will join with this status. Include "medicine cat", "apprentice", "mediator", "kitten", "newborn", "medicine cat apprentice", etc, but not leader or deputy. Default for not-litters is warrior. Be very careful specifying both age and status-  there is no extra check to ensure they make sense together.                                                   |
| "age:{some_age}"                            | Cats are "newborn", "kitten", "adolescent", "young adult", "adult", "senior adult", "senior". You can also specify "mate" to put them in the same age-category as the first specified mate, or "has_kits" to generate an age between 14 and 120 moons. Be very careful specifying both age and status-  there is no extra check to ensure they make sense together.  |
| "backstory:{some}, {backstories},{another}" | Comma-separated exact backstories to pick from. Overrides "kittypet", "loner", "clancat"                                                                                                                                                                                                                                                                             |
| "parent:{index},{index}"                    | You can include one or two biological parents. Parents must be created BEFORE children, so the parent details must be listed before the children. If you mark parents, and the child(ren) are young enough, one will be given the "recovering from birth" condition.                                                                                                 |
| "mate:{index},{index}"                      | Indexes of mates. Mates must be created BEFORE the cat with this tag. You can also specify patrol-cats (p_l, r_c, or s_c)                                                                                                                                                                                                                                            |

***

## injury:list[dict[str, various]]
>Optional. Indicates which cats get injured, and how. In classic mode, there are no conditions, so you can include a "scars" line to scar the cat instead. You can include as many of the following blocks (in a list) as you want. 
>
>```py
>{
>	 "cats": [],
>	 "injuries": [],
>	 "scars": [],
>	 "no_results": false
>}
>```
>
>Parameter for each:
>
>**cats: List[str]:** Which cats are injured

| string      |                                   |
|-------------|-----------------------------------|
| cat         | main cat is injured               |
| other_cat   | other cat is injured              |
| n_c:{index} | new cat of given index is injured |

>**injuries: List[str]:** Pool of injures to draw from
>
>[Injury List](https://github.com/ClanGenOfficial/clangen/wiki/%5BWriting%5D-%E2%80%90-Basic#injuries)
>
>The above list includes both singular injuries and injury pools.  Adding an injury pool will allow for any of the injuries within that pool to be possible.  One will be chosen at random.  You don't have to pick just one injury or injury pool, you can include as many as you like!

>**scars: List[str]:** 
>Optional. If in classic mode, a scar is chosen from this pool to be given instead of an injury.  If in expanded mode, a scar is chosen from this pool to possibly be given upon healing their injury.
>
>[Scar List](https://github.com/ClanGenOfficial/clangen/wiki/%5BWriting%5D-%E2%80%90-Basic#scars)

>**history_text: Dict[str, str]:**
Controls the history-text for scars and death. 
>
>Format:
>
>```
>{text_type}: "custom history message"
>```

| text_type    | "custom history message"                            |
|--------------|-----------------------------------------------------|
| "reg_death"  | Death history text for non-leaders. Whole sentence. |
| "lead_death" | Death history text for leaders. Sentence fragment.  |
| "scar"       | Scar history. Whole sentence.                       |

***

## relationships:list[dict[str, various]]
>Optional. Indicates effect on cat relationships. You can include as many of the following blocks as you want, in a list
>
>```
>{
>	 "cats_from": [],
>   "cats_to": [],
>	 "mutual": false
>	 "values" [],
>	 "amount": 5
>}
>```
>
>Parameter for each:

>**cats_from: List[str] :** The cat's whose relationship values are being edited. You are changing how the "cats_from" feels. 

| string      |                                   |
|-------------|-----------------------------------|
| cat         | main cat's feelings are affected  |
| other_cat   | other cat's feelings are affected |
| n_c:{index} | new cat's feelings are affected   |

>**cats_to: List[str] :** The target of the relationship. You can changing how "cats_from" feel about "cats_to"

| string      |                                            |
|-------------|--------------------------------------------|
| cat         | feelings toward the main cat are affected  |
| other_cat   | feelings toward the other_cat are affected |
| n_c:{index} | feelings toward the new cat are affected   |

>**mutual: bool :** Optional. Controls if the relation effect will be applied in both directions. 

| bool  |                                                                                                                                              |
|-------|----------------------------------------------------------------------------------------------------------------------------------------------|
| true  | Relationship effects will be applied in both directions. Equivalent to repeating the relation block with "cats_from" and "cats_to" swapped.  |
| false | Default. Relationship effects will be applied in a single direction.                                                                         |

>**values: bool :** Controls which relationship values are affected.

| string     |                                                                                                                                                                                                                            |
|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| "romantic" | Romantic-like is affected. Be careful with this one! There is no automatic check to ensure the cats are potential mates. See "tags" and ensure that the correct tags are added, and "cats_to" and "cats_from" are correct. |
| "platonic" | Platonic like is effected                                                                                                                                                                                                  |
| "dislike"  | Dislike (hate) is effected                                                                                                                                                                                                 |
| "comfort"  | Comfort (comfortable) is effected                                                                                                                                                                                          |
| "jealous"  | Jealousy is effected                                                                                                                                                                                                       |
| "trust"    | Trust (reliance) is effected                                                                                                                                                                                               |
| "respect"  | Respect (admiration) is affected.                                                                                                                                                                                          |

>**amount: int :** Exact amount the relationship value will be affected. Can be positive or negative. 

| int           |                                                                                                                                |
|---------------|--------------------------------------------------------------------------------------------------------------------------------|
| {any integer} | The amount the relationship will be affected. 5 is a normal amount, and 15 is a large amount. Try to stay within those bounds. |

***

## outsider:dict[str, various]
>Dictates what reputation the clan is required to have with outsiders as well as how that reputation changes due to the event.
>
>**current_rep:[list[str]]:**  
>
>**changed:int:**

***

## other_clan:dict[str, various]
>Dictates what reputation the clan is required to have with the other clan as well as how that reputation changes due to the event.
>
>**current_rep:[list[str]]:**  
>
>**changed:int:**

***
