## Introduction
***

A Firebase Identifier is basically the email or the phone number the a User can authenticate with. Each provider have only one identifier, but using the provider linking feature, Firebase can have two identifiers; an email and a phone number.

## Identifiers are mapped in Email Field
***

In the original repository of `drf-firebase-auth`, only emails were mapped from the identifiers into `User.email` field. But, some providers do not offer only emails as identifiers, for example, Facebook can offer a phone number without any email. But `drf-firebase-auth` is [not optimized to map phone numbers into User.email](https://github.com/garyburgmann/drf-firebase-auth/blob/f8ffb83a86e4a1bf77415af7a5bf5caea22012a0/drf_firebase_auth/utils.py#L8), instead, it only looks for emails.

## Mapping Phone Numbers into the Email Field
***

The <a href="https://github.com/django/django/blob/1cba3207867fb168788ad6120770d0398b6b2807/django/contrib/auth/models.py#L342">email field</a> in the User model is supposed to accept emails, otherwise it's blank per default. If we look at the code in `utils.py` on drf-firebase-auth, we can see that the function accepts a Firebase User object and then returns an email, if the user has no email, then the email of his provider; such as Facebook, would be returned. As follows:

```python
def get_firebase_user_email(firebase_user: auth.UserRecord) -> str:
    try:
        return (
            firebase_user.email
            if firebase_user.email
            else firebase_user.provider_data[0].email
        )
    except Exception as e:
        raise Exception(e)
```

But Firebase can also be opened using only a phone number, and Facebook can also be opened with a phone number. We have scaled drf-firebase-auth to handle all of these.