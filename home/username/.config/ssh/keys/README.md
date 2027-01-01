# Generating keys
Generated `SSH keys` should meet the following criteria:
* Key derivation function (`KDF`) rounds: `100` (`-a 100`).
* `Private and public key` per `host` and its `users`.
* `Private and public key` are saved in their `own user directory`.

Example for the `internal` host `host1.local`, which has the users `user1` and `user2`:
```bash
$ mkdir "./internal/host1.local/user1/"
$ ssh-keygen \
    -a 100 \
    -t mldsa44-ed25519 \
    -f "./internal/host1.local/user1/user1@host1.local_mldsa44_ed25519"
Generating public/private mldsa44-ed25519 key pair.
Enter passphrase for "user1@host1.local_mldsa44_ed25519" (empty for no passphrase):
Enter same passphrase again:
[...]
$ mkdir "./internal/host1.local/user2/"
$ ssh-keygen \
    -a 100 \
    -t mldsa44-ed25519 \
    -f "./internal/host1.local/user2/user2@host1.local_mldsa44_ed25519"
Generating public/private mldsa44-ed25519 key pair.
Enter passphrase for "user2@host1.local_mldsa44_ed25519" (empty for no passphrase):
Enter same passphrase again:
[...]
```

## Ensure file integrity and authenticity
Generate `checksum` files for each `private and public key` and `detached, ASCII armoured` PGP signature files for the `public key` (`user2` is left out intentionally):
```bash
$ cd "./internal/host1.local/user1/"
$ b2sum \
    "./user1@host1.local_mldsa44_ed25519" \
    > "./user1@host1.local_mldsa44_ed25519.b2"
$ b2sum \
    --check \
    "./user1@host1.local_mldsa44_ed25519.b2"
./user1@host1.local_mldsa44_ed25519: OK
$ b2sum \
    "./user1@host1.local_mldsa44_ed25519.pub" \
    > "./user1@host1.local_mldsa44_ed25519.pub.b2"
$ b2sum \
    --check \
    "./user1@host1.local_mldsa44_ed25519.pub.b2"
./user1@host1.local_mldsa44_ed25519.pub: OK
$ gpg \
    --detach-sign \
    --armour \
    "./user1@host1.local_mldsa44_ed25519.pub.b2"
$ gpg \
    --verify \
    "./user1@host1.local_mldsa44_ed25519.pub.b2.asc"
    "./user1@host1.local_mldsa44_ed25519.pub.b2"
gpg: Signature made [...]
[...]
gpg: Good signature from [...]
[...]
```

# Usage
The keys in this directory have the following usage.

## External
| Index | Deprecated? | Key file                              | Usage                              | Comment                                               |
| ----: | :---------: | :------------------------------------ | :--------------------------------- | :---------------------------------------------------- |
|     1 |     [ ]     |                                       |                                    |                                                       |

### Commands
#### Key 1
```bash
```

## Internal
| Index | Deprecated? | Key file                              | Usage                              | Comment                                               |
| ----: | :---------: | :------------------------------------ | :--------------------------------- | :---------------------------------------------------- |
|     1 |     [ ]     |                                       |                                    |                                                       |

### Commands
#### Key 1
```bash
```

## Global
| Index | Deprecated? | Key file                              | Usage                              | Comment                                               |
| ----: | :---------: | :------------------------------------ | :--------------------------------- | :---------------------------------------------------- |
|     1 |     [ ]     |                                       |                                    |                                                       |

### Commands
#### Key 1
```bash
$ ssh-keygen \
    -a 100 \
    -t mldsa44-ed25519 \
    -f "./<remote_username>@<remote_hostname>_<key_type>[_<key_length>]"
```
