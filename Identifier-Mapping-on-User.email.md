## Introduction
***

A Firebase Identifier is basically the email or the phone number the a User can authenticate with. Each provider have only one identifier, but using the provider linking feature, Firebase can have two identifiers; an email and a phone number.

## Identifiers are mapped in Email Field
***

In the original repository of `drf-firebase-auth`, only emails were mapped from the identifiers into `User.email` field. But, some providers do not offer only emails as identifiers, for example, Facebook can offer a phone number without any email. But `drf-firebase-auth` is [not optimized to map phone numbers into User.email](https://github.com/garyburgmann/drf-firebase-auth/blob/f8ffb83a86e4a1bf77415af7a5bf5caea22012a0/drf_firebase_auth/utils.py#L8), instead, it only looks for emails.

## Mapping Phone Numbers into the Email Field
***


