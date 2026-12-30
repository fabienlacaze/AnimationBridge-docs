# How it works

## The parts

```mermaid
flowchart LR
    subgraph Outside[Outside Unreal]
        S[Your script]
        A[AI assistant]
    end
    subgraph Folder["Saved/AnimationBridge"]
        Q[animation_request.json]
        R[animation_response.json]
    end
    subgraph Editor[Unreal Editor]
        W[AnimationBridge]
        C["Edits notifies, curves and bone tracks"]
        O["Animation sequences"]
    end
    S --> Q
    A --> Q
    Q --> W
    W --> C --> O
    W --> R
    R --> S
    R --> A
```

The plugin is an editor module in C++. It uses the functions of the Unreal Editor itself, and adds nothing to your game.

## One request

```mermaid
sequenceDiagram
    participant Y as Script or assistant
    participant F as Saved folder
    participant P as AnimationBridge
    participant E as Unreal Editor
    Y->>F: write animation_request.json
    P->>F: sees the request (checked every 1.5 s)
    P->>F: write animation_ack.json
    P->>E: run the command
    E-->>P: result or error
    P->>F: write animation_response.json
    P->>F: delete the request
    Y->>F: read the answer with the same id
```

## What can happen

```mermaid
flowchart TD
    A[Request] --> B{Valid JSON and known command?}
    B -- no --> X[status: error]
    B -- yes --> P{Allowed in permissions.json?}
    P -- no --> X
    P -- yes --> D
    D{Arguments and asset found?}
    D -- no --> X
    D -- yes --> E[Command runs]
    E --> F{Success?}
    F -- no --> X
    F -- yes --> G[status: ok]
```

An error never changes the format of the answer: `message` always says what went wrong.

## Commands by family

```mermaid
mindmap
  root((AnimationBridge))
    Sequences
      list_animations
      get_animation
      rename_animation
      duplicate_animation
      delete_animation
      save
      compile
    Notifies
      add_notify
      list_notifies
      remove_notify
    Curves
      add_curve
      set_curve_key
      list_curves
      remove_curve
    Bones
      list_bones
      get_bone_track
      set_bone_track
      get_bone_tracks
      set_bone_tracks
    Length
      set_play_length
    Plugin
      get_version
```

## Good to know

- An edit changes the asset in memory. Call `save` to write it to the disk.
- Work on a copy (`duplicate_animation`) before you rewrite the bones of an animation.
- A bone key is `{px, py, pz, qx, qy, qz, qw, sx, sy, sz}`: position, rotation (quaternion) and scale, relative to the parent bone. Writing needs exactly one key per key of the animation (`num_keys`). A field left out is 0, or 1 for `qw` and the scale.
