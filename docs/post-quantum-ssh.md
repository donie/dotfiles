# Post-quantum SSH

What was changed after the December 2026 NSA advisory on cryptography, why,
and the checks to run until the move to post-quantum SSH is finished.

## Background

- On 2026-12-01 NSA published "Immediate Actions Push Toward PQC". On
  2026-12-02 ONCD, NSA and CISA published a
  [joint statement](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities):
  AI ("Super Intelligence") labs have found results that "impact the
  security of some cryptography currently in use". Their assessment is that
  this is "not … an immediate and widespread threat". No algorithm is named.
- NSA asks for an inventory of algorithms outside CNSA (DSA, EdDSA, and
  elliptic curves other than P-384 and P-521). Filippo Valsorda's
  [reading](https://words.filippo.io/nsa-advisory/) is that 256-bit curves
  (P-256 and X25519/Ed25519) are probably weakened, while ML-KEM and ML-DSA
  are not affected. His SSH advice is to update OpenSSH to 10.6 and rotate to
  `ssh-mldsa44-ed25519` keys. That reading is an inference, not NSA wording.
- Key exchange comes first: traffic recorded today can be decrypted later
  ("harvest now, decrypt later"). Authentication keys only matter once an
  attack works in real time, so rotating keys can wait for support.

## What this repo does

- `home/private_dot_ssh/private_config.tmpl` renders `~/.ssh/config` (mode 0600):
  - `KexAlgorithms ^mlkem768x25519-sha256,sntrup761x25519-sha512,…` moves
    the post-quantum hybrids to the front and keeps the remaining defaults
    as fallbacks. `^` (OpenSSH 8.9+) reorders instead of replacing the list,
    so new defaults from OS updates still come through.
  - Only algorithms the local `ssh -Q kex` lists are written. Older OpenSSH
    refuses to start on unknown names (Debian bookworm's 9.2 has no ML-KEM
    and gets only sntrup). The file is a template rather than a symlink for
    this reason: after upgrading OpenSSH, run `./install` to re-render it.
  - `Include config.d/*` reads per-host entries from `~/.ssh/config.d/`,
    which is not tracked (the repo is public). Put VPS and homelab `Host`
    blocks there.
- `~/_runtime/bin/ssh-pq-check` (macOS) reports the state of all of the
  above in one run. It is read-only: `BatchMode`, no login, no changes.

Why the override exists: macOS ships `/etc/ssh/crypto.conf` →
`crypto/apple.conf` with `KexAlgorithms ^ecdh-sha2-nistp256` ("favoring
higher-performance FIPS algorithms"). The server picks the first method in
the client's list that it also supports, so without the override a Mac uses
P-256 even with servers that offer ML-KEM (GitHub included, checked
2026-12-03). `~/.ssh/config` is read before the system files, and the first
value wins.

## Regular check

Run `ssh-pq-check` after each macOS update, and otherwise about monthly. It
reads hosts from the `Host` aliases in `~/.ssh/config.d/*`, or from its
arguments (`ssh-pq-check user@1.2.3.4 nas`). GitHub is always included.
For a non-default port, use `host -p 2020`, `host:2020`,
`ssh://user@host:2020` or `'[2001:db8::1]:2020'`, or set `Port` in the
host's `config.d` entry.

| Line | Good | If not |
|---|---|---|
| OS default kex | `mlkem768x25519-sha256` | Apple hasn't changed its policy yet: keep the override |
| effective kex | `mlkem768x25519-sha256` | `~/.ssh/config` isn't applied: run `./install` |
| ML-DSA hybrid keys | `yes, offered by default` | Before rotating keys on this ssh, add `PubkeyAcceptedAlgorithms ^ssh-mldsa44-ed25519@openssh.com` |
| host NEGOTIATED | `mlkem768x25519-sha256` | See SRV KEX |
| host SRV KEX `no` | | The server's OpenSSH is older than 9.9 or restricts `KexAlgorithms`: see [Servers](#servers-vps-and-homelab) |
| host SRV USERKEY `yes` | That host accepts ML-DSA user keys: rotate (see [Keys](#keys)) | Wait |
| host SRV HOSTKEY `yes` | The host has an ML-DSA host key | Add one once its sshd supports it |

### When Apple ships a fix

The check prints "The OS now leads with ML-KEM: the KexAlgorithms override
can go" once Apple's own default leads with ML-KEM. Then delete the
`KexAlgorithms` block from the template, `./install`, and rerun the check.
Also look for changes in `/etc/ssh/crypto/`: a new policy file means Apple
changed how the policy works.

Status log (add a line when something changes):

| Date | macOS ssh | OS default kex | GitHub USERKEY |
|---|---|---|---|
| 2026-12-03 | OpenSSH_10.5p1 | `ecdh-sha2-nistp256` | no |

## Keys

Keep `id_ed25519` until every place that uses it accepts the new key.

1. Wait until GitHub (or the host in question) shows SRV USERKEY `yes`, or
   GitHub's changelog announces it.
2. Generate the key. macOS's 10.5 can already do this:
   `ssh-keygen -t mldsa44-ed25519 -C "<label>" -f ~/.ssh/id_mldsa44_ed25519`
3. Add the `.pub` to GitHub as a new key, and append it to
   `~/.ssh/authorized_keys` on the servers.
4. In the template, put `IdentityFile ~/.ssh/id_mldsa44_ed25519` above the
   `id_ed25519` line. Run `./install`.
5. Run `ssh-add ~/.ssh/id_mldsa44_ed25519 && ssh-add -l` to check that
   macOS's launchd agent handles the key type.
6. Run `ssh -v -T git@github.com 2>&1 | grep -E 'Offering|Authenticated'`: it
   should authenticate with the new key.
7. When nothing still needs it, remove the Ed25519 key from GitHub and from
   the servers' `authorized_keys`.

Hardware keys (`ed25519-sk`, `ecdsa-sk`) have no post-quantum variant yet.

Use the built-in ssh, not Homebrew's `openssh`: Homebrew's ssh doesn't
know `UseKeychain`, and the launchd agent would still be Apple's.

## Servers (VPS and homelab)

For each server where SRV KEX is `no`, or SRV HOSTKEY is `no`:

1. Check the version: `ssh <host> 'ssh -V; sshd -V 2>&1 | head -1'`.
   ML-KEM needs 9.9+ (the default from 10.0); hybrid ML-DSA keys need
   10.5+. Debian trixie ships 10.0. Debian bookworm (9.2) and Ubuntu 24.04
   (9.6) need a release upgrade or a backport.
2. Look for an override that leaves ML-KEM out:
   `sudo sshd -T | grep -i '^kexalgorithms'`. If the line doesn't contain
   `mlkem768x25519-sha256`, fix it in `/etc/ssh/sshd_config` or
   `sshd_config.d/`. Appliances (NAS, router, Proxmox host) may manage this
   file themselves, so check their settings UI first.
3. Once sshd supports ML-DSA, add a host key:
   `sudo ssh-keygen -t mldsa44-ed25519 -N '' -f /etc/ssh/ssh_host_mldsa44_ed25519_key`,
   add `HostKey /etc/ssh/ssh_host_mldsa44_ed25519_key` next to the existing
   ones, and run `sudo sshd -t && sudo systemctl reload ssh` (the unit is
   `sshd` on Arch).
4. Then refresh clients: `ssh-keygen -R <host>`, connect, and check the new
   fingerprint against `ssh-keygen -lf /etc/ssh/ssh_host_mldsa44_ed25519_key.pub`
   on the server.

Keep a server's step 1 and 2 results in a private note, not in this public
repo.
