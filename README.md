# Open It UP: 1st Reimplementation

An open-source reimplementation of the **Pump It Up: 1st Dance Floor** (1999) engine, made to play the game on modern platforms without the original arcade hardware.

> This repository contains no game files. You need your own copy to play.

> **Web version:** it only works from a web server. Double-clicking `piu.html` will not load the game. See [Web version](#web-version).

## About

Open It UP replicates the behavior of the original binary: game rules, timing, scoring, the life bar, screens, the service menu and game modes. The goal is to behave like the machine, not to reinterpret it. That is why the game runs at a fixed 60 frames per second, at any resolution you want.

- **Open source.** All the code in this repository is under the [MIT](LICENSE) license. Anyone can study it, fix it or port it.
- **BYOG: bring your own game.** The engine includes no images, music, charts or code from the original game. The launcher reads a backup of your own copy and extracts the files once, on your own computer. Nothing is uploaded anywhere.
- **100% AI-assisted.** This project was made entirely with the help of artificial intelligence. We aim to make the game available and preserve it, not to produce handcrafted work. Fixes are welcome.
- **Preservation.** We support the preservation and rescue of abandonware. Arcade games depend on hardware that ages and disappears, and this is an attempt to keep this one playable.

## Download and play

Download your version from the **Releases** section of this repository. None of them include game files.

| Version | File | Status |
|---|---|---|
| Windows | `.exe` | New, in testing |
| macOS (Apple Silicon) | `.zip` with the `.app` | Supported |
| Web | `.zip` (needs a web server, see [below](#web-version)) | Supported |

You will need these files from your own copy:

| File | Purpose | Required? |
|---|---|---|
| The game's CHD (any file name) | BGAs, steps, sprites and music | Yes |
| `piu10.u9` | Extra sound effects (grades, coins, menus and more) | No, but those effects will be missing |

**Windows.** Put the `.exe` in its own folder and open it. The program is not signed, so Windows may block it: choose **More info > Run anyway**.

**macOS.** Unzip the file, put the `.app` in its own folder and open it. It is not signed by Apple, so macOS will block it the first time: allow it in **System Settings > Privacy & Security > Open Anyway**.

To modify the game or compile it yourself, see [BUILDING.md](BUILDING.md).

### Web version

The web version **needs a web server**. If you double-click `piu.html`, the browser opens it as a local file and blocks the storage the game needs, so it will not load.

1. Unzip `OpenItUP-Web.zip` into its own folder.
2. Open a terminal in that folder and start a local server ([Python](https://www.python.org/downloads/) required; on Windows, use `py` if `python3` is not found):

   ```sh
   python3 -m http.server 8000 --bind 127.0.0.1
   ```

3. Open <http://localhost:8000/piu.html> in a recent browser with WebGL 2 (Chrome, Edge, Firefox or Safari). Keep the terminal open while you play; `Ctrl+C` stops the server.

Any other web server works too. To put it online, upload the contents of the `.zip` to a static host served over **HTTPS**. Never upload the game files: each visitor picks their own copy, and it is extracted in their browser.

### Updating and saved data

Download the new version and replace the program. On Windows and macOS, keep the `Data` folder next to it so you don't have to extract again. On the web, reload the page with `Cmd+Shift+R` or `Ctrl+Shift+R`.

| Version | Extracted files | Settings and controls |
|---|---|---|
| Web | That site's browsing data | That site's browsing data |
| macOS and Windows | `Data` folder, next to the game | `Data/settings.json` |

Extracted files take about 700 MB. On the web, clearing the site's data means extracting again. If macOS or Windows cannot write next to the program, they use `~/Library/Application Support/Open It UP` or `%LOCALAPPDATA%\Open It UP`.

## How to play

1. In the launcher, choose the game's CHD (any file name) and, if you have it, `piu10.u9`. You only do this once.
2. Adjust the aspect ratio, screen filter, language and display mode (and [AUTO PLAY](#auto-play) if you play without a dance pad), then press **Launch game**. Launching is like turning the machine on: it starts with no credits.
3. Insert coins. By default, 5 coins are 1 credit, and each player pays one credit.
4. Step on the **center** of your pad on the title screen.
5. On the selection screens, step on a corner to choose and on **the same corner again** to confirm. You have 20 seconds.
6. Step on each arrow as it reaches the fixed arrows at the top.

A second player can join during selection by stepping on their center panel, if there is a credit.

### Controls

These are the default keys.

| Panel | Player 1 | Player 2 |
|---|---|---|
| Up-left ↖ | `Q` | `U` |
| Up-right ↗ | `E` | `O` |
| Center ● | `S` | `K` |
| Down-left ↙ | `Z` | `M` |
| Down-right ↘ | `C` | `.` |

| Action | Key |
|---|---|
| Insert coin | `5` or `6` |
| Service menu: open and move | `F2` |
| Service menu: select | `F3` |
| Service menu: CLEAR button | `F4` |
| Back to the launcher (turns the machine off), outside the service menu | `Esc` |
| Close the game | `Cmd+Q` on macOS, `Alt+F4` on Windows |

On some Macs the `F` keys need `Fn`. Game keys do not work in the launcher.

To change them, open **Additional settings > Map controls** in the launcher. Click a panel, coin or service button, press the key you want, and press **Save** when you are done. A key cannot be used for two things. **Reset** restores the defaults, and `Esc` cancels. `Esc` cannot be assigned.

### Audio calibration

If the music feels out of step with the arrows, open **Additional settings > Calibrate audio** in the launcher. Listen to the beat, press any key on each one 20 times, and press **Save**. The arrows then wait for what you actually hear. It does not change the game's rules or timing windows. Calibrate again if you change speakers or headphones. **Set to 0** turns it off.

### Adaptive aspect ratio

**Adaptive (fills the screen)** in **Aspect ratio** stretches the game to the whole window, or the whole screen in fullscreen, whatever its shape: 16:10 like many Macs, 21:9, or a window you resized. **Original (4:3)** keeps the shape of the arcade monitor and **Widescreen (16:9)** stretches it to 16:9. Adaptive is not part of the original game.

### CRT Filter

**Screen filter** lets you play as if on an arcade monitor. **CRT Filter** works with every aspect ratio. **CRT Filter (Bezel)** is only offered with **Widescreen (16:9)**: the game keeps its 4:3 shape inside a 16:9 bezel. Both have soft scanlines on the game's 480 lines, the fine grid of a tube and a little glow around bright things. The game is still drawn at your screen's resolution, so nothing gets blurry. They only change how it looks, not the game, and they are not part of the original game.

The bezel is `Data/crt/bezel.png`, next to the game; it is written there the first time you use **CRT Filter (Bezel)**. To use another one, replace that file with a PNG of any size whose middle is see-through: the game puts the picture in the see-through window, and the frame's shadow falls on its edges. If the file cannot be read, the game goes back to the one it carries. The web version uses `bezel.png` next to `piu.html`.

### 3D flight opacity

If the 3D flight background distracts you from the arrows, lower **3D flight opacity** in **Additional settings**. 100% draws it as usual and 0% leaves it black. It only changes how it looks, not the game.

### AUTO PLAY

To follow the songs without a dance pad, turn on **AUTO PLAY (every arrow PERFECT)** in **Additional settings**. The machine steps every arrow as it reaches the receptors and every row is a Perfect; your own steps still light the receptors but do not count. It works in every mode, with one or two players. In Battle, during the attack the machine steps the chart's own arrows, and those reach your rival as usual.

Songs played with AUTO PLAY count like any other: the score and the grade show them. It is saved with the other settings, so remember to turn it off when you want to play for real. It is not part of the original game and does not change the demo.

### Anti screen burn

The original draws the life bar and the DEMO PLAY sign on every other frame, so they flicker 30 times a second (on a CRT they looked half bright). Shown for a long time, that flicker can leave marks on some modern screens. Turn on **Anti screen burn (no flicker)** in **Additional settings** and they stay on screen without flickering, at the brightness the flicker gives to the eye. It only changes how they look, not the game, and it is not part of the original game.

### Life and grades

You clear the song if your life is still up and you missed no more than half of the rows. With the default setting, you cannot be cut off mid-song on Stage 1. From the stage set by STAGE BREAK onward, the game ends if your life stays at the minimum long enough.

At the end you get a grade: **S, A, B, C, D or F**. An S requires no Bad or Miss.

### Service menu

| Option | Values | Default |
|---|---|---|
| GAME MODE | Normal, Event | Normal |
| DIFFICULTY | Easy, Normal, Hard | Easy |
| STAGE BREAK | 1, 2 or 3 Stage | 2 Stage |
| SHOW HELP | All, Easy Only, Easy and Normal | Easy Only |
| DEMO SOUND | Off, On | On |
| COIN SETTING (in COIN OPTION) | 1 to 10 coins per credit | 5 |

GAME OPTION also has **DEFAULT SETTING**, which puts the five game options back to their defaults (it does not touch the coins), and **CLEAR RANKING**, which is listed as on the original machine. The game never shows a ranking, so clearing it changes nothing you can see.

Use **SAVE AND EXIT** to save, or **EXIT** to leave without saving. Settings persist after closing the game. Credits are lost when the machine is turned off, as on the original.

## Game modes

| Corner | Mode | Players | Stages |
|---|---|---|---|
| ↖ | Easy | 1 or 2 | 3 |
| ↗ | Hard | 1 or 2 | 3 |
| ↙ | Double (1 player) or Battle (2 players) | 1 / 2 | 3 / 1 |
| ↘ | Non-Stop | 1 or 2 | 1 |

- **Easy.** The entry mode. Each stage offers 4 songs.
- **Hard.** The same structure with tougher steps.
- **Double.** One player uses both pads, with 10 panels on a centered field.
- **Non-Stop.** Long remixes with a 3D flight in the background. One stage, and nobody is cut off mid-song.
- **Battle.** Two players with alternating attack and defense blocks. In **attack**, white rows of 5 arrows arrive: step on the panels you want, on time. In **defense**, what your rival stepped on during their attack arrives on your side as steps you must hit. Nobody fails mid-song. At the end, scores are compared and **WIN** or **LOSE** appears.

### Event mode

Turn it on from the service menu: GAME OPTION, set GAME MODE to EVENT, then SAVE AND EXIT. It is the free-play mode meant for events.

- Exiting the service menu adds **2 credits**, and in this mode they are **never spent**.
- There is no mode screen: you go straight to choosing among 4 songs. The last two are remixes with the 3D background.
- It is **one song per game**. After the grade, it goes back to the start.
- The EVENT sign replaces the credit counter.

The title screen always requires one credit on the counter, even though Event does not charge it. If you close and reopen the game, there are 0 credits: enter and exit the service menu, or insert one credit's worth of coins. The original machine works the same way.

## Cheats

Enter them by stepping on the panels on the mode or song screen. The keys shown are the defaults. Each player has their own, and they last the whole game. Entering a code again removes it, except Copy and Reverse Copy, which are removed with Clear All.

| Cheat | Sequence | P1 keys | P2 keys | Effect |
|---|---|---|---|---|
| Vanish | ● ● ↗ ↖ ● ↘ ↙ ● | `S S E Q S C Z S` | `K K O U K . M K` | Arrows fade out before reaching the top. |
| Mirror | ● ● ↙ ● ↗ ↘ ● ↖ | `S S Z S E C S Q` | `K K M K O . K U` | Mirrors the arrows. Only applies if no other special modifier is active. |
| Random | ● ↙ ● ↘ ● ↗ ● ↖ | `S Z S C S E S Q` | `K M K . K O K U` | Each arrow falls randomly within its half of the pad. |
| X2 | ● ● ↖ ● ● ● ↗ ● | `S S Q S S S E S` | `K K U K K K O K` | Doubles the speed. |
| X4 | ● ● ↘ ● ● ↖ ● ● | `S S C S S Q S S` | `K K . K K U K K` | Quadruples the speed. |
| X8 | ● ● ↙ ● ↘ ● ● ● | `S S Z S C S S S` | `K K M K . K K K` | Multiplies the speed by 8. |
| Copy | ● ● ↖ ↗ ↖ ↗ ● ● | `S S Q E Q E S S` | `K K U O U O K K` | With two players, P2 gets P1's arrows. |
| Reverse Copy | ● ● ↗ ↖ ↗ ↖ ● ● | `S S E Q E Q S S` | `K K O U O U K K` | With two players, P2 gets P1's arrows inverted. |
| Clear All | ● ● ● ● ● ● ● ● | `S S S S S S S S` | `K K K K K K K K` | Removes all of that player's cheats. |

X2 and X4 together give X3.

## Disclaimer

This is a fan project with no affiliation with Andamiro or the Pump It Up rights holders. Trademarks and game content belong to their respective owners. Only use files obtained from a legal backup of your own copy.

## Thanks

The setup screens use the [Inter](https://github.com/rsms/inter) typeface, under the [SIL Open Font License](assets/fonts/OFL-Inter.txt).

To the whole Pump It Up community: to everyone who has kept the machines alive, documented the game and kept dancing for more than 25 years. This is for you. We hope you enjoy it.
