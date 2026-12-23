# Praise: recovery context

Recorded 23 December 2026 for restoring work after a laptop reset. Read this first in a new assistant session, then consult the current repository and linked documents. Historical chat statements can be stale; repository state and dated validation take precedence.

## Project and checkout

Android-first offline Christian song/lyrics browsing, reading, personal organization and performance tools, with manual/photo workflows.

- Repository: https://github.com/nani-samireddy/praise
- Restore branch: `main`
- Original checkout: `/Users/samireddynani/projects/praise`
- Starting point before the recovery commit: `b1c4496`
- Stack: Flutter/Dart; catalogue workflow, song editor, support API and support Worker components.

## Current work and decisions

Latest main baseline before recovery is b1c4496: platform-specific golden baselines, GitHub CI aligned to the reviewed Flutter version, UI audit work and role feature-switch removal. All tools remain available to every role.
Older README planning language is not a complete status report; read the audit/implementation documents and current code.
Eight additional clean worktrees contain named task branches. Some historical task messages say unmerged, while later messages report integration into main. Check ancestry before reapplying or merging. All local refs are retained in the Git bundle.

## Development and verification

```sh
flutter pub get
flutter analyze --no-pub
flutter test --no-pub
```

23 December 2026: main and all eight registered worktrees were clean before adding this note. Historical latest main chat reports passing CI including Android APK; no new device build was run for this documentation change.

## Read next

- [README.md](README.md)
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- [docs/TODO.md](docs/TODO.md)
- [docs/UI_UX_IMPLEMENTATION_TASKS.md](docs/UI_UX_IMPLEMENTATION_TASKS.md)
- [docs/UI_UX_QA.md](docs/UI_UX_QA.md)
- [docs/RELEASE_PROCESS.md](docs/RELEASE_PROCESS.md)
- [docs/RELEASE_SIGNING_SETUP.md](docs/RELEASE_SIGNING_SETUP.md)
- [docs/PERFORMANCE_MODE_HANDOFF.md](docs/PERFORMANCE_MODE_HANDOFF.md)

## Next steps

Complete physical Android/TalkBack/large-text, camera-picker interruption, draft recovery, photo rendering, performance-reader wakelock and metronome checks. Confirm which saved worktree branches are already ancestors of main before further integration.

## Data outside Git

Preserve app records/photos, signing material and catalogue credentials separately. The bundle includes branches but not installed-phone data. User-requested photo/manual workflow decisions supersede old OCR/AI exploration where applicable.

## Resume prompt

> Read PROJECT_CONTEXT.md, README.md and the linked status/architecture documents. Inspect git status and the current branch. Use the private recovery pack's matching chat transcripts for earlier user decisions. Report what is preserved and what remains unverified before continuing the next requested change. Preserve existing user data and distinguish local development from production.
