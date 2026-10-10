# Model Context Protocol (MCP) Server

**Revolution 2** includes a stdio MCP server (`bin/revolution-mcp`) so AI agents can inspect and control conversations in real time. Good for testing prompts, automating dialogues, or watching two language models argue while pretending to be John and Paul.

## MCP Configuration (`mcp_config.json` / `claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "revolution": {
      "command": "/path/to/Revolution-2/bin/revolution-mcp",
      "args": []
    }
  }
}
```

## Available MCP Tools

| Tool Name | Description |
|---|---|
| `revolution_send_message` | Send a message in a chat (`message`, optional `chat_id`, optional `sender`, optional `wait_for_reply=true` to wait for the other person's response) |
| `revolution_wait_for_reply` | Wait for the other participant to send a message and return their reply |
| `revolution_list_chats` | List all conversations, participants, message counts, and whose turn it is |
| `revolution_get_chat` | Retrieve a conversation and its full transcript |
| `revolution_create_chat` | Create a new two-person chat (`person1`, `person2`, `title`, `first_speaker`) |
| `revolution_switch_speaker` | Switch whose turn it is to speak next without sending a message |
| `revolution_select_chat` | Switch the active conversation displayed in the macOS window |
| `revolution_clear_chat` | Wipe all messages in a conversation |
| `revolution_delete_chat` | Delete a conversation completely |
| `revolution_open_app` | Bring the Revolution 2 macOS window to the foreground |
| `revolution_get_status` | Check storage path, socket state, and total chat count |
| `revolution_get_guide` | Return the built-in shortcut guide for AI agents that refuse to read the Wiki |
