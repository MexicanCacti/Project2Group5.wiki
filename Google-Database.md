# Part1:
The 'Google Database' chosen was Firebase's Firestore with Firebase Storage for image files.

We were drawn to Firestore since our planned database structure seemed to work well with the document and collections systems of Firestore. Also, Firestore's implicit document/collection creation was a plus. 

## Database Structure
Note: (c) = Collection, (d) = document

users(c) -> [username](d) -> images & pages & stories & characters (c) -> (d) for each collection item
<img width="1539" height="232" alt="image" src="https://github.com/user-attachments/assets/a2c3bd25-7a4b-42e4-9e1e-861b4875df4c" />

<img width="1920" height="850" alt="image" src="https://github.com/user-attachments/assets/d9137bf0-563c-41e7-8e2e-1229569046d4" />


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

# Part 2:
## Add Example:
### Creating a Story
* <img width="800" height="600" alt="Screenshot 2026-04-30 103859" src="https://github.com/user-attachments/assets/eb59951a-3d2b-4fe3-9907-d0f42ba03272" />
* <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/01b27427-e5d0-4f26-9d3f-ea53e142c853" />

* <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/8b959f68-81ca-4912-95b7-a6c520b254bc" />
* <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/e2b114d5-b885-4604-b15e-80fb71ba5585" />
* <img width="800" height="600" alt="Screenshot 2026-04-30 104505" src="https://github.com/user-attachments/assets/a7782dc4-acae-4c3c-8d27-8418e58b8360" />

## Update Example:
### Updating alias
* <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/3a3e5d61-eec0-4019-92ca-de307a6f1301" />
* <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/25757eb7-cdbc-46d3-a5e0-4102e39f2a66" />
* <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/a51f84e6-b0c8-4fce-91eb-7c61b6807b7f" />

## Remove Example:
### Delete a story
* <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/67c97485-7b13-4508-89fe-544ae544be11" />
* <img width="804" height="258" alt="image" src="https://github.com/user-attachments/assets/f134494f-8bc8-4687-ac42-aa15bb562c93" />
* <img width="843" height="447" alt="image" src="https://github.com/user-attachments/assets/f8ccc352-c12b-4414-b469-c4ae9eab4d03" />
* <img width="805" height="594" alt="image" src="https://github.com/user-attachments/assets/55443e9b-1bb6-4fdb-aaa7-5f22ea3b2a57" />
Note: For brevity, the entire function definition wasn't shown, just the database call to remove the pages




