## Introduction
***

Account deletion let consumers have control over their own information, and any User have the option to delete their account from Firebase, but upon requested, that same data would still be available in User model.

## Authentication After Deletion
***

After deleting an account with Firebase, the authentication will be impossible due to the fact that the token is no longer valid. And, recreating a new account with the same old identifier that has been deleted would simply create a new record in the User model with the same identifier, but with a new Firebase ID. 

Depending on the use case, the `Firebase_admin.auth()` can be used to handle deletions; whether through HTTP requests, or manually.