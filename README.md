<p align="center"><img src="logo.png" alt="Rovanta logo" width="128"></p>

# Rovanta

Rovanta is a Roblox-style game studio that runs on your Android phone. Build a world, write scripts, press Play to test it, and publish it to Roblox, all without a computer.

> Rovanta is an independent project. It is not made, endorsed or supported by Roblox Corporation.

## Screenshots

<p align="center">
<img src="home.png" alt="Rovanta home screen" width="300">
<img src="editor.png" alt="Rovanta editor" width="600">
</p>

<p align="center"><em>The Rovanta home screen, and the editor interface with an illustrative 3D scene.</em></p>

## What you can do

### Start a project
- Begin with a Baseplate, Classic Baseplate or Flat Terrain template.
- Upload a Roblox file, or connect your Roblox account to see your own experiences.

### Build
- Add and edit parts, models, meshes, lights, decals and textures.
- Organize your game in the Explorer and change objects in the Properties panel.
- Select multiple objects, group parts into models, and use materials such as wood, metal, glass and neon.
- Design on-screen interfaces with frames, labels, buttons and layouts.
- Browse the Toolbox for models and run plugins.
- Create character animations with keyframes.

### Script
- Write Lua scripts in the built-in editor. Some Luau syntax is converted automatically.
- Use familiar features such as remotes, UserInputService, DataStoreService, leaderstats, ClickDetectors and ProximityPrompts. Support is not identical to Roblox.
- Tap an error to jump to the line that caused it.
- Ask the AI assistant for help with scripts, using your own free Google Gemini API key.

### Playtest
- Walk, jump, climb, swim and sit, with Roblox-style touch controls and camera.
- Shift lock and first person view.
- Physics, tools, sounds that match materials, and leaderboards.
- Load your own Roblox avatar.

### Graphics
- Material shading, sky reflections, bloom, sun rays and beveled edges.
- Adjustable quality settings for slower phones.

### Make it yours
- Dark, light or system theme.
- Mobile or PC interface layout.
- Custom home screen: colors, gradients, your own picture, and row, grid or list layouts.

### Publish
- Publish to Roblox from your phone.
- Team Create settings for published experiences.
- Update popup that tells you when a new version of Rovanta is out.

## Install

1. Open the **Releases** page of this repository.
2. Download the newest `.apk` file.
3. Open it on your phone. Android may ask you to allow installs from your browser.

Requires Android 10 or newer. Some online features need an internet connection and a Roblox account.

## Before you publish a game

Rovanta does not support everything Roblox Studio does. Publishing over an existing experience can **delete** things Rovanta could not load. Keep a backup, or publish to a new experience first.

## Signing in

You sign in on Roblox's own login page inside the app. Rovanta then uses that session to load your games and publish for you. Only install Rovanta from this repository.

## Build from source

Open the project in Android Studio, let Gradle sync, then build the APK from the **Build** menu.

## Credits and license

Roblox model import is based on methods from [Rustudio](https://github.com/rustudio-org/rustudio) (GPL-3.0). Code in this project that carries that notice is distributed under GPL-3.0.
