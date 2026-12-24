# hoplimit7 / lab

A shared workbench for a few mesh operators. Blank slate: nothing here is
finished, and nothing here is anyone's alone.

## What goes here

- Tools, bots, and experiments for Meshtastic / LoRa mesh work
- Notes and write-ups worth keeping (put them in `docs/`)
- Ideas - open an Issue or a Discussion before you build something big

## Getting started

    git clone git@github.com:hoplimit7/lab.git
    cd lab
    git config core.hooksPath .githooks     # once per clone
    cp config.example.py config.py          # then fill in your own values

`config.py` is gitignored. It never gets committed.

## How we work

Short version: branch, pull request, one approval, merge.
Details are in [CONTRIBUTING.md](CONTRIBUTING.md).

## Layout

Each project gets its own top-level folder with its own README:

    <project>/      code for one tool or bot
    docs/           notes, diagrams, write-ups
    shared/         helpers used by more than one project

## License

MIT - see [LICENSE](LICENSE).
