---
name: aya-captures
description: Use when asked to copy, export, get, download activity log captures from iCloud, or when asked to upload, import, restore, push an edited captures file back to the phone app via iCloud
---

# Aya Captures File Transfer (formerly aia-captures)

Export or import the live `captures.txt` file, or inspect the encrypted archive artifact that backs
up both capture sources.

## Export (iCloud to local)

Copy captures from the phone's iCloud-synced location to a local directory.

```bash
aia-export                    # → ~/Sandbox/AiA_test/Staging/captures_YY-MM-DD.txt
aia-export ~/Downloads        # → ~/Downloads/captures_YY-MM-DD.txt
```

- Output is date-stamped; same-day duplicates get numeric suffix
- Source: `~/Library/Mobile Documents/iCloud~com~magicwavesoftware~AyaCapture/Documents/captures.txt`

## Import (local to iCloud)

Overwrite the iCloud captures file with an edited local copy. Use after removing migrated entries from a local copy.

```bash
aia-import                        # from ~/Downloads/captures.txt
aia-import ~/path/to/edited.txt   # from specific file
```

- Destination: same iCloud path as above
- Syncs back to the phone app automatically

## Archive backup

For backup/export or disaster-recovery requests, check the archive repo artifact instead of only the
live iCloud file:

- Ciphertext: `aya-activities-archive/encrypted/latest-capture-sources.tar.gz.age`
- Plaintext status: `aya-activities-archive/status/capture-sources.status.json`
- Encrypted payload contents: `captures.txt`, `rc-captures.txt`, `manifest.json`
