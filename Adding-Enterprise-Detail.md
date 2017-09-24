At the time of writing, the only way for an administrator to add or update _Back on Track_ enterprise detail is by directly adding or changing data in the database using SQL scripts, and by adding and deleting media items using through the Azure portal.

## Adding media items using the Azure Portal
Media, including the icon or cover image for each enterprise, and the photos, videos and audio items at each place, can be added to Azure Blob Storage using the Azure Portal. It is strongly recommended that before uploading media you rename it to include a GUID in its name generating a unique GUID using whatever method is suitable (e.g. using a site such as [this](https://www.guidgenerator.com/online-guid-generator.aspx)). This will prevent people being able to guess the URL of your media and bypassing the API security.

Once media has been prepared, log onto the Azure portal at [portal.azure.com](portal.azure.com).
Sign into your Azure portal and select from the sidebar Resource groups.

[[/Resources/fe_1.png]]

Select the resource group that matches your application name.

[[/Resources/fe_2.png]]

Select the item that is of type: Storage account. 

[[/Resources/adding_enterprise_detail01.png]]

From here you will be presented with an interface similar to the following:

[[/Resources/adding_enterprise_detail02.png]]

Azure allows binary media files - blobs - to be organised into containers, which are a bit like folders. The simplest way to organise media for Back on Track is to create a single Container called 'blobs', and to put all media into that folder. A Container can be easily created by clicking the *+ Container* button and following the prompts. Once the container has been created, one can click on it to open it, and view the files currently stored in it.

[[/Resources/adding_enterprise_detail03.png]]

From here one can view and delete existing media items, and also upload new ones. Click the "Upload" button, and follow the prompts to upload media items to the blob container.

[[/Resources/adding_enterprise_detail03.png]]
[[/Resources/adding_enterprise_detail04.png]]

After uploading a media item, select it to view and copy its URL.

[[/Resources/adding_enterprise_detail05.png]]

Note: when uploading an image of a particular orientation, make sure that the image itself is actually rotated, and that you are not simply modifying the EXIF data. In the past, images have appeared with the wrong orientation on Android devices - see [this bug](https://tree.taiga.io/project/danielelkington-mapping-wellbeing-for-social-enterprises/task/227).

## Adding data using SQL Scripts

SQL scripts can be created to add the structured data for an enterprise. After connecting to the database using steps 1-4 as described [here](Database-Setup), one can run scripts similar to [the sample one in the code repository](https://github.com/danielelkington/mapping-wellbeing-social-enterprise/blob/master/Database/insert_reference_data.sql). A detailed description of how to add data to each table follows.

Data fields that can be added: 
* __Enterprise__ 
* __Participant__ 
* __Place__ 
* __PathPoint__ 
* __MediaItem__ 
 
### Adding a new Enterprise. 
An enterprise represents a complete social enterprise at a location to facilitate social work to help people in need. An enterprise can have many participants. Each enterprise has five values to input.
* __Name__: The Name of the enterprise which could include the regional area in which the enterprise is located. 
* __Password__: For privacy some enterprises will be password protected. If a password is not relevant to the enterprise then ignore this value.
* __CoverImageURL__: A URL link to an image where an appropriate cover image will be located - probably from Azure Blob storage.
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
A MediaItem is an image, video, or audio item at a place.
* __PlaceId__: Use a select statement to find the Place ID that the media item is at. 
* __MediaItemTypeId__: Use a select statement to get the correct MediaItemType representing Image, Video or Audio.
* __Name__: A very small name displayed below the media item to help the user navigate to it.
* __Filename__: An appropriate filename for the media item that will be used to save it to the device.
* __URL__: A URL link to the media item - probably from Azure Blob storage.
```
insert into MediaItem(PlaceId, MediaItemTypeId, Name, Filename, URL)
	values ((select Id from Place where SequenceNumber = 1 and Name = 'John visits a friend'), (select Id from MediaItemType where Name = 'Image'), 'House', 'f0103c37-5ae9-4d43-bf66-4c07d751214e.png', 'https://backontrack.blob.core.windows.net/blobs/f0103c37-5ae9-4d43-bf66-4c07d751214e.png');
```