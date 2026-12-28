# smart-compact for Claude Code (retired)

Claude Code hooks that saved a session's working state to a small file before
context compaction and put it back afterwards. Inside tmux, the model could also
start its own compaction, at a moment it chose. Shell and plain Python for macOS,
with [215 checks](#tests).

> [!WARNING]
> **Retired on September 1, 2026. This code is here to read, not to install.**
>
> On the 1M-token context window, sessions compacted at about half their
> context. The hooks estimated where Claude Code would compact, and told the
> model to save its state and compact shortly before. They learned that point
> only from automatic compactions, and a session that took the advice had none.
> So the better the hooks worked, the less they had to learn from, and the
> estimate drifted down.
> [The details, and a few lines of shell that reproduce it](docs/ARCHITECTURE.md#why-it-was-retired).

What to use instead, all of it part of Claude Code:

- [`/autocompact`](https://code.claude.com/docs/en/model-config#set-the-auto-compact-window)
  sets where a session compacts.
- A [`Compact instructions`](https://code.claude.com/docs/en/how-claude-code-works#when-context-fills-up)
  section in `CLAUDE.md` says what the summary must keep.
- A [`SessionStart` hook](https://code.claude.com/docs/en/hooks-guide#re-inject-context-after-compaction)
  for `compact` puts text back afterwards. The restore step here is one.

If you installed this project, [uninstall it](#uninstall). The installer changed
more than the files it copied.

## How it worked

Compaction replaces a long conversation with a summary. The exact things get
lost: the error message, the file path, the decision and its reason.

1. **Before.** A hook read how full the context was. At 75, 87 and 94% of the
   estimated compaction point it told the model to write its state to a file,
   the ledger: goal, next steps, decisions, errors word for word.
2. **At the compaction.** If the ledger was missing or older than 20 minutes, a
   second hook extracted one from the transcript, without a model.
3. **After.** A third hook put the ledger, or the extract, into the new context.
4. **In tmux**, a watcher waited for the model's turn to end, typed `/compact`
   into the session's own terminal, waited for the result and typed the next
   instruction.

## What it printed

The fault, as the model saw it. The window is 1,000,000 tokens, and 529,000 of
them are still free:

```text
CONTEXT WATERMARK 94% — occupancy 471,000; auto-compact expected near ~500,000 tokens
(learned from recent compactions; nominal window 1,000,000); auto-compact is imminent
(~29,000 tokens of headroom). Ensure /tmp/demo/.claude/blackboard/demo/LEDGER.md is
current NOW. Wrap up in-flight work; do not start new multi-step work; [...]
```

And the extract it put back when the model had saved nothing, here from a made-up
session of three messages:

```text
# AUTO-LEDGER (deterministic pre-compact extraction — mechanical, [...])
session: demo | trigger: auto | occupancy: 967000 | extracted: 2026-12-28T15:52:48-0500
cwd: /tmp/demo
branch: fix/quoted-commas
dirty files: 1
   M src/csv_rows.py

## Last user messages (oldest first)
- Make the CSV reader accept commas inside quotes. Don't touch the writer.

## Last assistant text (pre-compact)
split_row still cuts inside quotes. Next: track the quote state, then rerun the test.

## Files edited (oldest first, deduped)
- /tmp/demo/src/csv_rows.py

## Last tool error
AssertionError: ['a', '"b', 'c"'] != ['a', 'b,c']
```

## Tests

215 checks in four shell suites: 47 for the estimate and the nudges, 70 for the
recorder and the restore step, 91 for the logic of the tmux script, and 7 end to
end. Those 7 run the real script against a stand-in `tmux`, through a usage-limit
failure and a retry. All passed on macOS for the
[version of July 18, 2026](https://github.com/TheMizeGuy/claude-code-smart-compact/commit/dd95dddbac2400ec8ad12a8e8cea0b6dac09b387),
the last one with new code.

What the number hides: 25 of the 91 only look for a piece of text in the script,
12 test a copy of the code inside the test file, and one counts as passed when it
skips itself. And none could see the fault above. They hand the estimate its
samples and never ask where real ones would come from.

To run them from a clone without installing anything (macOS only, they use its
`date`):

```bash
H=$(mktemp -d) && mkdir "$H/.claude" && cp -R hooks scripts "$H/.claude/"
for t in tests/test-*.sh; do HOME="$H" bash "$t"; done
```

The launcher also turned up a bug in Claude Code itself: a relaunch under tmux
could attach to the wrong session. It was reported as
[claude-code#74403](https://github.com/anthropics/claude-code/issues/74403) and
is closed as completed.

## Files

| Path | What it does |
|---|---|
| [`hooks/context-watermark.py`](hooks/context-watermark.py) | Estimates the compaction point and nudges the model |
| [`hooks/precompact-recorder.py`](hooks/precompact-recorder.py) | Logs every compaction, writes the extract, and checks ten minutes later whether the compaction succeeded |
| [`hooks/compact-rehydrate.py`](hooks/compact-rehydrate.py) | Restores the ledger or the extract, or gives a short recovery note |
| [`scripts/self-compact.sh`](scripts/self-compact.sh) | The watcher that types `/compact` in tmux |
| [`scripts/claude-tmux.sh`](scripts/claude-tmux.sh) | `ctm`: starts Claude Code in a tmux server of its own |
| [`scripts/tmux-global-env-scrub.sh`](scripts/tmux-global-env-scrub.sh) | Clears another session's variables from a new tmux server |
| [`scripts/check-harness-assumptions.py`](scripts/check-harness-assumptions.py) | Checks after an update that the undocumented parts of Claude Code it reads are still there |
| [`install.sh`](install.sh), `settings/`, `config/` | The installer and what it merges or appends |
| [`SETUP.md`](SETUP.md) | How it was installed and run, every setting, troubleshooting |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | The design, its reasons, and why it was retired |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed, by date |

## Uninstall

End any `ctm` sessions first.

1. In `~/.claude/settings.json`, delete **five** hook entries:
   `context-watermark.py` under `PostToolUse` and under `UserPromptSubmit`,
   `precompact-recorder.py` under `PreCompact`, and `compact-rehydrate.py` twice
   under `SessionStart` (matchers `compact` and `resume`).
2. In the same file, delete `CLAUDE_CODE_AUTO_COMPACT_WINDOW` from `env`, unless
   you had set it yourself. Claude Code obeys it: while it is there, sessions in
   every project compact before that size, and `/autocompact` changes nothing.
3. Delete the three hooks from `~/.claude/hooks/` and the four scripts from
   `~/.claude/scripts/`. They have the names in the table above.
4. Delete the ledgers and the state: `.claude/blackboard/` in your projects,
   `/tmp/claude-context-watermark/`, and in `~/.claude/` the files
   `logs/compact-events.log*` and `logs/self-compact.log*` and the folders
   `state/tmux-sockets/` and `state/tmux-sessions/`.
5. Remove the blocks marked `smart-compact` from `~/.tmux.conf` and `~/.zshrc`,
   and the `# Compact instructions` section from `~/.claude/CLAUDE.md`. Claude
   Code reads that section by itself, so you can also keep it and delete only
   its last sentence, the one about the ledger.
6. Remove the two lines about `.claude/blackboard/` from your global gitignore.
   If git had no such file, the installer created `~/.gitignore_global` and set
   git's `core.excludesFile` to it. Since then git does not read its default
   file, `~/.config/git/ignore`. Move any other lines there, delete
   `~/.gitignore_global` and run `git config --global --unset core.excludesFile`.

Then restart Claude Code. Files the installer overwrote have a backup beside them
(`*.pre-smart-compact-<timestamp>`). Files it only appended to have none.

## Limits

- **macOS only.** The scripts use its `stat`, `date` and `/tmp` rules.
- **It reads undocumented parts of Claude Code**, such as the token counts in the
  transcript. An update can switch a feature off without an error. The checker
  script finds that, but not a bad estimate.
- **The ledger depends on the model.** Whether it writes one when told to is up
  to the model. That is why the extract exists.
- **At most 10,000 characters come back.** The restore hook allows 16 KB, but
  Claude Code turns longer hook output into a
  [file path and a preview](https://code.claude.com/docs/en/hooks#json-output).
  A ledger under 8 KB, as the template asks, fits.
- **Self-compaction needs tmux.** A session in a plain terminal cannot type into
  itself.

## License

[MIT](LICENSE)
