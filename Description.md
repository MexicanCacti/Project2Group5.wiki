# Commit history:
<img width="1285" height="796" alt="image" src="https://github.com/user-attachments/assets/5bc88b3b-49be-4f4e-bd3e-3e1b5fbbad67" />

# Issues Screenshots
* <img width="800" height="600" alt="Screenshot 2026-04-25 011725" src="https://github.com/user-attachments/assets/e7cc5c71-0b61-4d8c-a8b6-04aa588c7302" />

* <img width="800" height="600" alt="Screenshot 2026-04-27 080718" src="https://github.com/user-attachments/assets/44e42d78-d1b7-40fc-8bc4-6ddca04ddcce" />

* <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/0473bb0a-e152-4c32-b0e7-0dee04da92cc" />

* <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/0b42289b-a539-42ff-96ac-ad5059b42c17" />

* <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/0b1d87ea-ca9b-4cfb-ab0d-ea531d50d41f" />

# Files:
## server/src/server.js - initialization code for app, bindings, etc
## server/services/
 * firestore.js - connections to database
 * oauth.js - Handles OAuth initialization & callbacks
 * photo.js - saving files to database & cloud storage
 * storage.js - Holds functions for Retrieving/Adding/Removing Stories, Characters, and Pages from the database
 * userfunctions.js - user login / logout / create account
## server/routes
 * character.js - POST endpoint for frontend to update character alias
 * gemini.js -Endpoints for interacting with the Gemini apis (image gen & audio transcribe)
 * googlephotos.js - Endpoints for interacting with the pickerAPI for googlephotos
 * story.js - Endpoints for creating/updating/deleting pages & stories. Also retrieves things owned by stories
 * user.js - Endpoints for interacting with resources user owns (like their stories, characters, oauth token, credentials)

## client/src/components
 * CharacterDisplay.jsx - reusable component for displaying an image box of characters supplied
 * UserContext.jsx - Used to provide a global context to the username so client pages can access

## client/src/services
 * Basically just filled with functions for building queries to backend endpoints