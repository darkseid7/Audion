# Android local music and source selector

Date: 2026-10-08. Status: conversational design approved; written specification awaiting user review. This document describes proposed behavior, not an implemented feature.

## Purpose and confirmed requirements

Add independent local music playback to the Android APK alongside existing LAN remote control. Reuse Audion's current presentation and responsive phone/tablet layouts. The user confirmed:

- A Local / Remote selector switches between the two music sources in one UI.
- The user selects a music folder rather than granting discovery of all device music.
- Local playback continues with the screen off and when another application is foregrounded.
- Each source retains its own library and queue. Selecting a source does not automatically start or pause either player.

The local source works without a PC connection. Remote mode retains its existing PC authority, pairing, LAN transport and PC/Squeeze output behavior. A lost PC connection never selects local music automatically.

Terminology follows [CONTEXT.md](../../../CONTEXT.md): a music source owns library and playback state; an output is the destination for its audio.

## Relationship to the controller design

The [2026-10-02 controller specification](2026-10-02-android-desktop-controller-design.md) restricted the entire Android application to remote control. This specification deliberately extends that product scope with an independent local source. Its prohibitions on Android scanning, local queues and audio execution now apply to the remote source, not to the entire APK.

All remote invariants remain: the PC owns remote library and playback, Android never treats PC paths as local files, disconnected commands are not queued for later replay, and remote sessions do not import or mutate local music. The existing controller wire protocol does not gain local playback commands or an Android output.

## Verified implementation baseline

Inspected repository revision: `a8d972e`.

- [Android bootstrap](../../../src-tauri/src/controller/bootstrap.rs) currently registers controller commands only; it does not initialize desktop audio or the desktop library.
- [Frontend bootstrap](../../../src/lib/application/bootstrap.ts) treats `ApplicationMode` as a build-defined immutable role and installs one [ApplicationPort](../../../src/lib/application/port.ts).
- [view-actions.ts](../../../src/lib/application/view-actions.ts), [ControllerShell](../../../src/lib/components/ControllerShell.svelte), [ControllerBrowse](../../../src/lib/components/ControllerBrowse.svelte) and [ControllerTransport](../../../src/lib/components/ControllerTransport.svelte) currently depend on `controllerState`, PC grants and PC-oriented feedback. Substituting only the port would leave local playback dependent on PC readiness.
- Existing album, track, player and queue views branch on `ApplicationMode`. These branches must distinguish Android presentation from the selected source without enabling desktop executors.
- Shared presentation modules already cover application layout, navigation, album browsing, entity details, track rows and player metadata.
- The legacy [MediaNotificationService](../../../src-tauri/gen/android/app/src/main/java/com/audion/app/MediaNotificationService.kt) forwards controls to WebView JavaScript. It does not own native audio, and the current Android manifest does not declare it. It cannot provide the required local playback lifecycle as it stands.
- Android already depends on DocumentFile and Kotlin coroutines. Media3 dependencies and a playback service are new work.

## User experience

A two-choice Local / Remote selector stays visible in the Android application header at both compact and expanded widths, including when the PC is disconnected. Its active state is explicit and accessible to keyboard and screen-reader users. Labels and other artifact copy use English defaults and the existing localization mechanism.

Local mode identifies the device music source; remote mode identifies the paired PC and its connection state. The player and queue always represent the selected source. Local mode exposes folder selection and refresh; remote mode exposes existing connection and output settings. The local player does not offer PC or Squeeze destinations.

With no local folder configured, show an empty library with a Select Music Folder action. After scanning, reuse album, artist, song, search, detail, player and queue layouts. Missing artwork uses the existing placeholder; missing title falls back to the filename. Missing optional metadata is displayed as unknown, not invented.

Maintain separate in-session navigation, search, scroll position and library filters for each source. On switching, close source-specific queue, player and output overlays before restoring the destination source's view. Global appearance and accessibility preferences remain shared.

Persist the selected source as a presentation preference. Existing installations default to Remote when this preference is absent. Restoring a source does not start playback. Losing remote connectivity leaves the selector usable and remote mutations disabled.

Both players may remain active independently: browsing Remote while local music plays does not stop local playback, and browsing Local does not stop the PC. Android notification and headset controls continue to address the local player even when the visible source is Remote. The visible app controls address only the selected source. Do not add a background Android media session for remote playback.

## Architecture and ownership

Separate platform role from music-source selection. Keep native role/build checks authoritative; never select `desktop` to enable local Android playback and never bootstrap the desktop runtime on Android. The source selector is orthogonal to `ApplicationMode` and cannot change native privileges.

Use the existing application interface as the seam for reusable browsing and transport actions. Introduce a local Android adapter and a source-selection module that presents the active adapter and active source state together. Source ownership is explicit in every view scope and command context. Do not insert local state into `controllerState` or fabricate pairing grants to satisfy controller-only checks.

| State or behavior | Owner |
| --- | --- |
| Remote library, queue, playback, output, permissions and revisions | Existing paired PC/controller session |
| Selected folder, document identities, local metadata and scan revision | Native Android local library module |
| Local playback, queue order, shuffle, repeat, position and volume | Native Android local playback module |
| Active source, source-specific navigation and transient feedback | Android presentation/source-selection module |
| Theme and accessibility preferences | Existing presentation preferences |

The local native implementation encapsulates document access, scanning, metadata, persistence and playback behind bounded typed requests. The local adapter converts those projections into the existing display types. Keep native commands specific to local library/playback; do not expose an arbitrary invocation, filesystem path or script bridge.

Introduce a source-neutral presentation state containing source identity, readiness, display snapshot, capabilities, action availability and output label. Reuse existing track/album, playback and queue projections where their meanings agree. Local readiness derives from the native module and folder grant; remote readiness/control grants still derive from the existing controller session. The local output is identified as the Android device in presentation state, never represented as a PC. Keep remote `HostSnapshot`, `OutputRef`, `select_output` validation and their wire schemas unchanged; local mode does not expose that remote output-selection action. Local catalog and queue revisions are native-local state, not a pretend authenticated remote host.

Generalize only Android views that need both sources. Shared browsing, artwork, transport, queue and feedback consume the active source's state, capabilities and adapter. Pairing and PC connection management remain controller-specific. Keep existing desktop adapters, audio execution, integrations and Squeeze unchanged.

## Source identity and switching

Local and remote numeric entity IDs can overlap. Qualify presentation identity by source, plus local catalog identity/revision or remote host identity/epoch. Artwork caches, paginated queries, album-detail loaders, metadata loaders, navigation state and queue entries must use that identity.

Changing source is a presentation transaction:

1. Capture and save the outgoing view state; invalidate its view generation and cancel presentation requests/subscriptions.
2. Close outgoing source-specific overlays and release view-owned artwork handles.
3. Select the destination adapter and obtain its current projection. Until that projection is ready, show a loading/unavailable state and disable commands.
4. Restore navigation valid for that source and subscribe to its updates.

Every asynchronous view response checks its captured source identity and generation before publication. A late PC result cannot replace local albums or local playback. An accepted native or remote command retains its original source and owner even if selection changes while awaiting its result; never retry or route it through the newly selected adapter. Retain unresolved outcomes with their originating source rather than representing them as destination-source success.

Selecting a source must not send pause, resume, stop, queue mutation, output selection or scan commands. It may lazily initialize the local library interface, but cannot start the playback service until an explicit local playback action requires it. Switching away from Local does not dispose its audio owner. Existing remote connection resume and authorization behavior stays intact.

## Folder access and local library

Use Android's Storage Access Framework directory picker (`ACTION_OPEN_DOCUMENT_TREE`) and retain the granted read permission with `takePersistableUriPermission`. Access music through document/content URIs, not reconstructed filesystem paths. Only read the selected tree; do not request broad storage management permissions or write to the user's audio files.

The first version supports one selected root and its accessible subdirectories. The selector permits only directories allowed by Android and its document provider. Local playback is offline-capable when the selected documents are stored and accessible on the device; document providers that require a network connection cannot be promised offline access.

Persist the selected root and local catalog in private app storage. Scan recursively off the UI thread, without cycles or duplicate document entries, and support cancellation. Query tracks/albums/artists/search in bounded pages rather than transferring the entire catalog to the WebView. Publish scan progress and a catalog revision, with a stable catalog identity until the root is replaced.

Extract available title, artist, album, album artist, track/disc number, duration, year and embedded artwork. Group albums by album identity and album artist; use an explicit unknown group when tags are absent. Sort album tracks by disc, track number and a deterministic filename/document tie-breaker. Cache artwork in private app storage with bounded loading; avoid large artwork or audio payloads in Tauri responses.

Provider document identities map to stable app-owned track IDs within a catalog. Names or tags changing do not reassign unrelated track IDs. A rescan keeps surviving IDs, adds new files and marks unavailable files; it never silently retargets a queued entry to a different document. Remote IDs and files are never imported into this catalog.

Manual refresh rescans the granted tree. Support changing the selected folder as a separate explicit action: cancellation leaves the original library intact; successfully replacing the root stops and clears only local playback/queue, creates a new catalog identity and releases the old grant when no longer needed. The UI must explain this consequence before replacement. Source selection itself does not replace the folder.

If a grant is revoked, a provider disappears, or a document is deleted/moved, report the affected resource and offer reselection or refresh. Cached metadata does not grant playback access. A file-specific failure does not fail the entire scan; report skipped/unreadable files and do not claim that all files were indexed.

## Native local playback and lifecycle

Use AndroidX Media3 ExoPlayer and MediaSession in a MediaSessionService. The native module owns audio and the authoritative local queue; WebView timers, visibility and navigation never advance tracks or run audio. Shared UI sends typed actions and observes confirmed native state.

Declare the media playback foreground service and the Android permissions required for it. Notifications, lock-screen controls and headset commands use the same native playback owner. Accept only app/internal and authorized system controller requests; remote pairing credentials cannot access the local player. Follow Media3 audio focus handling and pause on becoming noisy, such as headset disconnection.

Implement play track/album/artist, pause/resume, next/previous, seek, volume, shuffle/repeat and the queue operations exposed by the supported shared UI. Resolve album/artist play and queue actions in the native catalog, not from a partial visible page. Queue entries have stable entry IDs distinct from track IDs so duplicates can be removed or reordered correctly. Publish consistent queue/playback revisions and truthful command failures.

Use document URIs with Android's content resolver/data source. Initially target ordinary device-readable MP3, FLAC, AAC/M4A, Ogg/Vorbis, Opus and WAV media supported by the selected Media3/device stack; verify representative fixtures rather than promising every container/codec combination. Unsupported or corrupt tracks produce a local error and remain distinguishable from successful playback. Do not silently jump to another track after a decode/access error; the user can choose Next.

Volume is the local player's gain, independent of remote PC volume; device system volume remains managed by Android. Seeking is available only when the actual media supports it. Missing or unknown duration disables the corresponding seek presentation instead of generating invalid values.

Screen-off, app backgrounding, activity recreation and source switching preserve actively playing local audio. On activity resume, request fresh native state before enabling gestures. Media controls do not depend on a live WebView reference.

Persist local queue identity, current entry, position and playback toggles for cold-start restoration. After process death or app restart, restore a paused/stopped session only after verifying the selected folder grant and current documents. Never auto-start music from a saved playing flag. Force stop, reboot and OS termination are not promises of uninterrupted playback.

## Capabilities and errors

Source capabilities determine action availability. Local mode initially supports the library/transport/queue workflows above. Local playlist editing, favorites/history, tag/artwork editing, file deletion, equalizer, downloads, metadata enrichment, plugins, scrobbling and cloud/Squeeze behavior are outside this first feature. Existing Remote capabilities remain unchanged. Reused controls for unsupported local features are disabled or hidden with accurate source-specific explanations; they do not execute desktop paths.

Keep local failures separate from remote connection failures. Local folder selection cancellation is an ordinary no-op; unreadable folder, revoked grant, failed scan, missing track, unsupported media and playback failure have actionable local messages. Local mode must never say it is waiting for PC confirmation. Permission and connection indicators in Remote continue to reflect actual PC state.

## Verification and acceptance

Tests cross the application/local native interfaces; do not test only the selector's visual state.

- **Source isolation:** use overlapping local and remote track/album IDs. Verify albums, artwork, metadata, queue, progress and feedback stay with their source. Exercise a delayed PC response, delayed local scan and in-flight command while switching repeatedly.
- **No unintended execution:** source switching sends no playback/queue/output commands. Lost PC connectivity does not select Local. Local queries/actions do not contact the PC or load desktop executors. Local playback remains controllable when no PC has ever been paired.
- **Shared presentation:** confirm phone/tablet, narrow/expanded widths, touch, keyboard, screen readers, source-visible player identity, navigation restoration and source-specific empty/error states.
- **Folder lifecycle:** pick/cancel/reselect a root; scan nested folders; restart with a retained grant; revoke permission; remove/move files; test malformed metadata, duplicates and large paginated libraries. An unavailable provider cannot be represented as an empty successful scan.
- **Playback and queue:** representative codec fixtures, album ordering, duplicate queue entries, next/previous, seeking, volume, shuffle/repeat, queue editing and native revisions. Verify end-of-track advancement with the WebView inactive.
- **Android lifecycle:** on actual hardware verify audible playback with screen off, another app foregrounded and activity recreation, plus notification/lock-screen/headset actions, audio focus interruptions and headset removal. Verify selector changes leave both players' playback unchanged. Test cold-start restoration without automatic audio.
- **Regression:** retain remote pairing, disconnected command rejection, metadata/artwork browsing and PC/Squeeze playback semantics. Run targeted frontend/native tests, frontend checks and Android debug build. Desktop tests cover shared modules changed by this feature.

Record device/Android version, sample formats and the exact debug APK used. Compilation and simulated interface tests alone do not certify background audio. Produce an APK for review; installation on a user device or hardware acceptance needs available device access and the applicable session authorization.

## Official references

- [Android document and directory access](https://developer.android.com/training/data-storage/shared/documents-files): tree selection, persistent grants, restricted directories and lost access.
- [Media3 background playback](https://developer.android.com/media/media3/session/background-playback): native player/session ownership, foreground service and system media controls.

## Review gate

Review this written specification before implementation planning. Conversational approval authorized drafting this document; implementation remains pending written-spec approval, a reviewed implementation plan and selection of its execution method. No product dependencies, product code, runtime state or APK are changed by this specification.
