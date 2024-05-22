Submissions are a core part of _JJARQK_ Hunt and are the source of all restaurant data. 
## Receiving Submissions
Submissions are accepted through a web interface at `/submit`. These submissions are added to the `submissions` collection in the MongoDB database.
## Accepting or Denying Submissions
A web interface is provided to accept and deny submissions at `/admin/submissions`. This page checks for a valid session ID cookie and redirects to `/admin` if none is available. `/admin` allows users to login to accounts stored in the `auth` collection in MongoDB and create a session ID. If a session ID cookie is found, the page displays a list of all submissions and allows the user to either accept or delete them. Accepting the submission adds its data to the `restaurants` collection and deletes it from the `submissions` collection, while deleting the submission simply deletes it.
### Creating New Users
To create a new user, enter login information at `/admin/newuser`. This returns a JSON file containing a hashed version of the given password. This document can then be added to the `auth` collection to be used for submission acceptance. 
