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

