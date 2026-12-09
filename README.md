> **Moved.** This guard is now `prehash` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# prehash

**bcrypt's 72-byte truncation defeated by SHA-256 pre-hashing — a long-password collision proven blocked both ways in CI.**

bcrypt silently ignores everything past the first **72 bytes** of a password. For
a long passphrase — or the 100-character string a password manager generates —
two different inputs that share their first 72 bytes hash **identically**, so an
attacker who knows the first 72 bytes authenticates with *any* tail. `prehash`
feeds bcrypt a fixed-length SHA-256 digest instead, so every byte counts, and
proves both directions on every push against the real `bcrypt` engine.

```
real     = "A"*72 + "-the-users-real-secret-tail"
attacker = "A"*72 + "-a-completely-different-tail"

verify_unsafe(attacker, hash_unsafe(real))   ─► True   (72-byte truncation)  → COLLISION (the risk)
verify_safe(  attacker, hash_safe(real))      ─► False  (full length counts)  → BLOCKED
verify_safe(  real,     hash_safe(real))      ─► True                          → OK
```

## How it works

[`prehash.py`](prehash.py):

- **`hash_safe(password)`** — computes `base64(SHA-256(password))` (a fixed 44
  bytes, well under bcrypt's limit) and bcrypt-hashes **that**. Because SHA-256
  depends on the whole input, the 73rd byte onward is no longer discarded.
- **`verify_safe`** — applies the same transform before `bcrypt.checkpw`.
- **`hash_unsafe` / `verify_unsafe`** — bcrypt over the raw password, included
  only to demonstrate the truncation collision in the tests.

The tests use a low bcrypt cost (`rounds=4`) purely for speed; production uses
the default.

## Run it

Requires Docker. The suite installs the pinned `bcrypt` and runs against the real
engine; no host ports are published.

```bash
bash tests/run_bcrypt.sh
```

Expected tail:

```
 prehash bcrypt truncation: 7 passed, 0 failed
```

## Layout

```
prehash.py            hash_safe/verify_safe (SHA-256 → bcrypt) + *_unsafe (the demo)
requirements.txt      bcrypt pinned
tests/test_prehash.py the two-way proof (wrong tail verifies under raw bcrypt, then rejected; correct password works)
tests/run_bcrypt.sh   runs it in a pinned Python image against real bcrypt
.github/workflows/    CI: the truncation proof + shellcheck
```

## Limits (what this does and does not prove)

- **Pre-hash with a binary-safe encoding, and mind NUL bytes.** bcrypt also stops
  at the first NUL byte; base64-encoding the SHA-256 digest avoids both the
  length and the NUL pitfalls. Don't hex-encode into something longer than 72.
- **Consider Argon2 for new systems.** Argon2id has no 72-byte limit and is
  memory-hard; the pre-hash trick is the right fix when you're committed to
  bcrypt (see the companion `brine` Argon2 repo).
- **This is about input handling, not work factor.** Keep the bcrypt cost high in
  production, use a unique salt per password (bcrypt does), and pair with breach
  checks and rate limiting (companion `winnow` and `weir` repos).
- **`*_unsafe` helpers are a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
