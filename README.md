# Minterin

An Android e-learning app prototype for Telkom University students: sign up, pick a course, and browse its lessons as short video lists. Built by a small team during a lab internship in mid-2019.

*Minterin* comes from the Indonesian word *pinter* (smart), roughly "make smarter".

![Java](https://img.shields.io/badge/Java-Android-ED8B00?logo=openjdk&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%C2%B7%20Realtime%20DB%20%C2%B7%20Storage-FFCA28?logo=firebase&logoColor=black)
![Min SDK](https://img.shields.io/badge/min%20SDK-21-brightgreen)

<!-- Screenshots: add the login, course list and lesson list screens here. -->

## Features

- **Sign up and sign in** with email and password through Firebase Auth
- **Profile photo** picked from the gallery and stored in Firebase Storage, with user records in the Realtime Database
- **Course list** (*mata kuliah*): tap a course to open its lessons
- **Lesson list** (*materi*): each lesson shows its title, number of videos and length

## How it's built

| File | Screen or role |
| --- | --- |
| `LoginActivity` | Sign in, with links to registration |
| `MainActivity` | Registration with profile photo upload |
| `MataKuliahActivity` | Course list |
| `ListVideoActivity`, `ListVideoAdapter` | Lessons for one course |
| `User`, `ListVideo` | Data models |

Java · Android Support Library 28 · Firebase Auth, Realtime Database and Storage · CircleImageView

## Running it

1. Open the project in Android Studio.
2. Create a Firebase project, add an Android app with the package `mighty13.minterin`, and put its `google-services.json` in `app/`.
3. Turn on Email sign-in, the Realtime Database and Storage.
4. Run on a device or emulator with API 21 or newer.

## Status

An internship prototype from July and August 2019, updated in April 2026 to make registration sturdier and finish the navigation. It uses the old Android Support Library rather than AndroidX, so expect to migrate before it builds on a current Android Studio.
