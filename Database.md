A SQL Azure database in the Cloud will store the app's structured data in a relational manner.

[[Resources/database-diagram.jpg]]

## Tables
Tables include the following:
### Enterprise
Represents a social enterprise. Likely to be specific to a certain geographical location, and will contain one or more participant stories. Some enterprises may be locked down with a password, in which case, the password will be stored in this table. Given that this password will not be as sensitive as a user's password and the damage if it were leaked is minimal (the password could be easily changed), the password will be stored within this table as plain text rather than being hashed.

### Participant
Represents a participant at an enterprise whose story has been included in the app. The table will contain some basic details about the participant not specific to any places that make up their story. Of course, the 'Image' attribute will contain a URL reference to an image stored in [[Cloud Storage]], and the binary data will not be included in the database (as with all media in this application).

### Place
Represents a physical place that is part of a participant's story. The SequenceNumber attribute allows a participant's places to be organised into a sequence.

### PathPoint
Represents a coordinate point in a path taken to move through a participant's story. By joining up all path points for a participant by sequence number, one can trace their story.

### MediaItem
Represents a media item available at a place. Storing this as a separate table will allow multiple images, audio and snippets to potentially be tied to a place in the future. This table only stores image metadata, and includes a URL reference to the actual binary data which is stored in [[Cloud Storage]].

### MediaItemType
Represents a type of media item. This could include
* Image
* Video
* Audio

and perhaps other types in the future.