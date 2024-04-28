# event param block (moon and patrol):
```py
       "disaster": [
           {
               "disaster_type": ["wildfire"],
               "progression": ["chosen_#", "trigger_events", "progress_events", "conclusion_events"],
           }
```
***

### disaster_type: list[str]
> the name of the disasters that trigger this event (lowercase, underscore instead of spaces)

***

### progression: list[str]
> marks when the event is allowed to trigger

| string     | effect                                                                                                                                                                                                                        |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| chosen_#   | This event can occur during the "chosen" moons.  # must be an integer coinciding with the "chosen" moon that the event should occur on.  If the event can occur on any "chosen" moon, then use just `chosen` instead.         |
| trigger    | This event occurs on the "trigger" moon                                                                                                                                                                                       |
| progress_# | This event can occur during the "progress" moons.  # must be an integer coinciding with the "progress" moon that the event should occur on.  If the event can occur on any "progress" moon, then use just `progress` instead. |
| conclusion | This event can occur on the "conclusion" moon.                                                                                                                                                                                |

***