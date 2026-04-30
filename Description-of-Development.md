Commit history:
<img width="1285" height="796" alt="image" src="https://github.com/user-attachments/assets/5bc88b3b-49be-4f4e-bd3e-3e1b5fbbad67" />

Files:
server/src/server.js - initialization code for app, bindings, etc
server/services/
 - firestore.js - connections to database
 - auth.js - user login auth stuff
 - photo.js - saving files to database
 - storage.js - saving characters / stories to database
 - userfunctions.js - user login / logout / create account
server/routes
 - character.js - creating characters endpoint
 - gemini.js - invoking gemini
 - googlephotos.js - google photo endpoints
 - story.js - creating storyendpoint
 - user.js - creating / managing users endpoint