# How the change works

A short tour of what I edited, for people who like to see the machinery. The whole change is three files and one idea. Full diff: [`patches/where-am-i-boost.patch`](../patches/where-am-i-boost.patch).

## The idea

A Claude Code mod can draw in different places. Upstream `where-am-i` draws in one called `AbovePrompt`, a strip right above the input box. A mod can also open a **pane**, a panel beside the chat, and draw there with a render handler for `component: 'Pane'`. I moved the drawing from the strip to a pane.

The recap itself (which model writes it, when, from what) is untouched.

## The three files

**`hooks/register.tsx`** is where nearly everything happens.

- The handler that drew the band above the prompt is replaced by a handler that draws the pane. It reads the same stored recap and shows four short blocks: Goal, Now, Waiting on you, Next, each with its own color. Text wraps instead of being cut at the edge.
- `/where` used to print a long recap in the chat. It now opens the pane. `/where long` keeps the old behavior.
- When a session starts, the mod opens the pane and starts a small timer. Every two seconds it checks whether the recap changed and, only if it did, asks the pane to redraw.

**`types/index.d.ts`** and **`.claude-plugin/plugin.json`** only follow the rename: the mod now stores its data under the name `where-am-i-boost`, so it never mixes with the original's stored data.

## Why rename the stored data too

The recap lives in a small store held by Claude Code, labeled with the mod's name. If a renamed mod kept writing under the old label, it would collide with the original `where-am-i` when both are installed. So the label changed together with the name.

## What I left out on purpose

- The upstream tests. They check the strip above the prompt that no longer exists.
- Any change to when the recap is written or which model writes it.
