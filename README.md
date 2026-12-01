# EditSync for Premiere Pro (Stream Deck plugin)

Edit and color grade in Premiere Pro from your Stream Deck. Dials show and change Premiere's real values: Color Mode and Lumetri settings, the playhead with a live timecode, track volumes in the Audio Track Mixer. Keys play, cut, trim, mark, zoom and run any Premiere command, with no keyboard shortcuts to set up.

![EditSync for Premiere Pro](images/00-cover.png)

Made for the Stream Deck + dials and touch strip. Every action also works on keys, and ready-made layouts are included for Stream Deck, Stream Deck Mini, Stream Deck XL and Stream Deck +.

![Live values](images/01-live-values.png)

## Keys that follow your workspace
**Workspace Controls** do a different job in each Premiere workspace. In Editing a dial moves the playhead. In Color it changes Exposure. In Audio it becomes the A1 fader. In Effects it jumps between keyframes. Your Stream Deck stays on one page, so Stream Deck's own profile switching keeps working: your Premiere profile comes up when Premiere is in front, and your own profile comes back when you leave it.

When Premiere starts, the controls start on their Edit job. They only change when you pick another workspace or switch to Color mode.

Prefer separate pages? Choose **Switch pages** in the settings: picking a workspace in Premiere then shows the matching page (Edit, Color, Mixer or Effects) of the ready-made layout.

![Workspace Controls](images/03-workspace.png)

## Actions
| Action | What it does |
|---|---|
| **Color Grade** | One Color Mode setting (Premiere 2027): Exposure, Contrast, Temperature, Balance, Saturation, Shifts, Texture, Sharpness. Press and turn for its partner (Exposure / Black Level, Temperature / Tint, Contrast / Pivot, Balance X / Y), press to reset |
| **Color Zone** | The luminance zone the Color Mode controls work in: Global, Shadows, Highlights and the finer zones |
| **Pair Shift** | Switches every Color Grade dial and key to its partner setting. Tap to toggle, hold for a moment's use |
| **Clip Dial** | One setting of the selected clip: Lumetri Color (Basic, Creative such as Faded Film and Sharpen, HSL Secondary, Vignette, HDR), Opacity, Scale, Rotation or audio Volume. Press and turn for fine steps, press to reset |
| **Keyframes** | Jumps between the keyframes of the selected clip (every effect) and adds or removes a keyframe at the playhead on a setting |
| **Playhead** | Live timecode. Turn to move frame by frame, press to switch between frames and seconds |
| **Play / Pause** | Starts and stops playback and shows whether Premiere is playing |
| **Cut** | Cuts the clips under the playhead on every unlocked track |
| **Ripple Trim** | Trims from the clip start to the playhead, or from the playhead to the clip end, and closes the gap |
| **Marker** | Adds a marker at the playhead, or jumps to the previous or next marker |
| **Track Mute** | Mutes or unmutes a track (V1, A1…) and shows whether it is muted or locked |
| **Track Mixer** | A track in the Audio Track Mixer: volume fader, mute and solo, with Premiere's real values |
| **Premiere Command** | Any of Premiere's commands: zoom, undo, mark in and out, lift, extract, tools, workspaces and more |
| **Workspace Control** | A different job in each workspace (Edit, Color, Mixer, Effects) |
| **Status** | Shows whether Premiere is running and connected, and what to do if it is not |

![Color Mode](images/02-color-mode.png)
![Lumetri Color](images/11-lumetri.png)
![Cut](images/04-cut.png)
![Ripple Trim](images/05-ripple-trim.png)
![Playhead](images/10-playhead.png)
![Track Mixer](images/06-mixer.png)
![Keyframes](images/07-keyframes.png)
![Premiere commands](images/08-commands.png)

## Live values
- Dials show the value Premiere really has, read back after every change
- Fast turns are smooth: the plugin writes only the latest value
- Lumetri is added to the clip on the first turn if it does not have it yet
- Changes on a clip with keyframes go to a keyframe at the playhead
- The keys and dials animate at 30 frames per second, with a short light effect when pressed

![Stream Deck +](images/12-desk.png)
![Ready-made layouts](images/09-layouts.png)

## Setup
1. Install the plugin. The first time Premiere Pro runs, the plugin installs its small panel through Adobe's own installer.
2. In Premiere Pro, open **Window → UXP Plugins → Stream Deck Bridge** once.
3. For Color Mode, commands and the mixer: press **Install** in an action's settings (Windows asks for permission once), then in Premiere choose **Edit → Preferences → Control Surface → Add → "Stream Deck Bridge (NiQzen)"**.
4. Optional: press **Open ready-made layout** in an action's settings to add the layout for your Stream Deck.

![Setup](images/13-setup.png)

## Requirements
- Windows 10 / 11, Stream Deck 6.9 or later
- Adobe Premiere Pro 2027 (version 27)
- Stream Deck + for the dials and touch strip; other models work with keys

Everything stays on your computer: the plugin talks to Premiere only on this PC (localhost). No account, no internet connection.

## Release notes

### 1.0.0
- First release: Color Grade, Color Zone and Pair Shift for Color Mode; Clip Dial for Lumetri Color (Basic, Creative, HSL Secondary, Vignette, HDR), Opacity, Scale, Rotation and Volume; Keyframes; Playhead with a live timecode; Play / Pause; Cut; Ripple Trim; Marker; Track Mute; Track Mixer; any Premiere command without keyboard shortcuts; Workspace Controls that change their job with Premiere's workspace (the default) or pages that follow the workspace; ready-made layouts for Stream Deck, Mini, XL and + with Edit, Color, Mixer and Effects pages.

## Support
Open an issue on this page.

## License
Copyright © 2026 NiQzen. All rights reserved. Use of the plugin is governed by the end user license agreement in [LICENSE](LICENSE).

Adobe and Premiere Pro are trademarks of Adobe. Windows is a trademark of Microsoft Corporation. Stream Deck and Elgato are trademarks of Corsair Memory, Inc. This plugin is not affiliated with, sponsored or endorsed by Adobe, Microsoft, Corsair or Elgato.
