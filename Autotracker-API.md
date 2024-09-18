Magpie can communicate with an external autotracker via JSON sent over WebSockets. When autotracking is enabled, the page polls for a server at `ws://127.0.0.1:17026/` (or optionally another IP configured in the settings).

All messages include a `type` property that indicates the purpose of the message.

All commands are optional, pick and choose what you want to support.

Once connected, Magpie will immediately send a `handshake` message.

Messages from Magpie to autotracker:
* [[handshake|handshake command]] - Includes which autotracking features the user has enabled and protocol version
* [[sendFull|sendFull command]] - Requests that the autotracker resend everything
* [[rom|rom command]] - The entire ROM the user is playing, base64 encoded

Messages from autotracker to Magpie:
* [[handshAck|handshAck command]] - Acknowledgement of the handshake command
* [[item|item command]] - Owned inventory items
* [[check|check command]] - Which checks have been checked
* [[entrance|entrance command]] - How entrances are mapped
* [[location|location command]] - Link's current coordinates and map
* [[romRequest|romRequest command]] - A request for Magpie to send a copy of the ROM
* [[romAck|romAck command]] - Acknowledgement of receipt of a ROM
* [[settings|settings command]] - The settings used to generate the ROM
* [[spoiler|spoiler command]] - The ROM's JSON spoiler log
* [[gfx|gfx command]] - The name of the active graphics pack
* [[refresh|refresh command]] - Tells Magpie to refresh the UI, usually after sending multiple other messages back to back
* [[alert|alert command]] - Sends Magpie a message to show to the user
* [[slot_data|slot_data command]] - Sends Magpie the contents of Archipelago's slot_data, unprocessed

Current protocol version: `1.31`

### Changes in `1.31`
* Added the `alert` command from the autotracker

### Changes in `1.3`
* ER now includes `:inside` versions of all entrances
* Added a `name` parameter to the `handshAck` command

### Changes in `1.2`
* Added the `flags` parameter to the `handshake` command

### Changes in `1.11`
* Added the `drawFine` parameter to the `location` command

### Changes in `1.1`
* Added the `handshAck` command
* Added the `sendFull` command
* Only the `handshake` and `handshAck` commands include the protocol version now