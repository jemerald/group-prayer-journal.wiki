# Entity relationship

![ER diagram](https://raw.githubusercontent.com/jemerald/group-prayer-journal/main/prisma/ERD.svg)

# Tables

## User

See [Next Auth](https://next-auth.js.org/adapters/models)

## PrayerJournal

Represents a prayer journal, which is owned by one user and can be shared to other users

- `userId` - the user who created (and thus owns) the prayer journal
- `archivedAt` - date when the journal was archived. Archived journals would no longer be visible to anyone

## PrayerJournalCover

Cover photo (sourced from Unsplash) for the prayer journal, to help user quickly identify the journal

## PrayerJournalAccess

Records of additional users who has access to the prayer journal

## PrayerTarget

Represents a person or a group of persons to pray for.

- `priority` - relative priority of the prayer target in the journal, larger value indicates higher priority
- `archivedAt` - date when the target was archived. Archived targets would no longer be visible to anyone

## PrayerItem

Represents a definite item or goal to pray for the prayer target

- `priority` - relative priority of the prayer item, larger value indicates higher priority
- `dataBegins` - when did the group started to pray for this item
- `dateAccomplished` - when was the prayer item answered
- `accomplishedNotes` - optional notes that can be added when the prayer item is accomplished

## Timeline

History of events recorded against prayer target or item.

- `type=PRAYED` - Represents a day when the group prayed for the prayer item
- `type=NOTE` - A note recorded against a prayer item or prayer target
- `type=ACCOMPLISHED` - Record that a prayer item was accomplished