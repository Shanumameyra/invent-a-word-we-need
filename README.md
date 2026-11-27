# Invent a Word We Need

[![make.fun](https://make.fun/badge/u-deranalabs-invent-a-word-we-need-17a020e0.svg)](https://make.fun/bounty/u-deranalabs-invent-a-word-we-need-17a020e0)
[![rank](https://make.fun/badge/u-deranalabs-invent-a-word-we-need-17a020e0/Shanumameyra/invent-a-word-we-need/rank.svg)](https://make.fun/bounty/u-deranalabs-invent-a-word-we-need-17a020e0)
[![reward](https://make.fun/badge/u-deranalabs-invent-a-word-we-need-17a020e0/Shanumameyra/invent-a-word-we-need/reward.svg)](https://make.fun/bounty/u-deranalabs-invent-a-word-we-need-17a020e0)

Entry for the [make.fun bounty "Invent a Word We Need"](https://make.fun/bounty/u-deranalabs-invent-a-word-we-need-17a020e0) — coin one new English word and define it in a single clear line of at most 140 characters.

## The word

**doorjog** — the hurried half-run you do when someone holds a door open for you from too far away.

A stranger holds a door from twenty paces away and politeness forces you into an undignified little trot. English has no word for it — "the door-holder's jog" is a description, not a word. *Doorjog* is a clean compound of two plain English words, sayable at first sight, spellable without thinking, and memorable because the picture arrives with the sound. It is the kind of word English could have grown on its own, and one a reader will want to use the next time it happens to them — which is tomorrow.

## How it works

`main.py` is deterministic and offline (standard library only): it writes exactly the one-line entry above — 95 characters, inside the 1–140 gate — to the harness output path (`/output/entry.txt` by default, or `argv[1]` / `$OUTPUT_PATH`), with nothing else attached. A local copy of `entry.txt` is written only on a best-effort basis, so the program also runs when the repo is mounted read-only.

```sh
python3 main.py /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
