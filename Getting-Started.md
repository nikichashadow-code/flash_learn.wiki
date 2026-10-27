# Getting Started

## Install and run the app

Flash Learn currently targets Android. Install a release build if one is
available, or build the project from source using the steps below.

## Development prerequisites

- Flutter SDK with Dart 3.7 or later.
- Android Studio or Android SDK command-line tools.
- An Android device or emulator configured for Flutter development.
- A Supabase project for authentication and app data.

Check that Flutter can find the required tools:

```bash
flutter doctor
```

## Configure Supabase

The app loads its Supabase project URL and public anon key from
`assets/.env` at startup. Create that file locally with your own project values:

```dotenv
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-public-anon-key
```

Use the **anon/public** key intended for client applications. Never put a
Supabase service-role key or other secret in the app. The local environment file
is ignored by Git; do not commit it.

The app expects Supabase Auth and the tables described in
[Development Guide](Development#supabase-data). Configure database access
policies so signed-in users can access only the data they are allowed to use.

## Get dependencies and launch

From the project directory:

```bash
flutter pub get
flutter run
```

To produce an Android release APK:

```bash
flutter build apk --release
```

## First launch

1. Complete the onboarding screens.
2. Sign in, or create an account using email and password.
3. Use the home screen to open learning topics, flashcards, and the Linux
   tutor.
4. Open **Settings** to change the app language or configure the tutor.

The supported interface languages are English, Bulgarian, Swedish, and
Norwegian.
