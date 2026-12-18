<img src="Configure%20TeamViewer%20Host%20Assignment%20Icon.png" alt="Configure TeamViewer Host Assignment" width="128">

# TeamViewer Host Assignment
![platform][platform-Jamf-shield] ![language][language-zshell-shield]

**macOS** script for use in **Jamf** that assigns TeamViewer Host with an assignment ID and sets the custom black screen image.

---

## Overview

| Script | Assigns TeamViewer Host | Sets Black Screen | Checks TeamViewer Host Installed | Requires Logged-in User |
|----------|---------------|---------------|---------------|---------------|
| [TeamViewer Host Assignment](TeamViewer%20Host%20Assignment.zsh) | ✅ | ✅ | ✅ | ❌ |

---

## Table of Contents

- [What It Does](#what-it-does)
- [Where It Looks](#where-it-looks)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Notes for Developers](#notes-for-developers)

---

## What It Does

- Checks that an assignment ID was passed in
- Confirms TeamViewer Host is installed
- Assigns TeamViewer Host with the assignment ID
- Sets the custom black screen image in the TeamViewer prefs

---

## Where It Looks

**TeamViewer Assignment helper:**
```
/Applications/TeamViewerHost.app/Contents/Helpers/TeamViewer_Assignment
```

**System-level paths:**
- `/Library/Preferences/com.teamviewer.teamviewer.preferences.plist`
- `/Library/Application Support/JAMF/ORG/orgMaintScreen.png` (or whatever image path is passed in parameter 5)

**Log file:**
```
~/Library/Logs/ORG/TeamViewer Host Assignment <date>.log    (user logged in)
/Library/Logs/ORG/TeamViewer Host Assignment <date>.log     (no user logged in)
```

---

## How It Works

1. **Check Assignment ID**
   - Exits with `1` if parameter 4 is blank

2. **Check TeamViewer Host**
   - Exits with `1` if `TeamViewer_Assignment` isn't there or can't run

3. **Assign TeamViewer Host**
   - Runs `TeamViewer_Assignment -assignment_id` with parameter 4
   - Exits with `1` if the assignment fails

4. **Set Black Screen**
   - Logs a warning if the image in parameter 5 isn't on disk, but still sets the pref
   - Writes `CustomBlackScreen` to the TeamViewer prefs with the image path

---

## Usage

Intended to be deployed as a Jamf policy:

- Must be run as root
- Run after TeamViewer Host is installed
- Requires TeamViewer Host and the black screen image on the Mac computer

**Parameters:**

| Parameter | Variable | Description | Default |
|-----------|----------|-------------|---------|
| 4 | `assignment_id` | TeamViewer assignment ID | None |
| 5 | `black_screen_image` | Black screen image path (eg: `/Library/Application Support/JAMF/ORG/orgMaintScreen.png`) | None |

---

## Notes for Developers

- The assignment and black screen steps are separate functions (`assignTeamViewer`, `setBlackScreen`) so they can be reused in other scripts
- If parameter 5 is blank, `CustomBlackScreen` gets written as an empty string
- The TeamViewer Host Assignment EA reports whether this script has assigned the Mac computer

[platform-Jamf-shield]: https://img.shields.io/badge/platform-Jamf-blue
[language-zshell-shield]: https://img.shields.io/badge/language-zshell-green
