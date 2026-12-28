# Bright Sprite Studio — v1.0.0-beta.3

## What's new

- Redesigned desktop interface across all 11 workspaces.
- Persistent navigation, shared menus and resizable panels.
- Improved skeletal animation, editable artwork attachments and keyframe timeline.
- Pixel selection movement, resizing, mirroring and layer transformations.
- Improved project saving and unsaved-work protection.
- Corrected export filenames and expanded world-road rotations.
- Updated offline Help and user documentation.

## Verification

On both macOS Apple Silicon and Windows x64:
- 419 automated tests passed; one conditional test was skipped.
- All 11 workspaces passed packaged navigation checks at three window sizes.
- Packaged functional audits passed.

Godot loaded an exported world and Blender imported an exported model.
Owner-tested skeletal animation playback and project persistence passed.

## Known beta limitations

- Both installers are unsigned.
- Fresh clean-machine installation has not been independently verified.
- Some workspace commands and keyboard shortcuts remain untested.
- The Animator retains some older internal controls.
- Workspaces use individual project files, not one combined project.
- Back up important native `.bmsproj` projects.

This is proprietary software offered under `BETA-LICENSE.md`.
