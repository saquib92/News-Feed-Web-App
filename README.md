# News Feed Web App

A Flutter news-feed application with Firebase authentication, Firestore-backed user and article data, and Firebase Cloud Messaging notification handling.

## Features visible in the current source

- Email/password registration and login with Firebase Authentication.
- User profile metadata stored in the Firestore `Users` collection.
- News articles read from the `news_articles` collection as a live Firestore stream.
- Add and edit article flows.
- GetX-based controllers and route navigation.
- Firebase Cloud Messaging listeners, with local-notification handling on supported non-web platforms.

## Architecture

```text
lib/
  controller/       Authentication, registration and article controllers
  models/           User and news article data models
  repository/       Firebase Auth and Cloud Firestore access
  routes/            Route names and route generation
  screens/           Login, registration, feed and add/edit article UI
  auth_wrapper.dart  Auth-state routing
  main.dart          Firebase and notification initialization
```

## Requirements

- Flutter SDK compatible with the constraint in `pubspec.yaml`.
- A Firebase project with Email/Password Authentication and Cloud Firestore enabled.
- Firebase configuration generated for the platforms you intend to run.
- Additional Firebase Cloud Messaging setup for push notifications.

## Run locally

1. Install Flutter and verify it with `flutter doctor`.
2. Clone this repository and run `flutter pub get`.
3. Confirm `lib/firebase_options.dart` is configured for your Firebase project. If using another project, regenerate it with the FlutterFire CLI.
4. Enable Email/Password in Firebase Authentication.
5. Create the required Firestore collections and apply restrictive Firestore security rules before testing with real accounts.
6. Run with `flutter run` or use the Flutter web run target for a browser build.

## Firestore data

The current source writes user profile metadata to `Users` and articles to `news_articles`. Passwords should be handled only by Firebase Authentication. The registration code in this repository has been updated so it no longer writes passwords into Firestore.

**Existing data warning:** users created before this change may have a `Password` field in their Firestore document. Remove that field from existing documents in the Firebase console or with a controlled migration. This code change does not delete previously stored data.

## Security and deployment notes

- Do not commit private keys, service-account JSON files, environment files or other credentials.
- Firebase client configuration is not a substitute for Firestore Security Rules. Restrict reads and writes by authenticated user and validate article fields on the server.
- Review article ownership/authorization before production use; the current client-side screens and repository should not be treated as a complete authorization layer.
- Configure and test Firebase Messaging separately for each target platform.

## Current status

This repository contains the Flutter application source. A successful build, production deployment, and automated test suite have not been verified as part of this documentation update.
