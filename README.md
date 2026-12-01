# JwwToDxf — release status

This repository contains **only** `versions.json`, the version-status file read by the
JwwToDxf desktop tool to tell users whether their copy is current.

It contains no source code, no binaries, and no download links.
To obtain the tool, contact the developer through your usual channel.

## versions.json

| Field              | Meaning                                                                 |
|--------------------|-------------------------------------------------------------------------|
| `schema`           | Format version. Must be `1`.                                            |
| `latest_version`   | Newest released version. Older copies show a small "update available" note. |
| `minimum_version`  | Copies older than this are retired: converting is disabled.             |
| `blocked_versions` | Individual retired versions (must be older than `latest_version`).      |
| `message_en/_ja`   | Short plain-text notice (max 500 characters each).                      |

Invalid files are ignored by the tool (treated as offline).
