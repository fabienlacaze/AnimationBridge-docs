# Animation Bridge

**Read and edit animation sequences from a script or an AI assistant, down to the keys of each bone.**

```mermaid
flowchart LR
    A[Script or AI assistant] -- "request (JSON file)" --> B[AnimationBridge in the Unreal Editor]
    B --> C[Animation sequences]
    B -- "answer (JSON file)" --> A
```

## What it does

- List, duplicate, rename, save and delete animation sequences
- Add, list and remove notifies, your own Blueprint notifies included
- Add, list and remove float curves, and set their keys
- Read and write the keys of one bone or of the whole skeleton
- Change the play length

## What you can ask your AI assistant

- *"Add a footstep notify at 0.3 and 0.8 seconds to every walk animation."*
- *"Which animations of /Game/Hero have no notify?"*
- *"Copy Run to Run_Short and trim it to 20 frames."*

The plugin does not include an assistant. It works with any tool that can read and write files on your computer, and with your own scripts.

## Example

```python
send("add_notify", path="/Game/Anims/Walk", time=0.4, notify_class_name="AnimNotify_PlaySound")
print(send("list_notifies", path="/Game/Anims/Walk"))
send("save", path="/Game/Anims/Walk")
```

`send` is a function of 25 lines, given in [Getting started](Docs/Getting-Started.md).

## Documentation

| Page | Content |
|---|---|
| [Getting started](Docs/Getting-Started.md) | install, first request, Python client, use with an AI assistant |
| [API reference](Docs/Commands.md) | the 21 commands, with their arguments, answers and an example |
| [How it works](Docs/How-It-Works.md) | diagrams: parts, exchange, errors |
| [Protocol](Docs/Protocol.md) | files, request and answer formats, permissions |
| [Troubleshooting](Docs/Troubleshooting.md) | common problems and questions |

## Requirements

Unreal Engine 5.7, Windows 64-bit. Editor only: nothing is added to a packaged game. No network port is opened. Works without any other plugin.

## Support

Questions and problems: [open an issue](https://github.com/fabienlacaze/AnimationBridge-docs/issues).

This repository holds the documentation only. The plugin itself is distributed on Fab, under the Fab Standard License (release in preparation).
