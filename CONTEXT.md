# Audion

Audion presents music libraries and playback controls. These terms describe PC remote control and the proposed independent Android local music experience.

## Language

**Music source**:
The owner of the music library and playback state currently presented to the user: the Android device or a paired PC.
_Avoid_: Output, audio backend

**Local mode**:
The Android view of music from a user-selected device folder, with playback on the Android device and its own queue.
_Avoid_: Offline remote mode, desktop mode

**Remote mode**:
The Android view of a paired PC's library and playback, with commands executed by that PC.
_Avoid_: Streaming mode, local fallback

**Music folder**:
A directory selected by the user as the root of the local music library, including its accessible subdirectories.

**Queue**:
An ordered collection of playback entries owned by one music source. Local and remote queues are independent.

**Output**:
The audio destination used by a music source: the Android device for local music, or a PC or PC-controlled streamer for remote music.
_Avoid_: Music source, mode
