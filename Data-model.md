# Entity relationship

[![ER diagram](https://www.plantuml.com/plantuml/png/ZP5DJiCm48NtFeNNIBv3owwiMC01BC-G3l9FDHuBLGbtnqwfWgahTPLvofllPLvsMInB2LvX59ApVi_8UbPQFsc2-Z1cdQCDgBxLrVNAzepyaWf7wmVsKYa7s3RRu1Yj8EpbXlDcUK8PO3ul0O-J3e9Xm94ru1S3c1tJIIZ5YwwiPvmevYgRs3kNmibJFYByJu01dMhebMtbRaqLYpdhkR-ihykOjht-WsKnaBwYMUOUephLR4pJKQglQrFz5Ssr6Lf9QXkxbp0Exs-u_GIF7tBFlCC89VWV)](https://www.plantuml.com/plantuml/uml/ZP5DJiCm48NtFeNNIBv3owwiMC01BC-G3l9FDHuBLGbtnqwfWgahTPLvofllPLvsMInB2LvX59ApVi_8UbPQFsc2-Z1cdQCDgBxLrVNAzepyaWf7wmVsKYa7s3RRu1Yj8EpbXlDcUK8PO3ul0O-J3e9Xm94ru1S3c1tJIIZ5YwwiPvmevYgRs3kNmibJFYByJu01dMhebMtbRaqLYpdhkR-ihykOjht-WsKnaBwYMUOUephLR4pJKQglQrFz5Ssr6Lf9QXkxbp0Exs-u_GIF7tBFlCC89VWV)

# Tables

## User

See [Next Auth](https://next-auth.js.org/adapters/models)

## PrayerJournal

Represents a prayer journal, which is owned by one user and can be shared to other users

- `userId` - the user who created (and thus owns) the prayer journal

## PrayerJournalAccess

Records of additional users who has access to the prayer journal

## PrayerTarget

Represents a person or a group of persons to pray for.

## PrayerItem

Represents a definite item or goal to pray for the prayer target

- `dataBegins` - when did the group started to pray for this item
- `dateAccomplished` - when was the prayer item answered

## Prayed

Represents a day when the group prayed for the prayer item