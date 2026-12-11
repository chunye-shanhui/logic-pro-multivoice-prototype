# Logic Pro — Multi-Voice Piano Roll Focus Prototype

An interactive, Logic Pro–styled Piano Roll prototype demonstrating native **Multi-Voice / Multi-Region Focus Editing** (similar to Cubase's *Edit Active Part Only* + *Activate Part for Editing*, adapted cleanly into Logic Pro's macOS UI language).

### Live Interactive Demo
👉 **[Open Interactive Prototype](https://chunye-shanhui.github.io/logic-pro-multivoice-prototype/)**

### Key Features Demonstrated
- **Top-Right Active Voice / Region Selector**: Searchable popover with per-voice Visibility (`👁`), Solo (`S`), and Background Dim Brightness slider.
- **"Edit Active Only" Focus Lock (`F`)**: Active voice renders bright and editable on top while all other selected regions dim and lock in the background—working in **both** Velocity and Region color modes.
- **Safe Editing & Double-Click Switch**: Single-clicking or marquee-selecting never alters dimmed voices; double-click a dimmed note to jump straight to editing that voice.
- **Synced MIDI Draw (`Velocity` / `CC11` / `CC1`)**: Edit the active voice while seeing faint ghost reference curves for the other voices.
- **Playable & Exportable**: Press `Space` to play the 4-part string quartet, `1–4` to switch voices, and export standard 4-track `.mid` files.

### Support This Feature Request
If you'd like to see this natively in Logic Pro, submit a Feature Request to Apple:  
https://www.apple.com/feedback/logic-pro/
