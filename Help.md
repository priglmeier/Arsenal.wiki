<html><head></head><body><h1>Arsenal Help</h1>
<p><strong>Arsenal</strong> (<strong>AR</strong>ma <strong>S</strong>erver <strong>EN</strong>vironment <strong>A</strong>pp <strong>L</strong>auncher) is a desktop app for Windows and Linux that sets up and runs an Arma Reforger dedicated server. It reads and writes the server's JSON config, builds the launch parameters, starts and stops the server, shows the server's logs, and watches CPU and RAM use. A small command line is also included for scripting.</p>
<p>Arsenal is an unofficial tool and is not affiliated with Bohemia Interactive. Use it at your own risk, and back up your server config and save data first.</p>
<hr>
<h2>Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#getting-started">Getting started</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#the-window-and-the-panels">The window and the panels</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#menus">Menus</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#toolbar-and-status-bar">Toolbar and status bar</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#metrics">Metrics</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#mods">Mods</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#server">Server</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#network">Network</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#rcon">RCON</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#gameplay">Gameplay</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#operating">Operating</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#launch-options">Launch Options</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#log">Log</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#problems">Problems</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#command-line">Command line</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#files-arsenal-uses">Files Arsenal uses</a></li>
<li><a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#troubleshooting">Troubleshooting</a></li>
</ol>
<hr>
<h2>Getting started</h2>
<ol>
<li><strong>Set the server folder.</strong> Open <strong>Server &gt; Set Server Folder...</strong> and choose the folder that contains the Arma Reforger Server (the one with <code>ArmaReforgerServer.exe</code>, or <code>ArmaReforgerServer</code> on Linux). Arsenal fills in the profile and logs folders for you (see <a href="https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#saves-and-logs">Saves and Logs</a>).</li>
<li><strong>Open or create a config.</strong> Use <strong>File &gt; Open...</strong> to load an existing <code>server.json</code>, or edit the new config that is open when you start.</li>
<li><strong>Edit the settings.</strong> Use the Server, Network, RCON, Gameplay and Operating tabs, and add mods in the Mods tab.</li>
<li><strong>Check the Problems tab.</strong> Fix anything marked as an error.</li>
<li><strong>Save</strong> (Ctrl+S), then press <strong>Start Server</strong> on the toolbar.</li>
</ol>
<hr>
<h2>The window and the panels</h2>
<p>Every part of Arsenal is a <strong>panel</strong> (a tab). You can arrange them any way you like:</p>
<ul>
<li><strong>Drag</strong> a tab by its title to move it, <strong>drop it on the edge</strong> of another panel to split the view, or <strong>drop it onto the tab bar</strong> of another panel to join it.</li>
<li>Close a tab with its <strong>x</strong>, and bring it back from <strong>View &gt; Panels</strong>.</li>
<li><strong>View &gt; Reset Layout</strong> puts everything back as it was at the start.</li>
<li>The layout is saved when you close Arsenal and restored the next time.</li>
</ul>
<p>The default layout puts <strong>Metrics</strong> and <strong>Mods</strong> at the top left (Mods is shown first), the settings tabs (Server, Network, RCON, Gameplay, Operating) at the top right, and <strong>Log</strong>, <strong>Launch Options</strong> and <strong>Problems</strong> along the bottom.</p>
<hr>
<h2>Menus</h2>
<h3>File</h3>

Item | What it does
-- | --
New (Ctrl+N) | Starts a new config with default values. Asks first if you have unsaved changes.
Open... (Ctrl+O) | Loads a server config JSON. Settings Arsenal does not know about are kept when you save. Mods in the file are added to the Mods Library.
Save (Ctrl+S) | Saves to the current file. Asks for a location the first time.
Save As... | Saves to a new file.
Quit | Closes Arsenal. If you have unsaved changes, it asks whether to save, discard or cancel. A running server is stopped when Arsenal closes.


<p>The gray line under the controls shows the file being followed. Arsenal finds the right folder by itself and switches to the new files when the server restarts.</p>
<p>Controls (always visible):</p>
<ul>
<li><strong>Filter...</strong> shows only lines that contain your text (not case-sensitive). It works while the server runs.</li>
<li><strong>Warnings and Errors Only</strong> shows only lines marked as warnings or errors (<code>(W)</code>, <code>(E)</code>, <code>(F)</code>, <code>WARNING</code> or <code>ERROR</code>). Errors are red and warnings are yellow.</li>
<li><strong>Auto-scroll</strong> follows new lines. Scrolling up pauses it so you can read; scroll back to the bottom to follow again.</li>
<li><strong>Copy</strong> copies the lines of the current view to the clipboard.</li>
<li><strong>Clear Log</strong> empties the current view. It does not delete the file on disk.</li>
</ul>
<p>You can scroll through the whole log at any time, even while the server is running.</p>
<hr>
<h2>Problems</h2>
<p>Checks your <strong>server config</strong> before you start the server and lists anything that is wrong. It is separate from the Log: Problems is about the settings you entered, while the Log is about what the running server writes.</p>
<ul>
<li><strong>Errors</strong> stop the server from starting. Examples: RCON is on with no password, no scenario selected, a server name over 100 characters, ports or player counts out of range, a bad Mod ID.</li>
<li><strong>Warnings</strong> do not stop the server. Examples: a server with no name, a mod listed twice, BattlEye turned off, an unusual save interval.</li>
</ul>
<p>The counts also appear in the status bar. The list updates as you edit.</p>
<hr>
<h2>Command line</h2>
<p>Arsenal can also be used without the window:</p>
<pre><code>arsenal validate &lt;config.json&gt;   Check a config. Exit code 1 if it has errors.
arsenal args &lt;config.json&gt;       Print the server arguments Arsenal would use.
arsenal --help                   Show this list.
</code></pre>
<p>Run <code>arsenal</code> with no arguments to open the window. On Windows release builds the console is hidden, so command line output may not appear there.</p>
<hr>
<h2>Files Arsenal uses</h2>
<ul>
<li><strong>Server config</strong>: the JSON file you open and save (for example <code>server.json</code>). Settings Arsenal does not know about are kept.</li>
<li><strong>Launcher settings</strong>: <code>settings.json</code> in Arsenal's settings folder. It stores the layout, theme, Mods Library, launch options and the last config. <strong>Help &gt; About Arsenal</strong> shows its exact location.</li>
<li><strong>Server data</strong> (under the server folder): <code>saves/profile</code> (data and saves), <code>saves/logs</code> (logs).</li>
</ul>
<hr>
<h2>Troubleshooting</h2>
<p><strong>The server will not start.</strong> Check the Problems tab for errors, and make sure the server folder is set (the toolbar shows "Server Folder Not Set" if not).</p>
<p><strong>The server starts a new world instead of loading my save.</strong></p>
<ul>
<li>Check that <strong>Profile</strong> is <code>&lt;server folder&gt;/saves</code>, not <code>&lt;server folder&gt;/saves/profile</code>. Press <strong>Use Standard Folders</strong> to fix it.</li>
<li>Check that <strong>Load Session Save</strong> is ticked under Performance with an empty value.</li>
<li>Use the same scenario and mods as when the save was made.</li>
<li>Look in <code>saves/profile/.save/game/&lt;scenario&gt;/playthrough000/</code> for <code>savepoint</code> folders. The Saved Games list shows what Arsenal found.</li>
</ul>
<p><strong>The server freezes and stops after a few minutes.</strong> Look at the Console and Error views of the Log, and in the log folder for a <code>crash.log</code>. A message like "Application hangs (force crash)" means the game stopped responding. Missing mod files or content a mod depends on can cause this. Try updating mods or running with fewer mods.</p>
<p><strong>The Log is empty.</strong> The gray line under the controls shows which file Arsenal is waiting for. Check that the Profile and Logs Directory in Launch Options are the folders your server uses.</p>
<p><strong>Mods are missing from the Mods Library.</strong> Mods are added to the library when you enable them, import them, or open a config that contains them. Use <strong>Add...</strong> to add others.</p>
<hr>
<p><em>Arsenal - Created by Priglmeier 2026. Released under the MIT license.</em></p></body></html># Arsenal Help

**Arsenal** (**AR**ma **S**erver **EN**vironment **A**pp **L**auncher) is a desktop app for Windows and Linux that sets up and runs an Arma Reforger dedicated server. It reads and writes the server's JSON config, builds the launch parameters, starts and stops the server, shows the server's logs, and watches CPU and RAM use. A small command line is also included for scripting.

Arsenal is an unofficial tool and is not affiliated with Bohemia Interactive. Use it at your own risk, and back up your server config and save data first.

---

## Contents

1. [[Getting started](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#getting-started)](#getting-started)
2. [[The window and the panels](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#the-window-and-the-panels)](#the-window-and-the-panels)
3. [[Menus](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#menus)](#menus)
4. [[Toolbar and status bar](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#toolbar-and-status-bar)](#toolbar-and-status-bar)
5. [[Metrics](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#metrics)](#metrics)
6. [[Mods](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#mods)](#mods)
7. [[Server](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#server)](#server)
8. [[Network](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#network)](#network)
9. [[RCON](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#rcon)](#rcon)
10. [[Gameplay](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#gameplay)](#gameplay)
11. [[Operating](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#operating)](#operating)
12. [[Launch Options](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#launch-options)](#launch-options)
13. [[Log](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#log)](#log)
14. [[Problems](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#problems)](#problems)
15. [[Command line](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#command-line)](#command-line)
16. [[Files Arsenal uses](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#files-arsenal-uses)](#files-arsenal-uses)
17. [[Troubleshooting](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#troubleshooting)](#troubleshooting)

---

## Getting started

1. **Set the server folder.** Open **Server > Set Server Folder...** and choose the folder that contains the Arma Reforger Server (the one with `ArmaReforgerServer.exe`, or `ArmaReforgerServer` on Linux). Arsenal fills in the profile and logs folders for you (see [[Saves and Logs](https://claude.ai/chat/f856d4c3-66d1-404c-be93-7d84f215905a#saves-and-logs)](#saves-and-logs)).
2. **Open or create a config.** Use **File > Open...** to load an existing `server.json`, or edit the new config that is open when you start.
3. **Edit the settings.** Use the Server, Network, RCON, Gameplay and Operating tabs, and add mods in the Mods tab.
4. **Check the Problems tab.** Fix anything marked as an error.
5. **Save** (Ctrl+S), then press **Start Server** on the toolbar.

---

## The window and the panels

Every part of Arsenal is a **panel** (a tab). You can arrange them any way you like:

- **Drag** a tab by its title to move it, **drop it on the edge** of another panel to split the view, or **drop it onto the tab bar** of another panel to join it.
- Close a tab with its **x**, and bring it back from **View > Panels**.
- **View > Reset Layout** puts everything back as it was at the start.
- The layout is saved when you close Arsenal and restored the next time.

The default layout puts **Metrics** and **Mods** at the top left (Mods is shown first), the settings tabs (Server, Network, RCON, Gameplay, Operating) at the top right, and **Log**, **Launch Options** and **Problems** along the bottom.

---

## Menus

### File

| Item | What it does |
|---|---|
| **New** (Ctrl+N) | Starts a new config with default values. Asks first if you have unsaved changes. |
| **Open...** (Ctrl+O) | Loads a server config JSON. Settings Arsenal does not know about are kept when you save. Mods in the file are added to the Mods Library. |
| **Save** (Ctrl+S) | Saves to the current file. Asks for a location the first time. |
| **Save As...** | Saves to a new file. |
| **Quit** | Closes Arsenal. If you have unsaved changes, it asks whether to save, discard or cancel. A running server is stopped when Arsenal closes. |

### Server

| Item | What it does |
|---|---|
| **Start** | Starts the server with the current config and launch options. Disabled while the server is running. It will not start if the config has errors. |
| **Stop** | Asks the server to stop, and ends it if it does not exit in time. |
| **Restart** | Stops the server and starts it again. |
| **Set Server Folder...** | Chooses the Arma Reforger Server folder and fills in the profile and logs folders. |
| **Reload Scenarios** | Reads the list of scenarios from the server again. Use this after you add a mod or scenario. |

### View

| Item | What it does |
|---|---|
| **Theme > Dark / System** | Dark is the default. **System** follows your operating system's light or dark setting. |
| **Panels** | A checkbox for each panel. Tick to show it, untick to hide it. |
| **Reset Layout** | Restores the default arrangement of the panels. |

### Help

| Item | What it does |
|---|---|
| **About Arsenal** | Shows the name, creator, version and build timestamp, and where the launcher settings are stored. |
| **License** | Shows the software license (MIT) and a notice that Arsenal is unofficial and used at your own risk. |

---

## Toolbar and status bar

- **Start Server / Stop / Restart** buttons control the server. Stop and Restart are only available while it runs.
- The toolbar shows **Running (PID n)** or **Stopped**, the path of the config file (or **Unsaved Config**), and **Server Folder Not Set** until you choose a server folder.
- The **status bar** at the bottom shows the latest message (for example "Loaded ...") and the number of errors and warnings in your config. Errors are red and warnings are yellow.

---

## Metrics

Shows how busy the Arma server and the whole computer are, updated once a second.

```
Arma Server   CPU% ##.##   RAM% ##.##
System        CPU% ##.##   RAM% ##.##   RAM Free ## GB   Used ## GB   Total ## GB
```

- The numbers change color with the load:

| | Green | Yellow | Red |
|---|---|---|---|
| **CPU** | 0 to 70% | over 70% to 85% | over 85% |
| **RAM** | 0 to 75% | over 75% to 90% | over 90% |

- The **Arma Server** row shows `--.--` when the server is not running.
- CPU is shown as a share of the whole machine, like Task Manager. A server using one core of eight reads 12.5%.
- Under the numbers, a gray note shows how much memory the server itself is using.

---

## Mods

The Mods tab has two lists side by side.

- **Mods Library (left)** is your personal list of known mods. It is saved with the Arsenal settings and is not part of the server config.
- **Mods Enabled (right)** is the list of mods that is written into the server config (`game.mods`), in the order shown.

### Adding a mod to the library

1. Press **Add...** to open the Add Mod window. The window has:
   - **Mod ID**: 16 hexadecimal characters, such as `6A6B74B4B6D7ACF2`.
   - **Name**: a label for the mod. The server does not need it to match the Workshop name.
   - **Version**: leave this empty to always use the latest version.
2. Or press **Browse...** to open the Reforger Workshop in your web browser. Pick a mod, copy the address of its page and paste it into the **Workshop link** box in the Add Mod window. Arsenal fills in the **Mod ID** and the **Name** from the address, which looks like `https://reforger.armaplatform.com/workshop/6A6B74B4B6D7ACF2-Mod_Name`.
3. Press **OK**.

Use **Edit...** and **Remove** to change or delete the selected library entry. **Search Mods...** filters the library by name or ID. Mods that are already enabled are shown in a dimmer color in the library.

### Enabling and disabling

| Action | Result |
|---|---|
| Double-click a mod in the library | Enables it |
| Select a mod in the library, then **Enable >** | Enables it |
| **Enable All >>** | Enables every mod in the library |
| Double-click a mod in Mods Enabled | Disables it |
| Select mods in Mods Enabled, then **< Disable** | Disables all the selected mods |
| **<< Disable All** | Disables every enabled mod |

A mod can only be enabled once. Disabling a mod only removes it from the server config; it stays in the library. Mods in a config file you open are added to the library automatically.

### Selecting several mods (Mods Enabled)

Mods Enabled works like a file list:

| Keys | Result |
|---|---|
| **Click** | Selects just that mod |
| **Ctrl + click** (Cmd on a Mac) | Adds that mod to the selection, or removes it if it is already selected. Use it to pick mods that are not next to each other. |
| **Shift + click** | Selects every mod from the last one you clicked to this one. For example, click mod 1, then Shift + click mod 12 to select 1 to 12. |
| **Ctrl + Shift + click** | Adds a range to what is already selected |

Press **< Disable** and every selected mod is disabled at once. The button shows how many, for example **< Disable (12)**.

### Order, import and export

- **Move Up** and **Move Down** change the order of one selected enabled mod. They work on a single mod at a time.
- **Import...** adds the mods from a JSON file, either a plain list of mods or a full server config.
- **Export...** saves the enabled mods to a JSON file you can share or use in another config.

---

## Server

The main settings of the game session.

| Setting | Meaning |
|---|---|
| **Server Name** | The name shown in the server browser (up to 100 characters). |
| **Server Password** | Password players need to join. Leave empty for none. |
| **Admin Password** | Password for logging in as an admin in the game. |
| **Max Players** | The most players allowed at once. |
| **Server Visible** | Whether the server shows in the server browser. |
| **Cross Platform** | Allows console players. Turning it on adds PC and Xbox to the supported platforms. |
| **Scenario ID** | The mission to load, like `{ECC61978EDCC2B5A}Missions/23_Campaign.conf`. |
| **Show Passwords** | Shows the passwords in the boxes instead of dots. |

- **Select Scenario...** opens a list of the scenarios the server knows. Pick one and press **Use Selected**, or type an ID and press **Use Typed ID**.
- **Mission Header...** opens an editor for the optional mission header overrides in the config. Apply to keep your changes.
- **Supported Platforms** are the platforms that may join: `PLATFORM_PC`, `PLATFORM_XBL` (Xbox) and `PLATFORM_PSN` (PlayStation). If none is ticked, the server default (PC) is used.
- **Admins** is a list of player identity IDs that are admins. Add, edit or remove entries.

---

## Network

| Setting | Meaning |
|---|---|
| **Bind Address** / **Bind Port** | The address and UDP port the server listens on. Default port is 2001. |
| **Public Address** / **Public Port** | The address and port players use to reach the server, for example when it is behind a router. |
| **A2S Address** / **A2S Port** | The Steam Query socket used by server browsers and tools. Default port is 17777. |

Ports must be between 1 and 65535. Arsenal checks addresses and ports in the Problems tab.

---

## RCON

Remote console access for admin tools. When **RCON is off**, no `rcon` section is written to the config.

| Setting | Meaning |
|---|---|
| **RCON Address** / **RCON Port** | Where RCON listens. Default port is 19999. |
| **RCON Password** | Required when RCON is on. It must not contain spaces. |
| **RCON Permission** | `admin` allows every command. `monitor` only allows commands that do not change the server. |
| **RCON Max Clients** | The most RCON connections at once (optional). |
| **Whitelist** / **Blacklist** | Whitelist: if set, only these commands can be run. Blacklist: these commands cannot be run. (Both optional.) |

---

## Gameplay

| Setting | Meaning |
|---|---|
| **Max View Distance** | The farthest view distance the server allows, in meters (500 to 10000). |
| **Min Grass Distance** | The minimum grass distance, in meters. 0 forces nothing on clients, otherwise 50 to 150. |
| **Network View Distance** | The farthest range at which objects are streamed to players (500 to 5000). |
| **Disable Third Person** | Forces first-person view. |
| **Fast Validation** | Clients receive only the minimum data needed to validate the map. Keep it on for internet servers. |
| **BattlEye** | Turns the BattlEye anti-cheat on or off. |
| **VON: Disable UI** | Hides the voice-over-network UI on clients. |
| **VON: Disable Direct Speech UI** | Hides the direct speech UI on clients. |
| **VON: Transmit Cross Faction** | Lets players transmit on other factions' radios. |

Hover over a setting in Arsenal for a short explanation. Values outside the allowed range are flagged in the Problems tab.

---

## Operating

Server behavior settings. Each one is optional: leave it off to use the server default.

| Setting | Meaning |
|---|---|
| **Lobby Player Synchronize** | Sends the list of player identities to the game API with each heartbeat. Server default: on. |
| **Join Queue Max Size** | The most players that can wait in the join queue. |
| **Disable Server Shutdown** | Keeps the server running if the connection to the backend is lost. |
| **Disable Crash Reporter** | Turns off the automatic server-side crash report. |
| **Disable AI** | Turns off all AI. |
| **Player Save Time (s)** | How often players are saved, in seconds. Server default: 120. |
| **AI Limit** | The most AI units allowed. `-1` means no limit (server default). |
| **Slot Reservation Timeout (s)** | How long a slot stays reserved for a kicked player, 5 to 300 seconds. Server default: 60. |

---

## Launch Options

Everything about how Arsenal starts the server. These are saved with the Arsenal settings, not in the server config.

### Startup Parameters
A list of launch parameters in these groups: **Backend and AI**, **Logging**, **Network**, **Paths and Addons** and **Performance**. Tick a parameter to pass it to the server. Each one has a field suited to its type (number, text, folder or choice), a short help text and its flag name (like `-maxFPS`). Open a group to see its parameters.

### Extra Arguments
A free text box for any argument that is not in the list. It is added after the other arguments. Quotes are respected.

### Arma Reforger Server
The server folder. Arsenal uses it to find the server program.

### Saves and Logs
- **Profile** is the folder you pass with `-profile`. The server keeps its data in a `profile` folder inside it, so Arsenal sets `-profile` to `<server folder>/saves`. Save points are then in `saves/profile/.save`.
- **Logs** is where the server writes its log files (`saves/logs` by default).
- **Saves (.save)** shows where the save data is (`<Profile>/profile/.save`).
- **Use Standard Folders** sets Profile and Logs Directory from the server folder. It works the same on Windows and Linux.
- **Refresh Saved Games** reads the save folder again. **Saved Games** lists the save points found, newest first, each with a **Copy Path** button.
- To continue the last session, tick **Load Session Save** under Performance and leave its value empty. The server then loads the latest save. Make sure you use the same scenario, mods and Profile folder each time.

### Restart Behavior
- **Restart if the Server Crashes**: starts the server again 5 seconds after it exits with an error.
- **Restart Every Day at**: restarts once a day at a time you enter as 24-hour `HH:MM` (for example `04:30`), in your local time.

### Command Line Preview
The exact command Arsenal will run, with the path to the server program and every argument. Use it to check your settings, or copy it to run the server by hand.

---

## Log

Shows the running server's output. Choose a view with the tabs at the top:

| View | Shows |
|---|---|
| **Console** | The server's `console.log`. |
| **Error** | The server's `error.log`. |
| **Script** | The server's `script.log`. |
| **Arsenal** | Arsenal's own messages (for example the start command) and anything the server prints to its console pipe. |

The gray line under the controls shows the file being followed. Arsenal finds the right folder by itself and switches to the new files when the server restarts.

Controls (always visible):

- **Filter...** shows only lines that contain your text (not case-sensitive). It works while the server runs.
- **Warnings and Errors Only** shows only lines marked as warnings or errors (`(W)`, `(E)`, `(F)`, `WARNING` or `ERROR`). Errors are red and warnings are yellow.
- **Auto-scroll** follows new lines. Scrolling up pauses it so you can read; scroll back to the bottom to follow again.
- **Copy** copies the lines of the current view to the clipboard.
- **Clear Log** empties the current view. It does not delete the file on disk.

You can scroll through the whole log at any time, even while the server is running.

---

## Problems

Checks your **server config** before you start the server and lists anything that is wrong. It is separate from the Log: Problems is about the settings you entered, while the Log is about what the running server writes.

- **Errors** stop the server from starting. Examples: RCON is on with no password, no scenario selected, a server name over 100 characters, ports or player counts out of range, a bad Mod ID.
- **Warnings** do not stop the server. Examples: a server with no name, a mod listed twice, BattlEye turned off, an unusual save interval.

The counts also appear in the status bar. The list updates as you edit.

---

## Command line

Arsenal can also be used without the window:

```
arsenal validate <config.json>   Check a config. Exit code 1 if it has errors.
arsenal args <config.json>       Print the server arguments Arsenal would use.
arsenal --help                   Show this list.
```

Run `arsenal` with no arguments to open the window. On Windows release builds the console is hidden, so command line output may not appear there.

---

## Files Arsenal uses

- **Server config**: the JSON file you open and save (for example `server.json`). Settings Arsenal does not know about are kept.
- **Launcher settings**: `settings.json` in Arsenal's settings folder. It stores the layout, theme, Mods Library, launch options and the last config. **Help > About Arsenal** shows its exact location.
- **Server data** (under the server folder): `saves/profile` (data and saves), `saves/logs` (logs).

---

## Troubleshooting

**The server will not start.** Check the Problems tab for errors, and make sure the server folder is set (the toolbar shows "Server Folder Not Set" if not).

**The server starts a new world instead of loading my save.**
- Check that **Profile** is `<server folder>/saves`, not `<server folder>/saves/profile`. Press **Use Standard Folders** to fix it.
- Check that **Load Session Save** is ticked under Performance with an empty value.
- Use the same scenario and mods as when the save was made.
- Look in `saves/profile/.save/game/<scenario>/playthrough000/` for `savepoint` folders. The Saved Games list shows what Arsenal found.

**The server freezes and stops after a few minutes.** Look at the Console and Error views of the Log, and in the log folder for a `crash.log`. A message like "Application hangs (force crash)" means the game stopped responding. Missing mod files or content a mod depends on can cause this. Try updating mods or running with fewer mods.

**The Log is empty.** The gray line under the controls shows which file Arsenal is waiting for. Check that the Profile and Logs Directory in Launch Options are the folders your server uses.

**Mods are missing from the Mods Library.** Mods are added to the library when you enable them, import them, or open a config that contains them. Use **Add...** to add others.

---

*Arsenal - Created by Priglmeier 2026. Released under the MIT license.*