# Interaction Choices
> Descriptor depends on relationship with the other Clan.  Negative interaction is listed first, positive interaction is listed second

- ally
  - offend
  - praise
- neutral
  - provoke
  - befriend
- hostile
  - declare war/antagonize (declare war only appears if hostile, but not currently warring)
  - appease

> Interactions will have a chance to fail or succeed.  A failure results in the opposite intended effect occurring.  Chance of failure is altered by the comparison between the player Clan temperament and the other Clan temperament.

# Events
After choosing an interaction, the interaction choice will be noted on screen.  Choices can be changed up until timeskip is made.  Upon timeskip, the chosen interaction event displays as a moon event.

These should be flavored as occurring during the Gathering and should specify as such by mentioning the Gathering within the event. Event failure or success and consequential rel changes are noted in extra text that will be automatically appended to the end of the event.

## Event Format
```py
  {
    "interaction_type": "",
    "event_text": "",
    "rel_change": 0,
    "m_c": {
      "status": [],
      "age": [],
      "trait": [],
      "skill": []
    },
    "player_clan_temper": [],
    "other_clan_temper": []
  }
```

***

### interaction_type: str
> The type of interaction.  Each level of relationship with other clans has a matching positive and negative interaction type.  They are as follows:

- ally
  - negative: "offend"
  - positive: "praise"
- neutral
  - negative: "provoke"
  - positive: "befriend"
- hostile
  - negative: "antagonize"
  - positive: "appease"

***

### event_text: str
> The event text string.  Uses same abbrs as moon events.  m_c for main cat, o_c for other_clan (NOT o_c_n)

### rel_change: int
> How much this event changes the relationship with the other clan. 
>
>Negative interactions give negative rel changes on success, positive or no rel changes on failure.  Positive interactions give positive rel changes on success, negative or no rel changes on failure.  Generally, failure changes should not be larger than success changes.
>
> Remember that clan relations operate on a 1-30 scale, so even small changes have a fairly large impact.

***

### m_c: dict[various]
> Dictates what cats are allowed to use this event.  If a parameter is not used, delete it.  The only thing that must be kept is the `"m_c": {}`.
```py
    "m_c": {
      "status": [],
      "age": [],
      "trait": [],
      "skill": []
    }
```
> **status: list[str]** - list of statuses allowed.  In addition to leader, the following statuses can be sent to the Gathering in the leader's stead: ["leader", "deputy", "medicine cat", "medicine cat apprentice", "mediator", "mediator apprentice", "warrior", "elder"]

> **age: list[str]** - list of ages allowed.  Ages from adolescent to senior can be sent to the Gathering as per statuses listed above.

> **trait: list[str]** - list of traits allowed

> **skill: list[str]** - list of skills allowed

***

### player_clan_temper: list[str]
> List of allowed player clan temperaments.  Possible tempers are as follows:

|                 | low aggression | mid aggression | high aggression  |
|-----------------|----------------|----------------|------------------|
| **low social**  | cunning        | proud          | bloodthirsty     |
| **mid social**  | amiable        | stoic          | wary             |
| **high social** | gracious       | mellow         | logical          |

***

### other_clan_temper: list[str]
> List of allowed other clan temperaments.  Possible tempers are same as above.