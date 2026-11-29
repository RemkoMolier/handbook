# handbook

How I do things on my own accounts, keys and machines, with the background of why: one how-to per topic, in [how-to/](how-to/).

| How-to                                                | What it covers                                                                                                                                          |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [My OpenPGP key](how-to/openpgp-key.md)               | The key I sign and log in with, and the encrypted USB stick with its backup: what I have, how to make the key, load the Nitrokeys, use it on a computer |
| [My GitHub account](how-to/github-account.md)         | Two-factor authentication with both Nitrokeys, and where the recovery codes belong                                                                      |
| [A repository on GitHub](how-to/github-repository.md) | How I publish a new repository: the first commit, the settings, the rules for `main`, and how to see that they hold                                     |

The steps are written for me to run by hand, one command at a time, not by a script.
Every change reaches `main` as a squash that GitHub signs for whoever is logged in as me, so that signature does not show that I have read it.
A tag `read-…` does: I sign it, with a touch, when I have read the how-tos as they are there.

Before following one, see that the newest of these tags is mine, and read what has changed since.
The second line has to print `VALIDSIG`, or I do not go on; it looks for the key this computer signs with, not for one that this repository names.
If the third one prints nothing, nothing has changed.

```sh
git switch main && git pull --ff-only --tags && TAG=$(git tag --list 'read-*' --sort=-refname | head -n 1) && echo "$TAG"
KEY=$(git config --global user.signingkey | tr -d '!') && git verify-tag --raw "$TAG" 2>&1 | grep "VALIDSIG ${KEY:?this computer has no signing key}" || echo "STOP: not signed by me"
git diff "$TAG" -- README.md how-to
```

When I have read it all, I sign that:

```sh
TAG=read-$(date +%Y-%m-%d-%H%M) && git tag -s "$TAG" -m "I have read the how-tos" && git push origin "refs/tags/$TAG"
```

[AGENTS.md](AGENTS.md) has the rules for agents working in this repository.
