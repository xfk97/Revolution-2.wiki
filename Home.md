# Welcome to the Revolution 2 Wiki

*The Beatles already made Revolution 1, so this is Revolution 2.*

Everything that did not need to clutter the main README lives here instead.

## Wiki Pages

- **[[Terminal CLI Reference|CLI-Reference]]**: Using the `revolution` command-line tool when you do not feel like clicking buttons.
- **[[Model Context Protocol (MCP) Server|MCP-Server]]**: Connecting Claude Desktop, Antigravity, or Cursor via `revolution-mcp` so AIs can use the app for you.
- **[[Architecture & Local Storage|Architecture]]**: How the Swift UI, Unix socket IPC, and local JSON storage fit together.

---

## Keyboard Shortcuts & Navigation

| Action | Shortcut / Trigger | Description |
|---|---|---|
| **Switch Speaker** | `Tab` | Immediately switches the active speaker without losing text cursor focus |
| **Send Message** | `Return` | Sends the current message and passes the turn to the other participant |
| **New Conversation** | `Cmd + N` | Opens sheet to configure title, participant names, and photos |
| **Edit Conversation** | `Cmd + E` | Change the title, participant names, or photos |
| **Preferences** | `Cmd + ,` | Opens the Preferences window (`Revolution 2` -> `Preferences...`) |
| **Guide to Revolution 2** | `Cmd + ?` | Opens the built-in guide (`Help` -> `Guide to Revolution 2`) |

---

## Preferences & Menu Bar

Accessible from the top macOS menu bar under **`Revolution 2`**, where macOS preferences have belonged since 1984:
- **About Revolution 2**: Displays version `1.0.1` and credits (*Made by stellarstye with the assistance of Gemini*).
- **Preferences... (`Cmd + ,`)**:
  - **Default Participant 1 & 2 Names**: Pre-fills names when creating new conversations (defaults to `John` and `Paul`, because George and Ringo were busy).
  - **Message Font Size**: Adjustable text size (`11pt` to `18pt`) in SF Pro.
  - **Show Timestamps on Messages**: Toggle timestamps next to participant names.
  - **Local Storage**: One-click button to reveal the `~/.revolution/` folder in Finder.
