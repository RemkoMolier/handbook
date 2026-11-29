# Working in this repository

My handbook: one how-to per topic in `how-to/`, each with its background and its steps.
[README.md](README.md) lists them.

- **The steps are run by me, not by an agent.**
  An agent may draft or change a how-to, but every command is written out in it: no scripts that a step calls, no steps kept in other files.
- **Never type a passphrase, PIN, recovery code or one-time code**, and never ask for one.
  Where a step needs one, the how-to says that I type it.
- **Never make, move or push a `read-…` tag**: it says that I have read the how-tos, and only I can say that.
- **Only what may be public**: this repository is, so no private keys, passphrases, PINs or recovery codes, encrypted ones included, and no serial numbers, device names, places, or e-mail addresses other than GitHub's noreply one, on a public key neither.
  Public keys and fingerprints are fine.
- **Check every change** with `mise run check`; it must pass before a change is proposed.
- **Keep "What I have" true.**
  When a how-to has such a section, update it in the same change as what made it true, such as loading a key onto a Nitrokey.
- **Background says why.**
  When a choice changes, rewrite the background to the new choice and say what it replaced and when.
- **This repository meets my requirements** for public repositories, those of the `repo-requirements` plugin of [claude-plugins](https://github.com/RemkoMolier/claude-plugins): `/repo-requirements:public` shows where it stands.
- **Commits** follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `type(scope): description`, such as `docs(openpgp): say why a touch is needed`.
  `mise run check` checks the whole history with cocogitto.
- **GitHub settings** are not changed by an agent: say what to set, and let me do it.
- **Pull requests** reach `main` as one squashed commit, which GitHub signs and whose message is the pull request's title: it follows Conventional Commits, and cannot be corrected later ([merge a pull request](https://github.com/RemkoMolier/.github/blob/main/docs/runbooks/merge-a-pull-request.md)).
  Commits on a branch need no signature, and an agent's have none (`git commit --no-gpg-sign`).
