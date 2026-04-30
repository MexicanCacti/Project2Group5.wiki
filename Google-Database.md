# Part1:
The 'Google Database' chosen was Firebase's Firestore with Firebase Storage for image files.

We were drawn to Firestore since our planned database structure seemed to work well with the document and collections systems of Firestore. Also, Firestore's implicit document/collection creation was a plus. 

## Database Structure
Note: (c) = Collection, (d) = document

users(c) -> [username](d) -> images & pages & stories & characters (c) -> (d) for each collection item
<img width="1539" height="232" alt="image" src="https://github.com/user-attachments/assets/a2c3bd25-7a4b-42e4-9e1e-861b4875df4c" />

### Explanation of the most important/used fields
#### users -> Self-explanatory, each new user in the system gets a document whose key is their username

#### [username] -> Each user gets a document that contains the following fields:

key = username
* username
* hashed password
* OAuth refresh token & expire timer
* PickerSessionID
* PickerSessionURI

The OAuth refresh token is used to retrieve access tokens when interacting with Google's APIs without needing to reauthenticate the user.

The PickerSession fields are used for interacting with the Google Photos api when selecting images

#### Images -> Every image the user creates/uploads has a document that is stored in this collection. Contains the following fields:

key = sourceID
* alias -> How the user refers to the image when creating stories
* publicUrl -> Access to the publicUrl allows the retrieval of images from cloud storage (Firebase Storage)

#### Characters -> Every character the character uploads has a document that is stored in this collection. Contains the following fields:

key = characterID
* sourceID -> For looking up the image associated with the character
* storyList -> List of storyIDs the character is a part of

#### Pages -> Every page that is created in a story is stored in this collection. Contains the following fields:

key = pageID
* audioPrompt -> The text input the user gave to generate the page's image
* pageNumber
* sourceID -> For looking up the image associated with the page

#### Stories -> Every story the user creates has a document that is stored in this collection. Contains the following fields:

key = storyID
* characterList -> Stores a list of characterIDs for looking up the characters in the story
* description
* pageCount
* pageList -> Stores a list of pageIDs for looking up the pages in the story
* title


