# Protocol

## Files

All the files are in `<YourProject>/Saved/AnimationBridge/`.

| File | Written by | Content |
|---|---|---|
| `animation_request.json` | you | the command to run |
| `animation_ack.json` | plugin | the request was seen |
| `animation_response.json` | plugin | the result |
| `permissions.json` | plugin, then you | what is allowed |

## Exchange

1. Write the request to a temporary file in the same folder, then rename it `animation_request.json`: it is never read half written.
2. The plugin reads it within 1.5 seconds and writes `animation_ack.json`.
3. The command runs in the editor, on the game thread.
4. The plugin writes `animation_response.json` and deletes the request.
5. Read the answer whose `id` is yours: an older answer can still be there.

Send one request at a time.

## Request

```json
{"id": "1", "command": "add_notify", "args": {"path": "/Game/Anims/Walk", "time": 0.4, "notify_class_name": "AnimNotify_PlaySound"}}
```

| Field | Meaning |
|---|---|
| `id` | any text; copied into the answer |
| `command` | name of the command, see the [API reference](Commands.md) |
| `args` | arguments; `{}` when there are none |

## Answer

```json
{"id": "1", "status": "ok", "message": "...", "data": {}}
```

| `status` | Meaning |
|---|---|
| `ok` | done; `data` holds the result, when there is one |
| `error` | failed; `message` says why |

An unknown command answers `error`.

## Permissions

`Saved/AnimationBridge/permissions.json` is created at the first start, with everything allowed:

```json
{"allow_destructive": true, "allow_save": true}
```

| Setting | When it is `false`, refuses |
|---|---|
| `allow_destructive` | `delete_animation`, `rename_animation`, `remove_notify`, `remove_curve` |
| `allow_save` | `save`, `set_bone_track`, `set_bone_tracks` |

The file is read when the editor starts. A refused command answers `status: "error"`.
