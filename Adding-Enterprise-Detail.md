At the time of writing, the only way for an administrator to add or update _Back on Track_ enterprise detail is by directly adding or changing data in the database using SQL scripts, and by adding and deleting media items using through the Azure portal.

Data fields that can be added: 
* __Enterprise__ 
* __Participant__ 
* __Place__ 
* __PathPoint__ 
* __MediaItem__ 
* __MediaItemType__
 
### Adding a new Enterprise. 
An enterprise represents a complete social enterprise at a location to facilitate social work to help people in need. An enterprise can have many participants. Each enterprise has five values to input.
* __Name__: The Name of the enterprise which could include the regional area in which the enterprise is located. 
* __Password__: For privacy some enterprises will be password protected. If a password is not relevant to the enterprise then ignore this value.
* __CoverImageURL__: A URL link to an image where an appropriate cover image will be located.
* __CoverImageFilename__:  An appropriate filename for the cover image that will be used to save it to the device.
* __ModifiedUTC__: Just use GETUTCDATE()    
```
Insert Into Enterprise(Name, Password, CoverImageURL, CoverImageFilename, ModifiedUTC) 
    Values ('Enterprise Name', 'qwerty1', 'https://somewhere.blob.core.windows.net/blobs/f661ac1e-7feb-4a3e-a9fe-2e6f1187d6e0.jpg', 'f661ac1e-7feb-4a3e-a9fe-2e6f1187d6e0.jpg', GETUTCDATE()); 
```
### Adding a new Participant. 
A participant represents a person helped by someone at an enterprise who has multiple stories or places at the enterprise. A participant _can_ reflect two or more people's journey.
* __EnterpriseId__: Use a select statement to find the Enterprise ID that the participant is from. 
* __Name__: The first _and/or_ second name of the participant. These names __can__ be pseudonyms if privacy is an issue.  
* __Bio__: A brief description of the participant to encourage the user to select this participants journey and learn more. Currently unused in the app.  
```
Insert Into Participant(EnterpriseId, Name, Bio) 
    Values ((select Id from Enterprise where Name = 'Enterprise Name'), 'John Smith', 'John is a man with a story.'); 
```
### Adding a new Place. 
A place is a chapter or story in the participants journey. A Place is strongly associated with a location that will be shown on the map.
* __ParticipantId__: Use a select statement to find the Participant ID that the place is from. 
* __SequenceNumber__: The chapter number. Its important that you don't make the sequence incorrect or the Path Points will be incorrect too. 
* __Name__: The Chapter title. 
* __Latitude__: The exact latitude value of the location. 
* __Longitude__: The exact longitude value of the location. 
* __Description__: A detailed explanation of the participants journey at the given point.  
```
Insert Into Place (ParticipantId, SequenceNumber, Name, Latitude, Longitude, Description)
    Values((select Id from Participant where Name = 'John Smith'),  1, 'Johns visits a friend', -10.1234, 140.5678, 'Some stuff happens. Then some more stuff. Which leads to this happening.');
```
### Adding a new Pathpoint. 
A pathpoint is a line between two given locations. A pathpoint exists so the user can walk from location to another as they go on a journey with the application and hearing the participants story. 
* __ParticipantId__: Use a select statement to find the Participant ID that the place is from. 
* __SequenceNumber__: Used to draw the correct lines between the points.
* __Latitude__: The exact latitude value of the path point.
* __Longitude__: The exact longitude value of the path point.
```
Insert Into PathPoint(ParticipantId, SequenceNumber, Latitude, Longitude)	
    Values ((select Id from ParticipantId where Name = 'John Smith'), 1, -10.2121, 140.2311);
```
### Adding a new MediaItem. 
TODO.
### Adding a new MediaItemType.
TODO.