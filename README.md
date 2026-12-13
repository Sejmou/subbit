# Subbit

This is a toolkit for fully local subbing of any kind of video you happen to possess. No third-party services/websites involved.

## Features
At this point in time, `subbit` consists of two separate components in subdirectories:

1. `preprocessing`: A collection of scripts for fully local transcriptions (you'll have to install Python and a bunch of packages; to make it fast, you probably need a fairly high-end NVIDIA GPU as well)
2. `app`: A subtitle editor that can be self-hosted as a web application

Unlike many open-source tools, `subbit` also

- covers diarization (i.e. assigning sections to speakers)
- works with human- and machine-readable project files in JSON format internally that can be exported into several formats (even Excel lol; if one isn't supported, just let an AI agent figure it out lol)
- the comes with a lot of keyboard shortcuts to make things as friction-less as possible

## Why?

A friend of mine works for a media/film agency on the side; they offered her a _really_ shitty set of tools for the job (Excel spreadsheet and a Vimeo link lol).

I did some research and noticed that (at least as of 2026) you basically have to either

- pay for a professional (usually closed-source) solution or
- abandon significant portions of the rights to your content (looking at you, [CapCut](https://www.techradar.com/pro/popular-video-editing-app-capcut-wants-to-use-any-content-you-produce-for-free-forever-heres-what-you-should-know)) or
- work with fairly dated open software (tried [SubTitleEdit](https://www.nikse.dk/subtitleedit) and found it frustratingly unintuitive)

So, I did what so many naive coders do nowadays and just gave coding it with AI assistance a shot lol (Spoiler: things turned out to be way more complicated as I had anticipated)

## Future Goals (TODOs)

### Local Preprocessing (`preprocessing`)
- Package things up nicely (so that any person with a beefy GPU can install this)

### Editor (`app`)
- PWA capabilities (would make the webapp installable)
- Clean rewrite (current React code works, but is a PITA to maintain; would like to switch to Svelte)
- Desktop app (even though the app works fully local

## Non-goals (out-of-scope)
- transcription in browser (feels like quite a PITA, as of 2026-12-13 at least lol)
