# Where Am I Boost

A small Claude Code mod that keeps a live recap of your session (the goal, what Claude is doing now, what it is waiting on you for, and the next step) in a **side pane**, instead of a bar that is always on screen above the prompt.

It is a fork of [`where-am-i`](https://github.com/hamzafer/claude-code-mods/tree/main/mods/where-am-i) by [Hamza Zafar](https://github.com/hamzafer) (MIT). All the original work is his. I only changed where and how the recap is shown.

| Before: a bar above the prompt | After: a side pane |
|---|---|
| ![The recap as a band above the prompt](images/where-am-i-band-before.png) | ![The recap in a side pane](images/where-am-i-side-pane.png) |

(The screenshots come from a real session, so the text is in Italian.)

| Needs | Code size | Commands | License |
|:---:|:---:|:---:|:---:|
| Claude Code ≥ ~2.1.323 | 16.9 KB (3 source files) | `/where`, `/where long` | MIT |

Code size measured with `wc -c` on `hooks/bands.ts`, `hooks/register.tsx` and `types/index.d.ts` (4483 + 12021 + 392 bytes). The version needed is from upstream's mod API; I did not test older versions.

---

## Why I made it

`where-am-i` is a great idea. When a session gets long you lose track: what was I asking, what is Claude doing, is it waiting for me? A short recap fixes that.

But the recap was drawn in a band right above the prompt. It took screen space all the time, even when I did not need it. I wanted the recap to be available, not permanent. A side pane does that: it sits next to the chat, you can close it, and the chat gets its space back.

## What changed (in plain words)

1. **A side pane instead of a band.** The recap now renders in its own pane titled "Where Am I Boost". The band above the prompt is gone.
2. **Two commands.** `/where` opens the pane. The old long recap is still there, as `/where long`.
3. **One color per label,** so the labels do not blend with the text: Goal in cyan, Now in green, Waiting on you in yellow, Next in magenta.
4. **It opens by itself** when a session starts, and refreshes about every two seconds, only when the recap actually changed.

The new name, `where-am-i-boost`, lets it live next to the original without confusion. If you install both, turn one off: they both answer to `/where`.

## What did not change

The recap is still written by a small, cheap model (Haiku) after each turn, exactly as upstream does. So the cost is the same: moving the recap into a pane does not make it cheaper or dearer. If you do not read the recap, switch the mod off.

## Install

You need a recent Claude Code (the mod API used here arrived around version 2.1.323).

```bash
claude plugin marketplace add emanuele-condorelli/claude-mods-boost
claude plugin install where-am-i-boost@where-am-i-boost --scope user
```

Then run `/reload-plugins` inside Claude Code. If you already have the original `where-am-i`, uninstall it first:

```bash
claude plugin uninstall where-am-i --scope user
```

Read the code before you install any mod. `claude plugin validate .` (run in a clone of this repo) also lists what the mod can do: it reads two environment variables, stores its recap in Claude Code's own state, calls a small model for the summary, and makes no network calls and runs no commands. It is one small folder: [`plugins/where-am-i-boost`](plugins/where-am-i-boost). A mod can see what you type and what Claude answers.

## See exactly what I changed

[`patches/where-am-i-boost.patch`](patches/where-am-i-boost.patch) is my whole change as a diff against Hamza's code, commit `22f830d295087fbd678098b6d0c255ccd67895de`. To apply it to his code yourself:

```bash
git clone https://github.com/hamzafer/claude-code-mods
cd claude-code-mods
git checkout 22f830d295087fbd678098b6d0c255ccd67895de
git apply /path/to/where-am-i-boost.patch
```

A step-by-step look at the code change is in [`docs/how-it-works.md`](docs/how-it-works.md).

## Honest limits

- I used it for one working session. The pane opened and filled with the recap, as in the screenshot. I added the colors afterwards and have not studied them for long. I have not tested other terminals or very long sessions.
- The upstream tests check the old band, so they are not included. They would need rewriting for the pane.
- I did not run a separate type-check on the changed file.
- Rename and layout are mine; if Hamza wants any of it upstream, it is his to take under the same license.

## Repository structure

```
README.md                         this file
LICENSE                           MIT (my changes)
.claude-plugin/marketplace.json   makes the repo installable as a marketplace
plugins/where-am-i-boost/         the mod: hooks/, types/, plugin.json, upstream LICENSE
patches/where-am-i-boost.patch    my whole change as a diff against upstream
docs/how-it-works.md              step-by-step look at the code change
images/                           the two screenshots above
```

## Documentation

| Document | What it is for |
| --- | --- |
| [`docs/how-it-works.md`](docs/how-it-works.md) | The code change, step by step |
| [`patches/where-am-i-boost.patch`](patches/where-am-i-boost.patch) | Exact diff against upstream commit `22f830d` |

## Star history

[![Star history chart](https://api.star-history.com/svg?repos=emanuele-condorelli/claude-mods-boost&type=Date)](https://star-history.com/#emanuele-condorelli/claude-mods-boost&Date)

If the mod is useful to you, a star helps others find it. The chart above is drawn by [star-history.com](https://star-history.com) from the public GitHub data, and it stays flat until the first star arrives.

## Credits and license

- `where-am-i` by [Hamza Zafar](https://github.com/hamzafer), MIT, from [hamzafer/claude-code-mods](https://github.com/hamzafer/claude-code-mods). His copyright and license text are kept in [`plugins/where-am-i-boost/LICENSE`](plugins/where-am-i-boost/LICENSE).
- My changes and these notes: MIT, see [`LICENSE`](LICENSE).
- These notes were written with Claude, an AI assistant.

If you are an author and want the credit changed, or this removed, open an issue and I will fix it quickly.
