# Entity relationship

[![ER diagram](https://www.plantuml.com/plantuml/png/ZP5DReCm48NtFWNhIhv3qXrTL5qq1nZPh-3AFz5uI1M5thqO4X48aRfYFl5cFcROPI6MBdY5A4xErI63gukggfVAsU6XzLX72b2_wfRwO3g3trB7aVn6lClWsiwTfJ0C4jYz34HiMdUwWaadS1semO7zW-IJk85iEBud-pyrwx6r86mCbT5sdMcH3RkZk1Gd9i4h6XVpW0NsngHmz2wtA1rqX-z9aDTMks5qWd3paJmzyg12pgL_lVfyRArBz_W7-rxRz1DrVrcEKGigCNPDAtDkEhUwXvAQ0-LmQYuNB-ssVBd3uoTuVCcpy0xHTi7_0G00)](https://www.plantuml.com/plantuml/uml/ZP5DReCm48NtFWNhIhv3qXrTL5qq1nZPh-3AFz5uI1M5thqO4X48aRfYFl5cFcROPI6MBdY5A4xErI63gukggfVAsU6XzLX72b2_wfRwO3g3trB7aVn6lClWsiwTfJ0C4jYz34HiMdUwWaadS1semO7zW-IJk85iEBud-pyrwx6r86mCbT5sdMcH3RkZk1Gd9i4h6XVpW0NsngHmz2wtA1rqX-z9aDTMks5qWd3paJmzyg12pgL_lVfyRArBz_W7-rxRz1DrVrcEKGigCNPDAtDkEhUwXvAQ0-LmQYuNB-ssVBd3uoTuVCcpy0xHTi7_0G00)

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