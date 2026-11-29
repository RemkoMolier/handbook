# handbook

How I do things on my own accounts, keys and machines, with the background of why: one how-to per topic, in [how-to/](how-to/).

| How-to                                        | What it covers                                                                                                                                          |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [My OpenPGP key](how-to/openpgp-key.md)       | The key I sign and log in with, and the encrypted USB stick with its backup: what I have, how to make the key, load the Nitrokeys, use it on a computer |
| [My GitHub account](how-to/github-account.md) | Two-factor authentication with both Nitrokeys, and where the recovery codes belong                                                                      |

The steps are written for me to run by hand, one command at a time, not by a script.
Before following one, check that the last change to it is a commit signed by me:

```sh
git log -1 --show-signature -- how-to/openpgp-key.md
```

For another how-to, change the file name.

[AGENTS.md](AGENTS.md) has the rules for agents working in this repository.
