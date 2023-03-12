# Entity relationship

![ER diagram](https://raw.githubusercontent.com/jemerald/group-prayer-journal/main/prisma/ERD.svg)

# Tables

## User

See [Next Auth](https://next-auth.js.org/adapters/models)

## PrayerJournal

Represents a prayer journal, which is owned by one user and can be shared to other users

- `userId` - the user who created (and thus owns) the prayer journal
- `coverImageUrl` - cover photo (sourced from Unsplash) for the prayer journal, to help user quickly identify the journal

## PrayerJournalAccess

Records of additional users who has access to the prayer journal

## PrayerTarget

Represents a person or a group of persons to pray for.

## PrayerItem

Represents a definite item or goal to pray for the prayer target

- `dataBegins` - when did the group started to pray for this item
- `dateAccomplished` - when was the prayer item answered
- `accomplishedNotes` - optional notes that can be added when the prayer item is accomplished

## Prayed

Represents a day when the group prayed for the prayer item