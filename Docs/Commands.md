# API reference

21 commands. Each request has the same form (see [Protocol](Protocol.md)); only `command` and `args` change.

In the tables, **required** arguments come first. When an argument is optional, its default value is given if it has one.

| Family | Commands |
|---|---|
| [Sequences](#sequences) | [`list_animations`](#list_animations), [`get_animation`](#get_animation), [`rename_animation`](#rename_animation), [`duplicate_animation`](#duplicate_animation), [`delete_animation`](#delete_animation), [`save`](#save), [`compile`](#compile) |
| [Notifies](#notifies) | [`add_notify`](#add_notify), [`list_notifies`](#list_notifies), [`remove_notify`](#remove_notify) |
| [Curves](#curves) | [`add_curve`](#add_curve), [`set_curve_key`](#set_curve_key), [`list_curves`](#list_curves), [`remove_curve`](#remove_curve) |
| [Bones](#bones) | [`list_bones`](#list_bones), [`get_bone_track`](#get_bone_track), [`set_bone_track`](#set_bone_track), [`get_bone_tracks`](#get_bone_tracks), [`set_bone_tracks`](#set_bone_tracks) |
| [Length](#length) | [`set_play_length`](#set_play_length) |
| [Plugin](#plugin) | [`get_version`](#get_version) |

## Good to know

- An edit changes the asset in memory. Call `save` to write it to the disk.
- Work on a copy (`duplicate_animation`) before you rewrite the bones of an animation.
- A bone key is `{px, py, pz, qx, qy, qz, qw, sx, sy, sz}`: position, rotation (quaternion) and scale, relative to the parent bone. Writing needs exactly one key per key of the animation (`num_keys`). A field left out is 0, or 1 for `qw` and the scale.

## Sequences

### `list_animations`

Lists the sequences of a folder, or of the whole project.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `folder` | string |  | Content folder to search, with its subfolders |

```json
{"id": "1", "command": "list_animations", "args": {}}
```

Answer, in `data`: `animations`, `count`. Inside them: `name`, `path`.

### `get_animation`

Length, frame rate, skeleton, tracks, number of notifies and curves.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |

```json
{"id": "1", "command": "get_animation", "args": {"path": "/Game/Anims/Walk"}}
```

Answer, in `data`: `path`, `name`, `skeleton`, `num_frames`, `sequence_length`, `frame_rate`, `frame_rate_numerator`, `frame_rate_denominator`, `bone_track_names`, `num_bone_tracks`, `notify_track_names`, `num_notifies`, `num_curves`.

### `rename_animation`

Renames the asset.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |
| `new_name` | string | **required** | New asset name |

```json
{"id": "1", "command": "rename_animation", "args": {"path": "/Game/Anims/Walk", "new_name": "Walk_Slow"}}
```

Answer, in `data`: `new_path`.

### `duplicate_animation`

Copies the asset.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |
| `new_path` | string | **required** | Full path of the copy |

```json
{"id": "1", "command": "duplicate_animation", "args": {"path": "/Game/Anims/Walk", "new_path": "/Game/Anims/Walk_Copy"}}
```

Answer, in `data`: `path`.

### `delete_animation`

Deletes the asset. Refused while it is open in an editor.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |

```json
{"id": "1", "command": "delete_animation", "args": {"path": "/Game/Anims/Walk"}}
```

Answer, in `data`: `path`.

### `save`

Writes the asset to the disk.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |

```json
{"id": "1", "command": "save", "args": {"path": "/Game/Anims/Walk"}}
```

Answer, in `data`: `path`.

### `compile`

Rebuilds the compressed data of the sequence.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |

```json
{"id": "1", "command": "compile", "args": {"path": "/Game/Anims/Walk"}}
```

Answer, in `data`: `path`.

## Notifies

### `add_notify`

Adds a notify. The track is created if it is missing.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |
| `track_name` | string | `Notifies` | Notify track |
| `notify_class_name` | string |  | Native class (`AnimNotify_PlaySound`) or path of a Blueprint notify |
| `time` | number | `0.0` | Time in seconds |

```json
{"id": "1", "command": "add_notify", "args": {"path": "/Game/Anims/Walk", "time": 0.4, "notify_class_name": "AnimNotify_PlaySound"}}
```

Answer, in `data`: `track`, `time`, `notify_class`, `created_object`, `notify_count`.

### `list_notifies`

Lists the notifies with their index, track, time and class.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |

```json
{"id": "1", "command": "list_notifies", "args": {"path": "/Game/Anims/Walk"}}
```

Answer, in `data`: `notifies`, `count`. Inside them: `index`, `track_index`, `track`, `time`, `duration`, `notify_name`, `class`, `is_state`.

### `remove_notify`

Removes a notify, chosen by index, by track and time (to 0.001 s), or by name.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |
| `notify_index` | number |  | Index given by `list_notifies` |
| `track_name` | string |  | With `time` |
| `time` | number | `0.0` | With `track_name` |
| `notify_name` | string |  | Name of the notify |

```json
{"id": "1", "command": "remove_notify", "args": {"path": "/Game/Anims/Walk", "notify_index": 0}}
```

Answer, in `data`: `removed`, `remaining`.

## Curves

### `add_curve`

Adds a float curve, with its keys if you give them.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |
| `curve_name` | string | **required** | Name of the curve |
| `keys` | array |  | `[{"time": 0.0, "value": 1.0}, ...]` |

```json
{"id": "1", "command": "add_curve", "args": {"path": "/Game/Anims/Walk", "curve_name": "Speed"}}
```

Answer, in `data`: `curve_name`, `keys_added`.

### `set_curve_key`

Sets a key. The curve is created if it is missing.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `time` | number | **required** | Time in seconds |
| `value` | number | **required** | Value of the key |
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |
| `curve_name` | string | **required** | Name of the curve |

```json
{"id": "1", "command": "set_curve_key", "args": {"time": 0.5, "value": 1.0, "path": "/Game/Anims/Walk", "curve_name": "Speed"}}
```

Answer, in `data`: `curve_name`, `time`, `value`.

### `list_curves`

Lists the float, vector and transform curves.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |

```json
{"id": "1", "command": "list_curves", "args": {"path": "/Game/Anims/Walk"}}
```

Answer, in `data`: `float_curves`, `vector_curves`, `transform_curves`, `count`. Inside them: `name`, `type`, `num_keys`.

### `remove_curve`

Removes a float curve.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |
| `curve_name` | string | **required** | Name of the curve |

```json
{"id": "1", "command": "remove_curve", "args": {"path": "/Game/Anims/Walk", "curve_name": "Speed"}}
```

Answer, in `data`: `curve_name`.

## Bones

### `list_bones`

Bone names, number of keys and length.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |

```json
{"id": "1", "command": "list_bones", "args": {"path": "/Game/Anims/Walk"}}
```

Answer, in `data`: `bones`, `num_bones`, `num_keys`, `play_length`.

### `get_bone_track`

Keys of one bone.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |
| `bone` | string | **required** | Bone name |

```json
{"id": "1", "command": "get_bone_track", "args": {"path": "/Game/Anims/Walk", "bone": "spine_01"}}
```

Answer, in `data`: `bone`, `num_keys`, `keys`. Inside them: `px`, `py`, `pz`, `qx`, `qy`, `qz`, `qw`, `sx`, `sy`, `sz`.

### `set_bone_track`

Replaces all the keys of a bone, and adds its track if there is none.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `keys` | array | **required** | One key per key of the animation |
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |
| `bone` | string | **required** | Bone name |

```json
{"id": "1", "command": "set_bone_track", "args": {"keys": [{"px": 0, "py": 0, "pz": 0, "qx": 0, "qy": 0, "qz": 0, "qw": 1}], "path": "/Game/Anims/Walk", "bone": "spine_01"}}
```

Answer, in `data`: `bone`, `num_keys`.

### `get_bone_tracks`

Keys of several bones, or of all of them.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |
| `bones` | array |  | List of names. Without it: all the bones |

```json
{"id": "1", "command": "get_bone_tracks", "args": {"path": "/Game/Anims/Walk"}}
```

Answer, in `data`: `tracks`, `num_tracks`, `num_keys`, `play_length`. Inside them: `px`, `py`, `pz`, `qx`, `qy`, `qz`, `qw`, `sx`, `sy`, `sz`.

### `set_bone_tracks`

Replaces the keys of several bones. Everything is checked before anything is written.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `tracks` | object | **required** | `{"bone": [keys], ...}` |
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |

```json
{"id": "1", "command": "set_bone_tracks", "args": {"tracks": {"spine_01": [{"qw": 1}]}, "path": "/Game/Anims/Walk"}}
```

Answer, in `data`: `num_tracks`, `num_keys`.

## Length

### `set_play_length`

Sets the length in seconds, or trims to a range of frames.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Animation sequence, e.g. `/Game/Anims/Walk` |
| `start_frame` | number |  | With `end_frame`: first frame kept |
| `end_frame` | number |  | With `start_frame`: last frame |
| `new_length` | number | `0.0` | Length in seconds |

```json
{"id": "1", "command": "set_play_length", "args": {"path": "/Game/Anims/Walk", "new_length": 1.2}}
```

Answer, in `data`: `new_num_frames`, `new_play_length`.

## Plugin

### `get_version`

Name, version and number of commands.

No arguments.

```json
{"id": "1", "command": "get_version", "args": {}}
```

Answer, in `data`: `plugin`, `version`, `command_count`.
