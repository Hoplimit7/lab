# Contributing

## The loop

1. Pull `main`, then make a branch: `git switch -c yourname/short-description`
2. Commit small. Say what changed and why.
3. Push and open a pull request.
4. One other person approves. Then squash-merge and delete the branch.

Nobody pushes straight to `main`, owners included.

## Secrets - the one hard rule

Never commit:

- Channel keys / PSKs, admin keys, or channel share URLs
- API tokens, passwords, MQTT credentials
- `config.py`, `.env`, or database files

Real values live in your own gitignored `config.py`. If a new setting is
needed, add it to `config.example.py` with a fake value.

If something does get committed: say so right away and rotate it. Deleting the
file in a later commit does not remove it from history.

## Radio etiquette

Anything that transmits on a live mesh gets tested on a private test channel
first, and the pull request says how often it transmits and on which channel.

## Ideas and decisions

- Rough idea -> Discussion
- Agreed piece of work -> Issue
- A decision that affects everyone -> short note in `docs/decisions/`
