# Entity relationship

[![ER diagram](https://www.plantuml.com/plantuml/png/ZP0nRaCX44JxFGLr9EvWftEg5Ca1LkpgUoFWMyjIMFwvUp2EvP1Gf69636_4x8gXMaqHE9lOsRqNLdS1vvwSK3kyxpfZOlY4U-fLySpwibRD62VnsYW7UhoyYg2CnhItFvmtr8LjWlcu5VoVT31E4uxrWcyCSGag9vCrtpmQF_CYkO3hPX_2cavHof7fTmDDwD9AxsoqFbDVSTkyod8qlrt6mM1mrroB35l0JpC4-XVX8OTBWXrdgYb-0G00)](https://www.plantuml.com/plantuml/uml/ZP0nRaCX44JxFGLr9EvWftEg5Ca1LkpgUoFWMyjIMFwvUp2EvP1Gf69636_4x8gXMaqHE9lOsRqNLdS1vvwSK3kyxpfZOlY4U-fLySpwibRD62VnsYW7UhoyYg2CnhItFvmtr8LjWlcu5VoVT31E4uxrWcyCSGag9vCrtpmQF_CYkO3hPX_2cavHof7fTmDDwD9AxsoqFbDVSTkyod8qlrt6mM1mrroB35l0JpC4-XVX8OTBWXrdgYb-0G00)

# Tables

## User

See [Next Auth](https://next-auth.js.org/adapters/models)

## PrayerJournal

Represents a prayer journal, which is owned by one user and can be (in the future) shared to other users

## PrayerTarget

Represents a person or a group of persons to pray for.

## PrayerItem

Represents a definite item or goal to pray for the prayer target

- `dataBegins` - when did the group started to pray for this item
- `dateAccomplished` - when was the prayer item answered

## Prayed

Represents a day when the group prayed for the prayer item