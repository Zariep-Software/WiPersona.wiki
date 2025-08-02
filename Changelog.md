# WiPersona Changelog
> [!NOTE]
> **This changelog is arranged from newest to oldest**

## 1.3
### Updates
- Add a lot of CSS rules to make the UI Nicer
- Add avatar folders
- Add draggable images
- Add the ability of resize and move the avatar directly with the cursor
### Changes
- Base UI layout is now more responsive
### Fixes
- Fix bugs with Show link of this config

## 1.23
### Updates
- Add  "Choose Microphone" feature that is persistent if the settings are saved
- Add "Pause/Resume Microphone button"
### Fixes
- Update Windows launchers to solve problems with relative path

## 1.22
### Updates
- Add Portuguese translations
- Add the ability of save imported images using [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)
### Changes
- Modify settings logic to use IndexedDB instead of Cookies
- Slightly modify the UI removing now unecessary messages
### Fixes
- Disable "Request Mic Access" button after getting microphone access (multiple calls causes low performance)

## 1.21
### Updates
- Add support to translation with [SJTSW](https://github.com/ItzSelenux/SJTSW)
- Add Spanish translations
### Fixes
- Move launchers to $SYSTEM_bin because itch executable detection 

## 1.2

### Updates:
- **New effects**:
  - Shake
  - Swing

### New Features:
- **Brightness Effects**:
  - Dim (when muted)
  - Bright (when speaking)
  - None
- **Set Background Color**
- **Set local images using `sourcelist.js`**

### Codebase Changes:
- Avatar is now handled with CSS backgrounds

### Fixes:
- Fixed issue where animations stop when status changes
- The Linux launcher now checks for native BusyBox if it's not available in the WiPersona directory
- Menu is now toggleable by clicking on the avatar

## 1.1

### New Feature:
- **In-talk Effects / Animations**:
  - Bounce
  - Gelatine
  - Pulse
  - Swing
  - None (to disable effects)

### Fixes:
- Fixed wrong avatar size at startup
- Fixed centered avatar issue
- Fixed missing favicon
- Menu is now scrollable

## 1.0

### First Release

**Features:**
- Choose avatar picture (Mute, Talking, and Screaming)
- Toggleable centered avatar
- Choose avatar size (in pixels)
- Toggleable background visibility
- Choose background
- Persistent options via cookies
- Shareable options via links