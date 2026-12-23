# PsycheAI skills for Meta Muse

The code people install, so you can read it before you do. These are the same files our site serves.

| Skill | What it does | Start at |
|---|---|---|
| [PsycheAI](psycheai) | Makes your Psyche Card and Report, and Psyche Sync with friends | [psycheai.io](https://psycheai.io) |
| [Psyche Party](psyche-party) | Writes questions about you for a party game | [psycheai.io/party](https://psycheai.io/party) |
| [Psyche Together](psyche-together) | A private read of the two of you, for couples | [app.psycheai.io/psyche-together](https://app.psycheai.io/psyche-together) |
| [Psyche Pair](psyche-pair) | Writes your profile for our matchmaker | [psycheai.io/pair](https://psycheai.io/pair) |

Install from psycheai.io or app.psycheai.io, not from here. This repo is for reading and checking. It holds what runs in your Muse, not our website or server.

## Is it safe?

[Is PsycheAI safe?](https://psycheai.io/is-psycheai-safe) says, for each product, what it reads, what leaves your Muse, who can open it and how to delete it.

## What to look at

- `SKILL.md`: the instructions Muse follows
- `bin/`: the scripts it runs. `psyche.py`, our Instagram reader, is the same file wherever it appears
- `guide.json` and `READ.md`: how reports, questions and profiles are written
- `RELEASES.md` and `SIGNATURE.json`: every release, signed, with each file's SHA-256. Psyche Pair's skill isn't signed, so it has `SHA256SUMS` instead

## Check your copy

Ask Muse:

> Run sha256sum on SKILL.md, bin/psyche.py and guide.json in ~/workspace/skills/psycheai, and compare them with app.psycheai.io/skill/files

For Psyche Party, use `~/workspace/skills/psyche-party` and `app.psycheai.io/party-skill/files`.

## Questions, or something wrong?

Email admin@psycheai.io. The code is here to read; all rights reserved.
