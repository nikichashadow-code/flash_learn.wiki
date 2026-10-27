# Troubleshooting

## The app fails during startup

- Confirm `assets/.env` exists and contains valid `SUPABASE_URL` and
  `SUPABASE_ANON_KEY` values.
- Check that the Supabase project is available and the URL/key belong to the
  same project.
- Fetch dependencies with `flutter pub get`, then run `flutter doctor` to
  diagnose missing Flutter or Android tooling.

## Sign-in or sign-up fails

- Check your email and password.
- Confirm email/password authentication is enabled for the Supabase project.
- For a new account, check whether Supabase requires email confirmation.
- Verify that the device can reach the Supabase project.

## Command reference or quiz is empty

The command reference and quiz load content from the Supabase `commands`
table. Confirm that the table contains command rows and that the app's
authenticated client is allowed to read them.

## Flashcards do not load or save

- Make sure you are signed in.
- Confirm the `flashcards` table has the expected `user_id`, `question`, and
  `answer` columns.
- Check that Row Level Security policies allow a signed-in user to manage only
  their own flashcards.

## AI tutor cannot connect

- Check that Ollama is running and has a model installed.
- Confirm the server URL and port in **Settings → AI tutor**.
- Make sure the Android device can reach the Ollama computer over the local
  network, and that firewall rules permit the connection.
- See [AI Linux Tutor](AI-Tutor) for setup details.

## SSH connection fails

- Check the host, port, username, and password.
- Confirm the SSH service is running on the remote host and is reachable from
  the device's network.
- Check the server firewall and any network restrictions.
- See [SSH Client](SSH-Client) for connection guidance.

## Simulator command is not recognized

The terminal simulator implements a defined subset of commands. It is not a
general-purpose shell and does not execute operating-system commands. Use
`help` in the simulator to see supported commands.
