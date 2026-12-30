# StudySphere

An AI study and wellbeing app for students, built by Mohamed Attia as a solo project in 2024.

- Gold medal at I FEST 2024 (Tunisia)
- Honorable mention at MOSTRATEC 2024 (Brazil), mental health category

## What is in this repository

The Flutter app in [`studysphere/`](studysphere/):

- a home page with study progress
- a calendar
- a chat screen for the study chatbot
- a community forum page
- a profile page

This is a prototype. The home, community and profile pages show sample data.

The chatbot server is not in this repository and is no longer online, so the chat screen does not get replies. The app was never published because I could not pay for hosting.

## Run it

You need [Flutter](https://docs.flutter.dev/get-started/install).

```bash
cd studysphere
flutter pub get
flutter run -d chrome
```

To use the chat screen, set your own server address in `sendRequest` in `studysphere/lib/main.dart`. The app sends a POST request with `{"message": "..."}` and shows the reply.
