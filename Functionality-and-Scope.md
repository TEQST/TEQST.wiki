# User Roles
There are 3 roles a user can have. They are:
1. **Speaker**: This is the default. Anyone who registers themself is a speaker. They can see their profile info and create sentencerecordings.
2. **Publisher**: Additionally to speaker functionality, a publisher can create folders, upload texts into folders and share folders with other users, so that they can create sentencerecordings for the uploaded texts. An admin can elevate a speaker's role to publisher.
3. **Admin**: An admin is also a speaker and has access to the admin interface. An admin can make themself publisher, but does not have to.

# Managing Folders and Texts as a Publisher
A Publisher has a designated tab to manage folders and texts. Initially there is an empty root directory. A Publisher can create a folder tree of arbitrary depth and give the folders (almost) arbitrary names. Once they create a text inside a folder, that folder becomes a so called sharedfolder (as opposed to a regular folder). A sharedfolder can only contain texts and no further folders, while a regular folder can only contain other folders and no texts. Therefore the type of a folder (either regular or shared) is practically determined by the first object (folder or text) which is created inside of it.

A sharedfolder can be shared with other users, who will then have access to it and are thus able to create recordings for the texts inside the folder. There are two ways to share a sharedfolder.
1. Making it public: The sharedfolder will now appear in the *public folders* section in the speak tab (the leftmost tab) **for all users**.
2. Privately sharing it with specific users: Only selected users will have access to this sharedfolder. Only they will see the sharedfolder in their speak tab.

In addition to being able to share a sharedfolder, a publisher can also see statistics of a sharedfolder. These include information about which texts users have finished recording or their progress and information about how much time they spent recording. Moreover the publisher can view each text they have uploaded into the sharedfolder, select a speaker and listen to any of their sentencerecordings. Lastly, a publisher can download all recording data of a sharedfolder in a zip file.

# Creating Recordings as a Speaker (or also Publisher)
Recordings are created in the speak tab, which is the leftmost tab. Public sharedfolders can be accessed through the *public folders* section and privately shared sharedfolders can be accessed by selecting the corresponding publisher. Inside a sharedfolder time and progress statistics are provided. Recordings can be created by selecting a text inside a sharedfolder. For information on how to create recordings see [this wiki page](https://github.com/TEQST/TEQST/wiki/Recording-audio-data).