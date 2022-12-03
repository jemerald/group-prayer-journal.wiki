# Entity relationship

[![ER diagram](https://www.plantuml.com/plantuml/png/TP5DJiCm48NtFeNNIBb3owui40jwW94zf4R-gSOJK9LmTyOfLHBih39FUVEzpCiXCn0FmIkCxFYcpnb9Zqhh9-siFBfkdYC4L3_guNeZk26zf84Y-8Pz4Ch9BfjbC8J0Q8yiogGlCGJeyKo-uhu3zSWDxESzS9TSaKwCeS7XEU0FOp4RSbTsATwri9wnTp6BBE9eJ0fNx_85omQiv6jYpFzJRIFHCOP77l1kbHA5EUknldQfL8YoFV-dQUfi-exTD6unQgEAZLn_OV5j6bPhKLnYM1Mdbd7pqjRXzGtr9tZyu3tp0QCTWly5)](https://www.plantuml.com/plantuml/uml/TP5DJiCm48NtFeNNIBb3owui40jwW94zf4R-gSOJK9LmTyOfLHBih39FUVEzpCiXCn0FmIkCxFYcpnb9Zqhh9-siFBfkdYC4L3_guNeZk26zf84Y-8Pz4Ch9BfjbC8J0Q8yiogGlCGJeyKo-uhu3zSWDxESzS9TSaKwCeS7XEU0FOp4RSbTsATwri9wnTp6BBE9eJ0fNx_85omQiv6jYpFzJRIFHCOP77l1kbHA5EUknldQfL8YoFV-dQUfi-exTD6unQgEAZLn_OV5j6bPhKLnYM1Mdbd7pqjRXzGtr9tZyu3tp0QCTWly5)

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