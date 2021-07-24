## Introduction

***


The project app transporaphobia relies on Firebase for authentication and it is a combination between the Firebase JavaScript SDK [Firebase JavaScript SDK](https://firebase.google.com/docs/reference/js) and the [Firebase Admin SDK](https://firebase.google.com/docs/reference/admin) which uses Python.

In order to fast skip development using Firebase Admin SDK with Django, we decided to use [drf-firebase-auth](https://github.com/garyburgmann/drf-firebase-auth). It is directly implemented with Django and can be used as the default authentication class and it is well maintained. 

## Data Flow of `drf-firebase-auth`
***

Technically, drf-firebase-auth is a Django app and according to the settings we have set up, drf-firebase-auth workflow can presented in the following diagram:

<img src="https://scontent.forn3-2.fna.fbcdn.net/v/t1.15752-9/223666681_823391205230336_186546578256467564_n.png?_nc_cat=100&ccb=1-3&_nc_sid=ae9488&_nc_eui2=AeHLIIII9QNy45q8yanYw1k9hUkUzGK2vQeFSRTMYra9BzuRvdvG69c6owvSxwcOWiDlMg_mna1Hwn_2rZQhzZAq&_nc_ohc=OghmpO73TSkAX_rkjHk&_nc_ht=scontent.forn3-2.fna&oh=a3fd8b395caa944b8fc7e920f01e3c28&oe=6122E9F9" style="background-color:#FFFFFF;"></img>

For each HTTP request from the client front-end to the back-end, the above process would happen. Still, drf-firebase-auth cannot handle one special case. This special case is when an identifier is updated on the Firebase Users Table during an account linking process or an update to a new email.

## The Problem with drf-firebases-auth
***

If the email has been updated through an account linking; then, in STEP 6 on the diagram the SELECT statement will not find a User with the newly updated email that was returned as a result of the decoded token. This will result us to go to step 7; inserting a Firebase ID into the username field in User model. But, the [username field is set to unique](https://github.com/django/django/blob/00ea883ef56fb5e092cbe4a6f7ff2e7470886ac4/django/contrib/auth/models.py#L333) and this won't let us insert the same username since we are using the same account, this would result in a SQL `UNIQUE constraint` error. In other words, the error occurs in Step 7.

This means that some account linking operation that are performed would definitely result in such error. The following diagram explains in which condition this error would occur:

![](https://scontent.forn3-2.fna.fbcdn.net/v/t1.15752-9/222464773_1806411429564682_7441094014415122754_n.png?_nc_cat=110&ccb=1-3&_nc_sid=ae9488&_nc_eui2=AeG2ue9l2jzipjxsM5KHCkgZhsk4W9MZOKeGyThb0xk4p3Zfl4N33w6sDpi8mq5H3YU3h7tdDKB5jzww55KfU3Q5&_nc_ohc=LIJ1Uof9QwgAX_Zxui6&tn=6I_DHDVchtwZN4Ua&_nc_ht=scontent.forn3-2.fna&oh=1bff29d23dc3ae4fb15ac018000e0456&oe=611FDD47)

As shown in the diagram because the Facebook had an email identifier and was linked to an email provider, then, the email provider identifier will replace the Facebook provider identifier; again this is because Facebook had an email as an identifier. But, the User model would still assume that Firebase hadn't changed the email.

## Solution to handle all providers linking operations and identifiers update
***

In order to give a correct solution for the problem we must change the behavior of Step 6 in the diagram shown in the Data Flow section, in order to avoid the error in Step 7. We must SELECT the User based on his Firebase ID, not his email. This is because the Firebase ID is immutable in both the Firebase Users Table and in the User model, it is also a unique ID. While the identifier is immutable, it can have more than one value; eg. it can be represented as an array containing an email and a phone number). The following diagram show case that the modification we've made are in Step 6:

![](https://scontent.forn3-2.fna.fbcdn.net/v/t1.15752-9/222169050_796607881004833_5170772469753736061_n.png?_nc_cat=110&ccb=1-3&_nc_sid=ae9488&_nc_eui2=AeEVB4ZYUr1LdnjlVIHtvyySb9G6hFeVbNdv0bqEV5Vs14AYptkuEptOzho6lVRS1xlRNMNuclyZ_0Xk7_qPm9Qm&_nc_ohc=_XJBKJUn9KEAX9lnbVN&_nc_ht=scontent.forn3-2.fna&oh=ee56c661d2bfd53b7bbe6525c193ac12&oe=6121E2EA)

## Removing Control over `FIREBASE_USERNAME_MAPPING_FUNC` Variable

In order for this new version to work successfully, the username must be filled with the Firebase ID. This means that the only function that would work is `map_firebase_uid_to_username`, which is the default function. All other functions are going to be deleted in order to avoid ambiguity and any error. `FIREBASE_USERNAME_MAPPING_FUNC` would also not be needed to be declared in the `project.setting` file.
