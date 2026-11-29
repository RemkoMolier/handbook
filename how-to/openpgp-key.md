# My OpenPGP key

The key I sign commits with, log in with over SSH, and can receive encrypted mail with, and the encrypted USB stick that holds its backup.

## Background

On 2026-11-28 I made a new key, because I could not find the primary key of my previous one.
That one was made on 2025-11-23 and has the fingerprint `1F476D92728DFC65F15E40464F3984ECAE4A5BAF`.
Its subkeys were on my two Nitrokeys, but without its primary key I could not add an address such as GitHub's noreply address, extend it or revoke it.
The same goes for my key `60E139A09A45DCC1CEADA28ACAA1B2810DAA078F` from 2024-11-01.

The old keys cannot be revoked.
Loading the new subkeys onto the Nitrokeys on 2026-11-28 destroyed the only copies of the old key's secret subkeys that I knew of, so nobody can sign or decrypt with it any more.
Anything encrypted only to the old key can no longer be read; nothing encrypted to it needed keeping.

### How the key is set up

- **ed25519.**
  The primary key and the signing and authentication subkeys are ed25519, the encryption subkey cv25519.
  GitHub, Forgejo, OpenSSH and every OpenPGP program since 2014 read them; GnuPG 1.4 and very old SSH servers do not.
- **The primary key only certifies, and never expires.**
  It exists only in the backup on the backup stick, and in a GnuPG folder in memory while I use it: to add an address, extend the subkeys, load a Nitrokey or revoke.
- **Three subkeys, for signing, encryption and authentication (SSH), expire after two years.**
  Extending them needs the backup, so every two years I find out whether it still works.
- **Both Nitrokeys hold the same three subkeys**, so either one can stand in for the other.
- **A Nitrokey signs only when I touch it**, and does not ask for the PIN every time.
  At first it needed no touch, so once I had typed the PIN, any program running under my account could sign while it was plugged in.
  On 2026-11-29 one did: cocogitto, in a copy that was only for a test, read git's configuration in its own way and signed with this key without anyone noticing.
- **GitHub and this repository only get a copy of the public key with the noreply address on it.**
  GitHub publishes every address on an uploaded key at `github.com/RemkoMolier.gpg`, and this repository is public.
  The complete public key, with my own address too, is in the backup; for encrypted mail I send it myself.

### How the backup stick is set up

- **VeraCrypt, not LUKS.**
  VeraCrypt opens on Linux, macOS and Windows with the VeraCrypt app, and on Linux also without it: cryptsetup reads VeraCrypt volumes.
  LUKS only opens on Linux.
- **The whole stick is one volume**, with no partition table.
  To any computer without the password the stick looks empty or unformatted; Windows offers to format it, which I must never accept.
- **A full format, not a quick one**, filled the whole stick with random data first.
  Nothing that was on the stick before can be read back, and nobody can see how much of it is in use.
- **FAT as the file system**, so every computer can read it.
  It has no Unix permissions, which a backup on an encrypted stick does not need.
- **VeraCrypt keeps a copy of the volume header at the end of the stick.**
  If the header at the start gets damaged, that copy still opens the volume.

## What I have

| What                  | Value                                                                                                                                                                                  |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Fingerprint           | `D516B0DB323ADEF9739857101CB38BB3E78D5838`, made 2026-11-28, never expires                                                                                                             |
| Signing subkey        | `201CD0D7F993BE6CEE05D0259C59B18912519B5B` (ed25519)                                                                                                                                   |
| Encryption subkey     | `73F702216AD78EF7911051FD7FC7C32815866467` (cv25519)                                                                                                                                   |
| Authentication subkey | `9FB4ACA60BACA144CD4709AACC6D19F472D5DD63` (ed25519)                                                                                                                                   |
| Subkeys expire        | 2028-11-27; extend them before then                                                                                                                                                    |
| Addresses             | `16520301+RemkoMolier@users.noreply.github.com` (primary), and my own, which is only on the complete public key                                                                        |
| Held by               | Two Nitrokeys, each with all three subkeys, and an encrypted USB stick with the backup                                                                                                 |
| Settings              | Both Nitrokeys sign only with a touch, since 2026-11-29; the PIN is not forced for every signature                                                                                     |
| Public key            | [openpgp-public-key.asc](openpgp-public-key.asc), the copy with the noreply address; the complete one is in the backup                                                                 |
| Published on          | GitHub, added 2026-11-28: the noreply copy as GPG key, and the authentication subkey as SSH key `SHA256:zCbS0oS7JSTyO398JSE+HGatDmJFj9/21XyqbDODTck`                                   |
| Old keys              | `1F476D92728DFC65F15E40464F3984ECAE4A5BAF` and `60E139A09A45DCC1CEADA28ACAA1B2810DAA078F`: deleted from GitHub 2026-11-28 (GitHub had no SSH key from them); still on keys.openpgp.org |

A Nitrokey shows its own serial number and settings with `gpg --card-status`.

## Open the backup stick

This uses cryptsetup, so it works on any Linux computer, with or without VeraCrypt.
The first command lists the USB drives, with `usb` in the second column; set `STICK` to the stick's name from there.
cryptsetup asks for the volume's password: I type it.

```sh
lsblk -o NAME,TRAN,SIZE,MODEL
STICK=/dev/sdb  # the stick, from the list
sudo cryptsetup open --type tcrypt --veracrypt "$STICK" vc-secret
udisksctl mount -b /dev/mapper/vc-secret
```

`udisksctl` prints where it mounted the volume.

- If the volume has a PIM, add `--veracrypt-query-pim` to `cryptsetup open`, and cryptsetup asks for it.
- If the volume will not open because its header is damaged, add `--tcrypt-backup` to use the copy at the end of the stick.

## Close the backup stick

Before unplugging the stick:

```sh
sync
udisksctl unmount -b /dev/mapper/vc-secret
sudo cryptsetup close vc-secret
```

## Make the key

Run these steps in a terminal in this repository's folder, with the backup stick at hand.
They take about fifteen minutes.

1. Open the backup stick, as [Open the backup stick](#open-the-backup-stick) says.
   Check that the folder it is mounted on really is on the USB stick: the second command must print a line with `usb` at the end.

   ```sh
   BACKUP=$(findmnt -n -o TARGET /dev/mapper/vc-secret)
   lsblk -s -o NAME,TRAN "$(findmnt -n -o SOURCE -T "$BACKUP" | sed 's/\[.*//')"
   ```

1. Start a GnuPG folder in memory, in `/dev/shm`, so the primary key is not written to a file on this computer's disk.
   Memory can still reach the disk through swap or hibernation, so this is for a computer whose disk is encrypted; the primary key stays protected by its passphrase there too.
   `gpg -K` must list no keys.

   ```sh
   export GNUPGHOME=$(mktemp -d /dev/shm/gnupg.XXXXXX)
   grep '^pinentry-program' ~/.gnupg/gpg-agent.conf > "$GNUPGHOME/gpg-agent.conf"
   gpg -K
   ```

1. Make the primary key.
   pinentry asks for a passphrase twice: I type it.
   It protects the primary key in the backup, and I need it every two years to extend the subkeys, so I keep it where I will still find it then.

   ```sh
   gpg --quick-generate-key "Remko Molier <16520301+RemkoMolier@users.noreply.github.com>" ed25519 cert never
   FPR=$(gpg --list-keys --with-colons | awk -F: '$1 == "fpr" { print $10; exit }')
   echo "$FPR"
   ```

1. Add my own address, and keep the noreply address as the primary one.
   Only addresses I use go on the key: adding one later from the backup takes a minute, but once the key has gone out with an address, the address can only be marked as revoked, not taken off.

   ```sh
   ADDRESS=me@example.org  # my own address
   gpg --quick-add-uid "$FPR" "Remko Molier <$ADDRESS>"
   gpg --quick-set-primary-uid "$FPR" "Remko Molier <16520301+RemkoMolier@users.noreply.github.com>"
   ```

1. Add the three subkeys, in this order: loading a Nitrokey counts on key 1 signing, key 2 encrypting and key 3 authenticating.

   ```sh
   gpg --quick-add-key "$FPR" ed25519 sign 2y
   gpg --quick-add-key "$FPR" cv25519 encr 2y
   gpg --quick-add-key "$FPR" ed25519 auth 2y
   gpg -K
   ```

   `gpg -K` shows the key like this, with today's date and the date two years on:

   ```text
   sec   ed25519 2026-11-28 [C]
   uid           [ultimate] Remko Molier <16520301+RemkoMolier@users.noreply.github.com>
   uid           [ultimate] Remko Molier <me@example.org>
   ssb   ed25519 2026-11-28 [S] [expires: 2028-11-27]
   ssb   cv25519 2026-11-28 [E] [expires: 2028-11-27]
   ssb   ed25519 2026-11-28 [A] [expires: 2028-11-27]
   ```

1. Write the backup.
   Exporting the secret key asks for the passphrase.
   `ls` must show four files, none of them empty.

   ```sh
   OUT="$BACKUP/gpg-$FPR"
   mkdir "$OUT"
   gpg --armor --export-secret-keys "$FPR" > "$OUT/secret-key.asc"
   gpg --armor --export "$FPR" > "$OUT/public-key.asc"
   gpg --armor --export --export-filter "keep-uid=mbox = 16520301+RemkoMolier@users.noreply.github.com" "$FPR" > "$OUT/public-key-github.asc"
   cp "$GNUPGHOME/openpgp-revocs.d/$FPR.rev" "$OUT/revocation-certificate.asc"
   sync
   ls -l "$OUT"
   ```

1. Check that the backup can be read back, in a second GnuPG folder in memory.
   The list must start with `sec`, not `sec#`: `#` would mean the secret primary key is missing.

   ```sh
   CHECK=$(mktemp -d /dev/shm/check.XXXXXX)
   gpg --homedir "$CHECK" --import "$OUT/secret-key.asc"
   gpg --homedir "$CHECK" -K
   gpgconf --homedir "$CHECK" --kill all
   rm -rf "$CHECK"
   ```

1. Copy the public key with the noreply address into this repository.
   In *What I have*, first move the key this one replaces to *Old keys*, with its fingerprint and its SSH key's, then fill in the new key from this list.
   In the commands of this how-to, replace the old fingerprint and signing subkey with the new ones.

   ```sh
   cp "$OUT/public-key-github.asc" how-to/openpgp-public-key.asc
   gpg --show-keys how-to/openpgp-public-key.asc
   gpg -K --with-subkey-fingerprints
   ```

1. Close the GnuPG folder in memory.
   Keep the backup stick open when loading the Nitrokeys next; otherwise close it, as [Close the backup stick](#close-the-backup-stick) says.

   ```sh
   gpgconf --kill all
   rm -rf "$GNUPGHOME"
   unset GNUPGHOME
   ```

## Load the Nitrokeys

Both Nitrokeys stay plugged in, and both get the same three subkeys from the backup, one after the other.
Each one is loaded in a fresh GnuPG folder in memory: saving after moving a subkey onto a Nitrokey takes it out of the folder, so the second Nitrokey needs the backup imported again, unless the shortcut below works.
Loading replaces whatever keys a Nitrokey held.
The backup stick stays open.

### List the Nitrokeys

This makes the everyday GnuPG let go of them.
Each line ends in a Nitrokey's serial number.

```sh
gpgconf --kill scdaemon
gpg-card list --cards
```

### Load one Nitrokey

Do this twice, once for each serial number.

1. Start a GnuPG folder in memory and import the backup into it.
   `SERIAL` is the Nitrokey being loaded: the first in the list the first time, the second one the second time.
   Importing may ask for the key's passphrase.

   ```sh
   SERIAL=$(gpg-card list --cards | awk 'NR == 1 { print $2 }')  # the second time: NR == 2
   echo "$SERIAL"
   export GNUPGHOME=$(mktemp -d /dev/shm/gnupg.XXXXXX)
   cp ~/.gnupg/scdaemon.conf "$GNUPGHOME/"
   grep '^pinentry-program' ~/.gnupg/gpg-agent.conf > "$GNUPGHOME/gpg-agent.conf"
   BACKUP=$(findmnt -n -o TARGET /dev/mapper/vc-secret)
   FPR=D516B0DB323ADEF9739857101CB38BB3E78D5838
   gpg --import "$BACKUP/gpg-$FPR/secret-key.asc"
   ```

1. Choose this Nitrokey.
   The *Application ID* that `gpg --card-status` shows must be `$SERIAL`.

   ```sh
   gpg-card list --info "$SERIAL"
   gpg --card-status | grep 'Application ID'
   echo "$SERIAL"
   ```

1. Tell the Nitrokey to expect ed25519 keys.
   The first line `gpg --card-edit` shows is the *Application ID* again: check it is still `$SERIAL` before typing anything.

   ```sh
   gpg --card-edit
   ```

   At the `gpg/card>` prompt, type `admin`, then `key-attr`.
   It asks three times, once per key: choose `2` (ECC), then `1` (Curve 25519), and type the Admin PIN when asked.
   A Nitrokey that still has its factory PINs (`123456`, Admin `12345678`) needs new ones: type `passwd` and change both.
   Then type `quit`.

1. Move the three subkeys onto the Nitrokey.

   ```sh
   gpg --edit-key "$FPR"
   ```

   At the `gpg>` prompt, type, one line at a time:

   ```text
   key 1
   keytocard        choose 1 (Signature key)
   key 1
   key 2
   keytocard        choose 2 (Encryption key)
   key 2
   key 3
   keytocard        choose 3 (Authentication key)
   save
   ```

   `key N` selects subkey N and typing it again deselects it.
   Each `keytocard` asks for the key's passphrase and the Admin PIN, and asks before replacing a key already on the Nitrokey: answer `y`.

   **A shortcut for the first Nitrokey:** type `quit` instead of `save`, and answer `y` to *Quit without saving?*.
   `keytocard` has already written the subkeys onto the Nitrokey; `save` only swaps them in the folder for pointers to it.
   Without `save`, GnuPG 2.4 is meant to leave the subkeys in the folder, but it has had bugs that swapped them anyway ([T6386](https://dev.gnupg.org/T6386), [T6377](https://dev.gnupg.org/T6377)), so check:

   ```sh
   gpg -K
   ```

   - Three `ssb` lines: the subkeys are still in the folder.
     Leave the folder open, set `SERIAL` to the second serial number, and go on with choosing the second Nitrokey.
   - Any `ssb>` line: that subkey is only a pointer to the Nitrokey now.
     Close the folder, and load the second Nitrokey from the start.

1. Close the GnuPG folder in memory.

   ```sh
   gpgconf --kill all
   rm -rf "$GNUPGHOME"
   unset GNUPGHOME
   ```

### Check both Nitrokeys

For each Nitrokey, the three fingerprints must be the three subkeys of the public key in this repository, in the same order: signing, encryption, authentication.

```sh
gpgconf --kill scdaemon
for serial in $(gpg-card list --cards | awk '{ print $2 }'); do
  echo "Nitrokey $serial:"
  gpg-card list "$serial" | awk '/stored fpr/ { print "  ", $NF }'
done
echo "Subkeys:"
gpg --show-keys --with-colons how-to/openpgp-public-key.asc | awk -F: '$1 == "sub" { use = $12 } $1 == "fpr" && use { print "  ", $10, use; use = "" }'
```

Then switch on [a touch for every signature](#a-touch-for-every-signature), and close the backup stick, as [Close the backup stick](#close-the-backup-stick) says.

## Use the key on a computer

This needs only the public key from this repository and a Nitrokey, not the backup.

1. Import the public key and trust it as my own.

   ```sh
   gpg --import how-to/openpgp-public-key.asc
   FPR=D516B0DB323ADEF9739857101CB38BB3E78D5838
   echo "$FPR:6:" | gpg --import-ownertrust
   ```

1. Plug in a Nitrokey and let gpg learn which subkeys it holds.
   `gpg -K` then lists the subkeys as `ssb>`, with the Nitrokey's serial number.

   ```sh
   gpgconf --kill scdaemon
   gpg --card-status
   gpg -K
   ```

1. Sign git commits with the signing subkey.
   The `!` means exactly this subkey.

   ```sh
   git config --global user.email 16520301+RemkoMolier@users.noreply.github.com
   git config --global user.signingkey '201CD0D7F993BE6CEE05D0259C59B18912519B5B!'
   git config --global commit.gpgsign true
   git config --global tag.gpgsign true
   ```

1. Use the authentication subkey for SSH.
   With `enable-ssh-support` in `~/.gnupg/gpg-agent.conf`, gpg-agent offers it to SSH by itself.
   This prints its public SSH key, for GitHub (*Settings → SSH and GPG keys → New SSH key*) and for servers' `authorized_keys`:

   ```sh
   gpg --export-ssh-key "$FPR"
   ```

   This checks that GitHub lets the Nitrokey in: it asks for the PIN, then greets me with *Hi RemkoMolier!*.

   ```sh
   ssh -T git@github.com
   ```

1. Give GitHub the public key for verifying commits: *Settings → SSH and GPG keys → New GPG key*, with the contents of [openpgp-public-key.asc](openpgp-public-key.asc).

After swapping one Nitrokey for the other, gpg still asks for the first one; this makes it use the one plugged in:

```sh
gpg-connect-agent "scd serialno" "learn --force" /bye
```

## The PIN for every signature, or once

Each Nitrokey has a setting *Signature PIN*, which `gpg --card-status` shows.

- **Forced**: the Nitrokey makes a signature only after the PIN was typed for that one signature.
  Nothing on the computer can sign without me, but every commit asks for the PIN, and an agent's commit waits until I type it.
- **Not forced**: after the PIN is typed once, the Nitrokey signs until it is unplugged or GnuPG's card daemon restarts.
  Without [a touch](#a-touch-for-every-signature), anything running under my account can then sign while the Nitrokey is plugged in.

The setting is on each Nitrokey, so a change is made on both.
With both plugged in, choose one first, as in [Load the Nitrokeys](#load-the-nitrokeys):

```sh
gpgconf --kill scdaemon
gpg-card list --cards
gpg-card list --info "$(gpg-card list --cards | awk 'NR == 1 { print $2 }')"  # the other one: NR == 2
gpg --card-edit
```

Check that the *Application ID* at the top is that Nitrokey, then type `admin`, then `forcesig`, which switches the setting between forced and not forced; it asks for the Admin PIN.
The *Signature PIN* line shows the new setting; type `quit`.

## A touch for every signature

Each Nitrokey can ask for a touch before it signs; `gpg --card-status` shows this as *UIF setting*.
The PIN protects a Nitrokey that someone else has; the touch protects mine while it is plugged in, from what runs under my account.

The setting is on each Nitrokey, so it is made on both.
With both plugged in, choose one first, as for the PIN.

1. Switch it on for signatures.
   After swapping one Nitrokey for the other, GnuPG's card daemon may not see the new one: the first command restarts it.

   ```sh
   gpgconf --kill scdaemon
   gpg --card-edit
   ```

   Check that the *Application ID* at the top is that Nitrokey, then type `admin`, then `uif 1 on`; it asks for the Admin PIN.
   Never type `uif 1 permanent`: that cannot be switched off again.
   Type `quit`.

1. See that it is on: the line has to say `Sign=on`.

   ```sh
   gpg --card-status | grep 'UIF setting'
   ```

1. Try it: the Nitrokey blinks and waits about 15 seconds for the touch, and then this prints `signed`.
   Without the touch, gpg reports *Bad PIN* and asks for none the next time: the PIN was right, and no try was lost (`PIN retry counter` in `gpg --card-status` still starts with 3).

   ```sh
   echo test | gpg --local-user 201CD0D7F993BE6CEE05D0259C59B18912519B5B! --sign > /dev/null && echo signed
   ```

## Retire the old keys

Once both Nitrokeys hold the new subkeys, for each key in *Old keys* in *What I have* that is not retired yet:

1. On GitHub, under *Settings → SSH and GPG keys*, delete the old key twice over: its GPG key, and its authentication subkey as SSH key.
   Commits GitHub has already verified stay verified.
   Where else the old SSH key is in an `authorized_keys`, swap it for the new one there too.

1. On [keys.openpgp.org/manage](https://keys.openpgp.org/manage), take down the addresses of the old key: it mails a link to the address, and the page behind it unpublishes the address.

1. On each computer, remove what still points to the old key on the Nitrokeys: its subkey entries in GnuPG, and its authentication subkey in gpg-agent's list of SSH keys.
   Otherwise SSH offers the old key first, and gpg-agent asks for a Nitrokey that holds it.
   The old public key stays, so old signatures can still be checked.
   The keygrips are looked up first, because they can no longer be found once the subkey entries are gone.
   gpg-agent deletes the entries itself: `gpg --delete-secret-keys` answers *Not found* when the primary key is not on the computer (GnuPG 2.4.9 with keyboxd, 2026-11-28).
   `--stub-only` deletes only pointers to a Nitrokey, never a real private key, and gpg-agent asks to confirm each one in a window.

   ```sh
   OLD=1F476D92728DFC65F15E40464F3984ECAE4A5BAF  # the old key's fingerprint, from Old keys
   GRIP=$(gpg --with-colons --with-keygrip -K "$OLD" | awk -F: '$1 == "sec" || $1 == "ssb" { use = $12 } $1 == "grp" && use ~ /a/ { print $10 }')
   echo "$GRIP"
   test "${#GRIP}" = 40 && sed -i "/^$GRIP/d" ~/.gnupg/sshcontrol
   for grip in $(gpg --with-colons --with-keygrip -K "$OLD" | awk -F: '$1 == "grp" { print $10 }'); do
     gpg-connect-agent "DELETE_KEY --stub-only $grip" /bye
   done
   gpg-connect-agent reloadagent /bye
   gpg -K "$OLD"
   ssh-add -l
   ```

   `echo` prints one keygrip, 40 characters; with anything else, `test` leaves the list alone, since an empty keygrip would match every line of it.
   Each `DELETE_KEY` answers `OK`, or *No secret key* for a part that was never on this computer, such as the primary key.
   `gpg -K` then answers *No secret key*, and `ssh-add -l` lists only the new key, with `cardno:` and the Nitrokey's serial number.

1. Note in *Old keys* what is done.

## Make a new backup stick

This erases everything on the stick.
Plug in only the new stick, and find its device: `lsblk -o NAME,TRAN,SIZE,MODEL` lists the USB drives with `usb` in the second column, and `ls -l /dev/disk/by-id/ | grep usb` shows which name points to it.
Set `STICK` to that name, and look at what it names before the command that erases it: `test -b` only stops that one if the name is no device.

```sh
STICK=/dev/disk/by-id/usb-new-stick  # the new stick's name, from that list
lsblk -o NAME,TRAN,SIZE,MODEL "$STICK"
```

`lsblk` has to show the new stick, by its size and model, and nothing else.
Only then:

```sh
test -b "$STICK" && sudo veracrypt --text --create "$STICK"
```

VeraCrypt asks its questions one at a time.
For a stick like this one: a normal volume, on the whole device, file system FAT, and no quick format.
It asks for a password and a PIM (I type them), and for random keystrokes to mix into the key.

Then copy the backup folder over from the old stick.
