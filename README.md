# Nafi Shadow Fight

A silhouette martial-arts fighting game for Android and the web, built with HTML5 Canvas and JavaScript. Every character, background, animation and sound is generated in code — no external assets, and it runs fully offline.

## Features

- Detailed articulated silhouette fighters with flowing headbands, robes and glowing weapons
- 4 playable characters, each with a unique weapon: katana, storm claws, moon staff and thunder spear
- Smooth punch, kick and weapon combos, plus block, jump, crouch, roll and magic special attacks
- Best-of-3 rounds with a 60-second timer, health and energy bars, combo counter and damage numbers
- Enemy AI with 4 difficulty levels: Easy, Normal, Hard and Shadow Master
- Sunset dojo arena with parallax mountains, pagoda, torii gate, lanterns and falling petals
- Procedural epic background music and fight sound effects with a music toggle
- Slow-motion K.O., particles, camera shake and win poses
- Touch controls, landscape fullscreen, no internet required

## Controls

| Action | Control |
| --- | --- |
| Move | Left / Right buttons |
| Jump | Jump button |
| Crouch | Crouch button |
| Roll | Roll button |
| Punch | Punch button |
| Kick | Kick button |
| Weapon attack | Weapon button |
| Block | Block button |
| Magic special | Magic button (uses energy) |

On a keyboard: arrow keys or A/D to move, W to jump, S to crouch, and J/K/L/U/I/O for attacks, block and magic.

## Play in the browser

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Build the Android APK

Requirements: JDK 17, Android SDK build-tools 34.0.0 and platform android-34.

```bash
export JAVA_HOME=/path/to/jdk
export ANDROID_SDK=/path/to/android-sdk
export KEYSTORE=/path/to/your.keystore
export KEYSTORE_PASS=your-keystore-password
./build.sh
```

This produces `NafiShadowFight.apk` in the project root. Add launcher icon PNGs under `app/res/mipmap-*/` before building if you want a custom icon.

## Project structure

```text
index.html          Complete game (website version)
app/assets/         Game packaged inside the Android app
app/src/            Android WebView activity (Java)
app/AndroidManifest.xml
build.sh            APK build script
```

## Download

Build the APK with the steps above, or open `index.html` to play instantly in the browser.

## Developer

Developed by **Rafiul Qador Nafi**.
