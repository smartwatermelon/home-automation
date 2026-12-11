# Public repository and backup policy

This repository is public. Anything committed, including history, branches, PRs, workflow logs, and issue text, may become public and hard to retract.

## Never commit

- Passwords, access tokens, API keys, private webhook URLs, OAuth data, private keys, encryption keys, and emergency kits.
- Live Home Assistant internal storage, credential files, environment files, authentication exports, browser profiles, or device pairing data.
- Full backups, raw databases, logs, packet captures, or dumps copied from a live service.
- Unreviewed personal data, household identifiers, network topology, schedules, occupancy patterns, or device inventories.

Ignore rules do not remove tracked files, stop force-adding, or detect secrets inside text.

## Before publishing any import

1. Identify the source and whether it is the current authority.
2. Inspect the entire file and its history; do not copy a live directory wholesale.
3. Replace secret values with documented placeholders and remove private details that do not need to be public.
4. Review the resulting diff, filenames, and metadata. Scan for secrets and private identifiers, but do not treat a clean scan as proof.
5. Check that examples cannot accidentally target a real device or expose a credential.

If sensitive material is committed, stop publication, treat affected credentials as exposed, and follow the relevant rotation process. Removing a line in a later commit does not remove it from Git history.

## Backups are separate

Store encrypted system backups and their recovery keys outside this public repository. Verify the key belongs to the backup and protect both independently. Retain an old key while any backup encrypted with it remains necessary. A successful backup or checksum is not a restore test.
