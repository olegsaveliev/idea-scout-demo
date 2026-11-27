# Idea Scout for AI Unboxed

Finds three fresh YouTube Short ideas every time you ask.

## How to use it
Open this folder in Claude Code and type:

    /scout

Three helpers search at the same time: Claude news, news from the other AI labs, and what people are asking about AI this week. A checker throws out anything older than a week, or anything you've already made. You get three ideas in chat, and a copy is saved in `ideas/` with today's date.

## Files you can edit
- `channel-rules.md`: who the channel is for and what a good idea looks like.
- `past-videos.md`: add each new video here after you publish it.

## How it works
Everything is plain English:
- `.claude/commands/scout.md`: the steps /scout follows.
- `.claude/agents/`: one file per helper, plus the checker.
