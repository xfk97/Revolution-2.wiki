# Architecture & Local Storage

## Project Structure

No Node modules, no Electron wrapper eating 800 MB of RAM to render two text bubbles, and no random config files littering the root directory.

```text
Revolution-2/
├── Casks/
│   └── revolution-2.rb          # Homebrew Cask formula
├── bin/
│   ├── revolution               # Command-line interface (CLI)
│   ├── revolution-mcp           # Model Context Protocol (MCP) stdio server
│   └── revolution_core.py       # Shared socket & JSON storage logic
├── src/
│   ├── Resources/               # AppIcon.icns, AppIcon.png, Info.plist
│   ├── Models.swift             # Data models (Chat, Message, Preferences)
│   ├── Storage.swift            # Atomic JSON persistence & file watcher
│   ├── UIState.swift            # Observable sheet & form state
│   ├── IPCServer.swift          # Unix domain socket server (/tmp/revolution.sock)
│   ├── Views.swift              # Native macOS SwiftUI views
│   ├── AppDelegate.swift        # Frameless NSWindow & Tab key monitor
│   └── Main.swift               # App entry point (12 lines, as nature intended)
├── LICENSE                      # MIT License
├── Makefile                     # Compiles Swift, ad-hoc signs, and builds the DMG
├── README.md                    # Main project overview
└── Revolution-2.dmg             # Standalone macOS drag-and-drop installer
```

## Local Storage & Real-Time IPC

- **Storage Location**: Conversations and preferences are saved as plain, human-readable JSON in `~/.revolution/chats.json` (with fallback to `/tmp/revolution/` if sandboxed).
- **Unix Domain Socket**: When the macOS app is open, `IPCServer.swift` listens on `/tmp/revolution.sock`. Any command sent from `revolution` or `revolution-mcp` updates the live window immediately without polling a server on another continent.
