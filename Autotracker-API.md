# Autotracker API

Magpie can communicate with an external autotracker via JSON sent over WebSockets. When autotracking is enabled, the page polls for a server at `ws://127.0.0.1:17026/` (or optionally another IP configured in the settings).

All messages include a `type` property that indicates the purpose of the message as well as a `version` property.

Once connected, Magpie will immediately send a `handshake` message.

Messages from Magpie to autotracker:
* `handshake` - Includes which autotracking features the user has enabled
* `rom` - The entire ROM the user is playing, base64 encoded

Messages from autotracker to Magpie:
* `item` - Owned inventory items
* `check` - Which checks have been checked
* `entrance` - How entrances are mapped
* `location` - Link's current coordinates and map
* `romRequest` - A request for Magpie to send a copy of the ROM
* `romAck` - Acknowledgement of receipt of a ROM
* `settings` - The settings used to generate the ROM
* `spoiler` - The ROM's JSON spoiler log
* `gfx` - The name of the active graphics pack
* `refresh` - Tells Magpie to refresh the UI, usually after sending multiple other messages back to back