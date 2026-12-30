# Pluvia

**An offline ambient sound mixer for macOS.** Layer rain over the Tokyo skyline, bring the sound of waves into a quiet bedroom, or save a forest mix for your next focus session.

![Pluvia playing Tokyo Skyline at night, with heavy rain, drifting mist and five scene thumbnails](./Tokyo-Skyline.png)

## Features

- **Five animated scenes** — Forest, Cabin, City, Coastline and Bedroom.
- **Six independent sound layers** — Mix rain, thunder, wind, waves, birds and fire. Adjust rain intensity separately from its volume.
- **Changing weather** — Set the mist level, choose Day, Dusk or Night, or let the lighting follow your local clock.
- **Local presets** — Save a scene with its weather, lighting and audio levels.
- **Focus and sleep timers** — End a focus session with a chime or fade out over the last 30 seconds of a sleep timer.
- **Menu bar playback** — Close the window and keep listening. Use the cloud icon to change scenes, adjust volume or start a timer.

All artwork and sound files are bundled with the app. No account, internet connection or API key is required.

## Getting started

Pluvia requires **macOS 14 or later**. On macOS 26 and later, the mixer uses Liquid Glass.

### Install from a disk image

If you have the Apple silicon build, open `Pluvia.dmg`, drag **Pluvia** to **Applications**, then eject the disk image. The current build is locally signed and has not been notarized by Apple.

### Build from source

1. Open `Pluvia.xcodeproj` in **Xcode 26 or later**.
2. Select the **Pluvia** scheme and **My Mac** as the destination.
3. Press **⌘R** to build and run. There are no third-party dependencies.

## Controls

| Action | Shortcut or control |
| --- | --- |
| Play or pause | Space |
| Show or hide the mixer | ⇧⌘M |
| Mute or restore a layer | Click its name or icon |
| Adjust rain, lighting or mist | Click the controls below the scene title |
| Enter immersive view | Click the diagonal arrows |
| Leave immersive view | Esc |

To recreate the screenshot, select **City**, choose **Heavy rain** and **Night**, then set **Mist** to **51%**. Open **Presets** to save the mix.

## How it works

Pluvia uses SwiftUI and AVFoundation. SwiftUI Canvas draws rain, mist and lightning over the scene artwork. AVAudioEngine crossfades sections of stereo recordings and varies their timing, playback speed, gain and stereo position. Thunder plays at irregular intervals.

## Tests

With Xcode selected as the active developer directory, run the checks from the project root.

```sh
bash Tests/check.sh
```

The checks render each layer and the full mix offline, check peaks and unexpected silence, load the scene artwork, and exercise preset restoration and timer behavior.


[![Buy Me a Coffee](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/marqx)
