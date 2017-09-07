This page will include a detailed instructions on all data entry into the BackOnTrack database. All BackOnTrack details are added through SQL. 

Data fields that can be added: 
* __Enterprise__ 
* __Participant__ 
* __Place__ 
* __PathPoint__ 
* __MediaItem__ 
* __MediaItemType__
 
### Adding a new Enterprise. 
An enterprise is a location to facilitate social work help to people in need. An enterprise can have many participants. Each enterprise has five values to input.  
* __Name__: The Name of the enterprise this could include the regional area the enterprise is located. 
* __Password__: For privacy some enterprises will be password protected. If a password is not relevant to the enterprise then ignore this value. 
* __CoverImageURL__: A link to a BLOB where an appropriate cover image will be located.
* __CoverImageFilename__:  It's strongly recommend that you use a GUID for the image file name. 
* __ModifiedUTC__: Just use GETUTCDATE()    
```
Insert Into Enterprise(Name, Password, CoverImageURL, CoverImageFilename, ModifiedUTC) 
    Values ('Enterprise Name', 'qwerty1', 'https://somewhere.blob.core.windows.net/blobs/GUID.jpg', 'GUID.jpg', GETUTCDATE()); 
```
### Adding a new Participant. 
A participant stores a persons story. A participant _can_ reflect two or more peoples journey but they are treated as the one single story. 
* __EnterpriseId__: Use a select statement to find the Enterprise ID that the participant is from. 
* __Name__: The first _and/or_ second name of the participant. These names __can__ be pseudonyms if privacy is an issue.  
* __Bio__: A brief description of the participant to encourage the user to select this participants journey and learn more.  
```
Insert Into Participant(EnterpriseId, Name, Bio) 
    Values ((select Id from Enterprise where Name = 'Enterprise Name'), 'John Smith', 'John is a man with a story.'); 
```
### Adding a new Place. 
A place is a chapter in the participants journey. Place is strongly associated with a location that the application will identify. 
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
* __SequenceNumber__: The chapter number. Its important that you don't make the sequence incorrect or the Path Points will be incorrect. 
* __Latitude__: Use a select statement to find the Latitude that the point is from. 
* __Longitude__: Use a select statement to find the Longitude that the point is from. 
```
Insert Into PathPoint(ParticipantId, SequenceNumber, Latitude, Longitude)	
    Values ((select Id from ParticipantId where Name = 'John Smith'), 1, (Select Latitude From Place Where ParticipantId = 'John Smith' and SequenceNumber = 1), (Select Longitude From Place Where ParticipantId = 'John Smith' and SequenceNumber = 1));
```
### Adding a new MediaItem. 
TODO.
### Adding a new MediaItemType.
TODO.
