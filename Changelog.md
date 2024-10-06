# WiPersona Changelog
> [!NOTE]
> **This changelog is arranged from newest to oldest**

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