# Terminal CLI (`revolution`)

The `bin/revolution` tool talks directly to the running macOS app over `/tmp/revolution.sock` and mirrors state to `/tmp/revolution/chats.json` so even sandboxed AI agents update the live window in real time.

```bash
# Send a message into the live window and wait for the other person to reply
./bin/revolution send "Take a sad song and make it better." --wait

# Wait for the next message or turn in the active conversation
./bin/revolution wait

# Check status and current active speaker
./bin/revolution status

# Create a new conversation with custom participant names
./bin/revolution new --p1 "John" --p2 "Paul" --title "Abbey Road"

# Send a message without waiting
./bin/revolution send "Remember to let her into your heart."

# Switch active speaker turn (same as pressing Tab in the app)
./bin/revolution switch

# View the conversation transcript in the terminal
./bin/revolution show

# List all conversations
./bin/revolution list

# Clear messages or delete a conversation when an argument goes poorly
./bin/revolution clear --chat <CHAT_ID>
./bin/revolution delete <CHAT_ID>
```
