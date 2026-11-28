# VVS Advantage alpha: quick start

## What this is

VVS Advantage is a City of Heroes build planner in the style of Mids Reborn. This is an **alpha**: it works, but it is unfinished and it will have bugs. Some parts are missing on purpose (see [KNOWN-ISSUES](KNOWN-ISSUES.md)).

Which guide to read next:

- Used Mids before: [FOR-MIDS-USERS](FOR-MIDS-USERS.md).
- New to build planners: [FOR-NEW-USERS](FOR-NEW-USERS.md).
- Wondering why something is missing: [KNOWN-ISSUES](KNOWN-ISSUES.md).

## Which file to download

Each drop comes as one zip per kind of computer. The name looks like `VVS-Advantage-0.1.0-alpha.1-win-x64.zip`. Pick the one that matches your computer.

| Your computer | Download the zip ending in |
| --- | --- |
| Windows (64-bit; nearly every PC) | `win-x64.zip` |
| Mac with an Apple chip (M1, M2, M3, M4) | `osx-arm64.zip` |
| Mac with an Intel chip | `osx-x64.zip` |
| Linux (64-bit) | `linux-x64.zip` |

Not sure which Mac you have? Click the Apple menu in the top-left corner, then **About This Mac**. If the window says "Chip" followed by "Apple M1" (or M2, M3, M4), you have an Apple chip. If it says "Processor" followed by "Intel", you have an Intel Mac.

Ignore any file with `source` in its name. That one is for developers.

## Install and first start

Every zip unzips to a folder called `VVS Advantage`. Nothing is installed: the folder is the app. You can put it anywhere you can write to.

### Windows

1. Right-click the zip and choose **Extract All...** (or use 7-Zip or a similar tool). Don't run the app from inside the zip window.
2. Extract to a normal folder, for example `C:\Games\` or your Documents folder. Don't use `Program Files`.
3. Open the new `VVS Advantage` folder and double-click `Vvs.App.exe`.
4. The first time, Windows SmartScreen may say "Windows protected your PC". The app is not code-signed yet, so this is expected. Click **More info**, then **Run anyway**. You only do this once for each new drop.
5. The app opens on the shipped data. Your last build reopens next time (you can turn that off in Settings).

### macOS

You do this once for each new drop, not every time you start the app. You will open Terminal, which is a plain window where you paste a line and press Return. Tower is happy to do the first run with you on a screen-share.

1. Double-click the zip in Finder. It unzips to a folder called `VVS Advantage`.
2. Open that folder. Drag `VVS Advantage.app` into your **Applications** folder.
3. Open Terminal: press Command and Space, type `Terminal`, press Return.
4. Copy this line, paste it into Terminal (Command and V), and press Return. If nothing is printed, it worked:

       xattr -dr com.apple.quarantine "/Applications/VVS Advantage.app"

5. Copy this second line, paste it, and press Return. Again, no message means it worked:

       codesign --force --deep -s - "/Applications/VVS Advantage.app"

6. Close Terminal. Open **VVS Advantage** from Applications like any other app.

If your Mac still says the app is damaged or can't be opened, do this (macOS 15 and later):

1. Try to open the app once. Close the warning.
2. Open **System Settings**, then **Privacy & Security**.
3. Scroll down to the message about VVS Advantage and click **Open Anyway**. Enter your password if asked.

On a Mac, the **Settings...** item is in the app menu (the menu named after the app, next to the Apple menu), not in File.

Icons show as plain coloured squares on a Mac. VVS Advantage doesn't include any game art; it reads icons from a Mids install, and Mids doesn't run on a Mac. Everything else works the same. [FOR-MIDS-USERS](FOR-MIDS-USERS.md) explains more.

### Linux, or Windows with WSL (optional)

This is optional and untested. The Windows version is the one we are testing. If you want to try anyway:

1. On Windows 11, WSL with graphics support (WSLg) is needed. A normal Linux desktop works as it is.
2. Copy the `linux-x64` zip into your Linux home folder (not a Windows drive such as `/mnt/c`, which is slow and drops file permissions).
3. In a terminal, from the folder holding the zip (use the real file name):

       unzip VVS-Advantage-0.1.0-alpha.1-linux-x64.zip
       cd "VVS Advantage"
       chmod +x Vvs.App
       ./Vvs.App

4. If it doesn't start, send Tower the text the terminal prints.

## Where your files live

VVS Advantage keeps your settings and logs in a folder of its own. It is created the first time you start the app.

| System | Your VVS Advantage folder |
| --- | --- |
| Windows | `%APPDATA%\VVS Advantage` (type that into the File Explorer address bar) |
| macOS | `~/Library/Application Support/VVS Advantage` |
| Linux | `vvs-advantage` inside `$XDG_DATA_HOME`, or inside the hidden `.local` then `share` folders of your home folder if that isn't set |

In it you will find `settings.json` (your settings) and a `logs` folder (crash reports).

**Your saved builds** go wherever you save them. The first time, the Save dialog opens in your builds folder, which is `VVS Advantage` inside your Documents folder unless you change it in **Settings**, under **Start-up**, **Builds folder**. Build files end in `.vvsbuild.json`. Back them up like any other file.

On macOS, in Finder: **Go**, **Go to Folder...**, then paste the path above.

## Updating to a new drop

Each drop is a full download. There is no updater.

1. Download the new zip for your computer.
2. Unzip it. Put it next to the old folder, or over it. Both work. Keeping the old one next to it lets you go back if the new drop breaks.
3. On a Mac, do the Terminal step again for the new app.
4. Start the new copy.

Your settings and builds stay where they are (see above), so the new drop finds them. Builds saved by an older drop should open in a newer one. If one doesn't, tell us: that is a bug we want to hear about.

## Reporting a problem

Before you report something, check [KNOWN-ISSUES](KNOWN-ISSUES.md).

**If you have a GitHub account:** choose **Help**, then **Report a bug...** The app opens the alpha issue page in your browser. Fill in the form.

**If you don't:** choose **Help**, then **About VVS Advantage**, then click **Copy details**. Paste that text into a message to Tower. Add:

- what you did, step by step, what you expected and what happened;
- the build file (the `.vvsbuild.json` file) if the problem involves a build;
- a screenshot.

If the app crashed, it writes a crash file. Choose **Help**, then **Open log folder** to find it (files named `crash-` followed by the date and time). Send the newest one too. If the app crashed last time, it tells you about it the next time you start.

## Uninstall

1. Close the app.
2. Delete the `VVS Advantage` folder you unzipped (on a Mac, delete `VVS Advantage.app` from Applications).
3. To remove your settings and logs too, delete your VVS Advantage folder from the table above.

Your saved build files are separate. Delete them yourself if you want them gone.
