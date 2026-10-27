# Development Guide

## Stack

- Flutter and Dart (`^3.7.0`).
- Supabase for authentication and application data.
- Ollama for AI tutor responses.
- `shared_preferences` for local settings and SSH connection profiles.

## Project layout

| Path | Responsibility |
|---|---|
| `lib/main.dart` | Loads environment settings, initializes Supabase, and configures app navigation and themes |
| `lib/auth/` | Sign-in, sign-up, and account flows |
| `lib/pages/` | Main screens and educational pages |
| `lib/flashcards/` | Flashcard creation, library, and study view |
| `lib/models/` | Data models |
| `lib/services/` | Supabase, Ollama, and SSH service code |
| `lib/terminal_simulator/` | Simulated terminal interface and command implementation |
| `lib/l10n/` | Localization resources and generated localization code |
| `supabase/functions/` | Supabase Edge Functions |
| `test/` | Flutter tests |

## Navigation

The main routes are registered in `lib/main.dart`:

| Route | Screen |
|---|---|
| `/home` | Home dashboard |
| `/login` | Authentication |
| `/terminal` | Command reference |
| `/terminal_quiz` | Terminal quiz |
| `/linux_history` | Linux history |
| `/linux_basics` | Linux fundamentals |
| `/linux_distros` | Distributions and ecosystem |
| `/ssh_client` | SSH client |
| `/settings` | Settings |
| `/ollama_tutor` | Ollama Linux tutor |
| `/create_set` | Create a flashcard |
| `/flashcards` | Flashcard library |
| `/terminal_emulator` | Terminal simulator |

## Supabase data

The app uses these tables:

| Table | Used for |
|---|---|
| `commands` | Command reference and quiz content; includes command, description, and flags |
| `categories` | Educational content categories |
| `topics` | Topics associated with a category |
| `examples` | Examples associated with a topic |
| `flashcards` | User-owned question and answer cards |

The app expects category/topic/example relationships to use `category_id` and
`topic_id`. Flashcard rows include `user_id`, `question`, and `answer`; the
library also reads the row `id` for deletion. Configure appropriate database
constraints and Row Level Security policies for your Supabase project. For
flashcards, policies should restrict access to the signed-in user's own rows.

## Environment configuration

At startup the app loads `assets/.env`. Development requires:

```dotenv
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-public-anon-key
```

Do not commit real credentials or use a service-role key in the mobile client.
The file is ignored by Git.

The Ollama service can use `OLLAMA_BASE_URL` and `OLLAMA_MODEL` from the
environment as initial defaults. Device preferences take precedence after a
user saves tutor settings.

## Localization

Localization resources are in `lib/l10n/`. The project uses ARB files for
translations and Flutter's generated localization support. After editing
translations, regenerate files with:

```bash
flutter gen-l10n
```

Current supported languages are English (`en`), Bulgarian (`bg`), Swedish
(`sv`), and Norwegian (`no`).

## Run checks

Run the test suite:

```bash
flutter test
```

Run static analysis:

```bash
flutter analyze
```

## Current test coverage

The repository includes a terminal simulator test. Add tests alongside new
features, especially for service behavior, data parsing, and user-facing
flows.
