<h1><img src="storykeeper-logo.png" width="64" height="64" align="absmiddle" alt=""> Tyrian Storykeeper</h1>

Tyrian Storykeeper is a Guild Wars 2 addon for GM-led roleplay. A GM can leave a journal on a tavern table, place an NPC by the door, and decide when each appears. Players in the session can open the journal in the world, inspect a clue, or click the NPC to read their bio. Edits the GM makes during play show up for the group.

![A wooden Danger sign outside a doorway in Divinity's Reach, with its lettering open in the marker editor](screenshots/marker-sign.jpg)

## Installation

1. [Download TyrianStorykeeper.dll](https://github.com/rauven/GW2-TyrianStorykeeper/releases/latest/download/TyrianStorykeeper.dll) and put it in your `Guild Wars 2/addons/` folder.
2. Load **Tyrian Storykeeper** in Nexus. Click the book and quill in Quick Access or press **Ctrl+Shift+H** to open it.

Nexus handles future updates. You can also find each version on the [releases page](https://github.com/rauven/GW2-TyrianStorykeeper/releases).

## Join a story

Open **Session** and paste the GM's invitation link. Joining shares your active character's bio and portrait with the group. You can edit your bio during the session and share the changes by choosing **Save bio**.

If the story conflicts with a copy you already have, you can accept the GM's version or leave before the addon applies it. Once you've joined, the GM's changes arrive automatically.

## Recommended addons for Storykeeper

Each player can choose which of these optional features to use.

- **Good Render** lets walls, terrain, and characters hide story markers and NPC icons.
- **Events: Chat** lets you accept story invitations from party chat and record roleplay conversations.
- **RealTime API** fills in the Account field in your current character's bio.

## Host a session

Only the GM needs **cloudflared**. It connects your players to the session so they can see NPCs and markers as you place, edit, or reveal them.

1. [Download cloudflared for Windows (64-bit) from Cloudflare](https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-windows-amd64.exe).
2. Rename it to `cloudflared.exe` and put it in `Guild Wars 2/addons/TyrianStorykeeper/`. Create the folder if needed.
3. Open **Stories**, create or select a saved story, then choose **Start GM session**. Share the invitation link with your players.

Players keep a copy of the story when they leave. That copy includes hidden cast members and markers, so keep anything you want to stay private in **GM notes**.

## Inside a session

To place a prop, open **Markers → Marker details → Appearance → 3D object**. Choose a preset, then drag the arrows to move it or use the rotation rings to turn it. Ground signs and wall signs have a **Text on sign** section for lettering. Everyone in the session needs version 0.17.27 or later to see the full set of props.

The screenshots follow *The Missing Gear* from the GM's story editor to the forgotten journal the players find in the tavern.

<details>
<summary>Prepare the story and manage the session</summary>

| Story library | Choose the cast and markers |
| --- | --- |
| ![Saved stories in the GM's library](screenshots/05-story-library.png) | ![The story editor with cast members and world markers selected](screenshots/02-story-editor.png) |
| **GM view during play** | **Session controls** |
| ![GM controls for editing and hiding individual cast members and markers](screenshots/01-story-gm-view.png) | ![Session page with controls to copy the invitation and end the GM session](screenshots/15-session-hosting.png) |

</details>

<details>
<summary>Place a marker and reveal a clue</summary>

| Marker collection | Marker editor |
| --- | --- |
| ![The GM's saved world markers](screenshots/04-marker-collection.png) | ![Editing a marker's appearance, description, and position](screenshots/03-marker-editor.png) |
| **Finding the forgotten journal** | **Reading its clue** |
| ![The Forgotten journal card open beside the table](screenshots/09-marker-card-journal.png) | ![The clue revealed after inspecting the forgotten journal](screenshots/10-marker-clue-journal.png) |

![A second marker opens a notice pinned to a pillar](screenshots/11-marker-card-notice.png)

</details>

<details>
<summary>Read character bios and view portraits</summary>

A bio can include details another character would notice from across the room or only up close. Click the portrait to see it full size. You can also copy a formatted bio for Discord.

| Character sheet | Expanded portrait |
| --- | --- |
| ![Character bio with a body map and perceptible details](screenshots/06-character-sheet.png) | ![The character's portrait open at full size](screenshots/07-character-portrait.png) |

![Reading an NPC's bio after clicking their placement in the tavern](screenshots/12-npc-bio-from-world.png)

</details>

<details>
<summary>Keep a journal and save conversations</summary>

Save a discovery to your journal and link it to a story or character. With the optional [Events: Chat](https://raidcore.gg/gw2/addons/events-chat) addon, you can record a scene from the channels you choose. It also lets you accept a story invitation from party chat.

| Journal entry | Chat recording |
| --- | --- |
| ![A journal entry with characters and a story linked to it](screenshots/13-journal-entry.png) | ![The Chats page during a recording, with live dialogue and channel selection](screenshots/14-chat-recording.png) |

</details>

## Contact

Built by Rauven. For help, whisper or mail **Rauven.3847** in game.
