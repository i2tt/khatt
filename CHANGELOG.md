# Changelog

## 1.5.0

Release date 2026-12-04

- Build mode replaces writing mode: when asked to build something with khatt, the model finishes the whole task and confirms it works before any cleanup, then cleans only the files it created or changed, checks again, and undoes any cleanup edit that broke a check

## 1.4.1

Release date 2026-12-04

- No longer applies qalam on its own to commit messages and PR text; it does so only when the user asks for qalam too

## 1.4.0

Release date 2026-12-04

- Runs only when asked: marked `disable-model-invocation` for Claude Code, so it starts with `/khatt`, and tells other agents never to apply it on their own
- Embedded mode, which applied the rules silently during other tasks, is replaced by a writing mode that runs only on request and never touches existing code
- The narrowing rule no longer suggests dropping optional chaining from a chain, which could crash on a missing field
- Pattern 7 keeps a log-and-re-raise handler when nothing above it logs the error
- Pattern 13 warns that `== True`, `== False`, and `!= null` are not the same test as their short forms on non-bool values
- The README example no longer removes a handler that swallows errors, which contradicted pattern 7

## 1.3.0

Release date 2026-12-04

- Patterns 7, 8, and 9 no longer remove error handling, checks, or fallbacks that real input can reach, which could turn working code into code that crashes
- New rules at the top of section B: keep by default, name where each guarded value comes from, treat types on outside data as unproven, narrow before deleting, and never grow the crash surface
- Pattern 7 keeps broad catches inside loops, workers, request handlers, and `main`, and narrows swallowing handlers instead of deleting them
- Pattern 8 requires reading every caller before removing a check, and shows where the example changes behavior on `null` and missing fields
- Pattern 9 requires evidence that a value is required before replacing a fallback with direct access
- Embedded mode no longer strips existing guards, the self-check step verifies every removed guard, and review mode marks §7 to §9 findings as verify before removing

## 1.2.0

Release date 2026-11-17

- Pattern 29 for timers that measure the wrong span, such as a latency clock started before acquiring a semaphore
- Note on uniform verb_noun naming across a file, and taking naming habits from the user's own code instead of renaming for its own sake

## 1.1.0

Release date 2026-11-17

- New section H with four patterns for standalone scripts and CLI tools: threading primitives inside asyncio, two libraries for one job, portability guards nobody asked for, and terminal boxes measured by hand
- Pattern 20 now covers a stray import inside a function when the rest sit at the top
- Warns against overcorrecting into code with no comments at all
- Fixed the self-check step, which pointed at pattern 15 for inflated words instead of 16

## 1.0.0

Release date 2026-11-17

- First release with 24 patterns in seven sections
- Behavior ledger that records public names, return values, errors, and side effects before editing and checks the rewrite against them
- Reads neighboring files so the rewrite follows the codebase's own conventions
- Pasted, file, embedded, and review modes
- Hands commit messages and PR prose to qalam when it is installed
