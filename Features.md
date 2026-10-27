# Features

## Learning topics

The home screen links to educational pages about Linux history, Linux
fundamentals, and Linux distributions and their ecosystem.

## Terminal command reference and quiz

The command reference loads command data from Supabase. Commands can include a
description and a set of flags. The terminal quiz uses the available command
data to build questions, so a populated `commands` table is needed for quiz
content.

## Terminal simulator

The simulator provides a safe, in-app practice shell with a simulated file
system. It supports a selection of common Linux-style commands, command history,
and tab completion. Its files and command effects are simulated; commands do
not run on the Android device or modify a real Linux system.

Use **Reset** in the simulator to restore its practice environment.

## Flashcards

Create flashcards with a question and answer, browse your cards, study them,
and delete cards you no longer need. Flashcards are associated with the signed-in
user in Supabase.

## AI Linux Tutor

The tutor sends questions to a configured Ollama server and shows the model's
response in a chat screen. See [AI Linux Tutor](AI-Tutor) for setup steps.

## SSH client

Connect to an SSH server, run commands in its remote shell, and save connection
profiles for later. See [SSH Client](SSH-Client) for usage and credential
guidance.

## Accounts, settings, and languages

Supabase Auth provides email/password sign-in, account creation, and password
reset. Settings include language selection, tutor configuration, and sign-out.
The interface supports English, Bulgarian, Swedish, and Norwegian.
