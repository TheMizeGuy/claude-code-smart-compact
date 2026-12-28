# Changelog

There are no numbered versions. The dates are the days a change was published.

## December 28, 2026

- The project is marked as retired. It was retired on September 1, 2026. The
  README now says so, says why, and names what Claude Code offers instead.
- The README no longer has an install command.
- `install.sh` stops before its first change and says that the project is retired.
  It used to install without a word about it. `SMART_COMPACT_ANYWAY=1` makes it
  install all the same.
- The uninstall steps are complete. They name all five hook entries, not three,
  the window setting that also moves Claude Code's own compaction, and the git
  setting the installer may have changed.
- Hook timeouts are 5 seconds. They were written as 5000, but Claude Code
  counts in seconds, so a stuck hook could have held a session for 83 minutes.
- Corrected: a `PreCompact` hook can block a compaction, since Claude Code
  2.1.105. The documents said it could not.
- Corrected: at most 10,000 characters of a restored ledger reach the model,
  since Claude Code 2.1.89. The documents promised 16 KB.
- Corrected: `install.sh` stops without tmux. The README said tmux was optional.
- The README says what the 215 checks do not cover, and how to run them without
  installing anything.

## July 18, 2026

- The nudges no longer come about 123,000 tokens too early. The estimate is now
  the highest of the last five automatic compactions, not their median.
- A `/compact` typed while the model is still working is recognised as queued.
  The watcher then waits up to four hours for it, not 30 minutes.
- 215 checks, up from 189.

## July 13, 2026

- First published: three hooks, the tmux self-compaction, an installer, a setup
  guide, a design document and 189 checks.
