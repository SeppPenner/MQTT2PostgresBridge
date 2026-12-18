# Project rules for Claude

## What this is

MQTT2PostgresBridge connects a locally running MQTT broker to a PostgreSQL database and stores every
message in a table. It is a small Python 3 script, there is no package and no build step.
`Readme.md` is the only user documentation.

Two scripts, pick one:

- `bridge.py`: subscribes to `#` on the source broker and calls the function `InsertIntoMQTTTable`
  for every message through `psycopg2`.
- `bridgeFiltering.py`: the same plus a `filterMessage(payload, topic, qos)` hook, a `True` return
  drops the message.

`SetupDatabase.sql` creates the `mqtt` database, the `mqtt` table and the `InsertIntoMQTTTable`
function, run it once before starting the bridge. `startBridge.sh` and `startBridgeFiltering.sh`
run the matching script. `requirements.txt` pins `paho-mqtt` and `psycopg2`.

## Running it

```bash
pip3 install -r requirements.txt
python3 bridge.py
```

The database credentials and broker settings are placeholders at the top of the scripts, edit them
for your environment, never commit real credentials.

## Known quirks

- **The two scripts are duplicates on purpose.** `bridgeFiltering.py` is `bridge.py` plus the filter
  hook, a change to the bridging logic has to be made in both files.
- **The insert goes through a PL/pgSQL function**, not a plain `INSERT`. `SetupDatabase.sql` and the
  `callproc('InsertIntoMQTTTable', ...)` call have to stay in step.
- **`paho-mqtt` uses the callback API version 2** and the payload is sliced with
  `str(message.payload)[2:][:-1]` to strip the `bytes` repr. Both are deliberate.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.3.0 (2026-12-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.3`, `1.0.2`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
