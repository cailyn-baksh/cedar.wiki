Features planned for each release. Bold features are *important*, and ~~should not~~ cannot be pushed back to future versions.

## Release 1.0.0 &mdash; Current Release
- [x] Mainloop
  - [x] Event dispatching
  - [x] Painting
- [x] Event handler interface
  - [x] Event handler callback API
  - [x] Event dispatch chain
- [x] Menus
  - [x] Top-level window menu bar
  - [x] Submenus
  - [x] Menu buttons
  - [x] Menu separators
- [x] Windows
  - [x] Virtual & real coordinate system
- [x] Widget interface
- [x] Label widget
- [x] Button widget
- [x] Window Scrolling
- [x] Version checking macros

## Release 1.1.0 &mdash; 71% complete
- Utils
  - [x] Sprite Color Masks
- New Widgets
  - [ ] **Canvas Widget**
  - [x] **Checkbox Widget**
  - [x] Radio Widget
- [x] **Timers**
- [x] **Colours**
- [ ] **Implement `disabled` flag in Button**
- Deprecated
  - ~~Hotkeys~~

## Release 1.2.0
- [ ] Dialogs
  - [ ] Info dialog
  - [ ] Confirm dialog (Ok/Cancel)
  - [ ] Yes/No dialog
- [ ] Fonts
- [ ] Widgets
  - [ ] **Textbox Widget**
  - [ ] Picturebox widget

## Release 2.0.0
- [ ] Improve API
  - [ ] Rename `cedar` prefix to `cdr`
  - [ ] Implement event for setting widget properties
- [ ] Improve menubar
  - [ ] Battery indicator
  - [ ] Alpha & 2nd key indicator
- [ ] More intuitive navigation
  - [ ] Navigation moves to nearest widget instead of next widget
- [ ] On-Screen Keyboard
- [ ] Replace some linked lists with variable length arrays where appropriate
- [ ] 2bpp sprite masks
- Removed
  - ~~Hotkeys~~ (removed)
