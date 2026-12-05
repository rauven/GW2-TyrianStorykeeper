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

- **Good Render** lets walls, terrain, and characters hide story markers and NPC icons. It also draws markers behind game menus.
- **Events: Chat** lets you accept story invitations from party chat and record roleplay conversations.
- **RealTime API** gives markers more precise camera positioning and fills in the Account field in your current character's bio.

<details>
<summary>See the same marker with Good Render on and off</summary>

Look at the bull's legs. With Good Render enabled, the leaves cover them. With it turned off, the whole bull is drawn over the plants and the player.

| Good Render on | Good Render off |
| --- | --- |
| ![Leaves and the player obscure part of the bull marker](screenshots/markers/good-render-enabled.png) | ![The bull marker appears in front of the leaves and overlaps the player](screenshots/markers/good-render-disabled.png) |

</details>

## Host a session

Only the GM needs **cloudflared**. It connects your players to the session so they can see NPCs and markers as you place, edit, or reveal them.

1. [Download cloudflared for Windows (64-bit) from Cloudflare](https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-windows-amd64.exe).
2. Rename it to `cloudflared.exe` and put it in `Guild Wars 2/addons/TyrianStorykeeper/`. Create the folder if needed.
3. Open **Stories**, create or select a saved story, then choose **Start GM session**. Share the invitation link with your players.

Players keep a copy of the story when they leave. That copy includes hidden cast members and markers, so keep anything you want to stay private in **GM notes**.

## 2D and 3D markers

A 2D marker can turn to face the camera or stay fixed to a wall. Use a stock icon or import your own PNG or JPEG. For a solid prop, open **Markers → Marker details → Appearance → 3D object** and pick a model. Everyone in the session needs 0.17.27 or later for the full set.

| A warning for Kuunavang's visitors | A pet rock with a proper name |
| --- | --- |
| ![A wooden “Do not feed the animals” sign in front of Kuunavang](screenshots/markers/3d-kuunavang-sign.png) | ![The Pet Rock marker card introduces Reginald Archibald Pemberton III](screenshots/markers/3d-pet-rock.png) |

<details>
<summary>2D markers · Face the camera, set an angle, or use your own image</summary>

Leave **Face camera** checked for a symbol players can read from any direction. Turn it off to rotate the image into place.

| Facing the camera | Fixed at an angle |
| --- | --- |
| ![A compass rose faces the viewer beside the marker editor](screenshots/markers/2d-face-camera.png) | ![Rotation rings around the same compass rose in fixed mode](screenshots/markers/2d-fixed-angle.png) |

![A custom ghost image placed on the steps, with its image selected in the editor](screenshots/markers/2d-custom-image.png)

</details>

<details>
<summary>3D props · Choose a model, move it, and turn it</summary>

Drag a colored arrow to move along one axis, or drag the hand to move freely. Adjust **Size** to fit the scene. Under **Position**, choose **Rotate** and drag a ring to turn the prop.

![The 3D preset picker lists a chest, shack, crate, table, bedroll, ground sign, wall sign, rock, door, window, and mannequin](screenshots/markers/3d-preset-picker.png)

| Moving and sizing a crate | Rotating a prop |
| --- | --- |
| ![A crate beside the player with its placement arrows visible](screenshots/markers/3d-crate-placement.png) | ![Red, green, and blue rotation rings around a selected prop](screenshots/markers/3d-rotation.png) |

</details>

<details>
<summary>Ground and wall signs · Write on the board</summary>

Open **Text on sign** to choose a font, color, and alignment. Press Enter for a new line. **Center on sign** centers the whole message on the board.

| Lettering in the editor | The sign in the scene |
| --- | --- |
| ![Green script on a wooden sign beside its font and position controls](screenshots/markers/3d-sign-lettering.png) | ![A wooden sign hangs in front of a glowing green NPC](screenshots/markers/3d-claim-sign.png) |

</details>

## Inside a session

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

Built by Rauven. For help, message **rubfer1988** on Discord.
