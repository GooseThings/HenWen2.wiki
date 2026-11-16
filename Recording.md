# Recording

The kiosk's **Rec** button records the node's audio from your browser session. It appears only for accounts the owner has marked **Can record** in **Manager → User Management**. This flag is never implied by a role, the Owner included.

- **Dead air is trimmed** down to a set ceiling, not to zero, so natural pauses survive.
- **A spoken timestamp** is spliced in periodically.
- **Recordings stop automatically** at a maximum length.
- **Stopping saves the file.** Stopping, or closing the tab, finishes the recording and downloads it to your device.
- **A copy stays on the server**, kept within a total size cap, a per-user cap and an age limit. A background sweep deletes the oldest first.

The pipeline settings are under **Manager → Recording Settings** (Owner).

## Finding recordings

- **My Recordings** (header menu): your own recordings. Rename, download or delete them.
- **Manager → Recordings** (Admin and above): every recording.

> In 2.0, recording still captures the node's audio through the 1.x audio pipeline. Moving it onto the node's on-air mix is Phase 4 (see [[Status]]).
