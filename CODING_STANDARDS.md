# Coding standards — oxygine-sound fork

This is our fork of oxygine-sound, patched on branch `ConectaGames-AI`. These
are judgement calls for changes here. The superproject's `CODING_STANDARDS.md`
is the outer reference for repo-wide rules, and accepted ADRs outrank both.

- Follow upstream style. Match the surrounding file's naming, formatting,
  error handling and C++ level before introducing a pattern of your own.
- Keep a local patch minimal and reviewable. Change the smallest set of files
  that proves the fix, and keep behaviour changes separate from refactors.
- No public API without a consumer. A new type or exported function lands with
  the caller that needs it, not as a generic hook for later.
- Keep the fork buildable on its own. A change must configure through this
  fork's `CMakeLists.txt` and the platform projects it ships, without relying
  on the superproject's build tree.
- Keep platform backends behind the existing sound interfaces. Android, iOS
  and desktop details must not leak into portable callers.
- Treat voice lifetime and the audio device lock as shared state: a change that
  touches either states the ordering it preserves and the case it fixes.
- Record the consumer and the platform you verified in the commit message.
