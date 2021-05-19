## Cubits: Messages Cubit
This cubit is one the most used ones, because it's responsible for managing messages.

Task performed by Messages Cubit:
- Loading the list of top levele messages in channel (public/private) or direct chats. 
- Sending new messages
- Fetching messages on notification or socketIO event
- Editing the message
- Reacting to message
- Deleting message

It has 2 dependecies:
- [[Channels Cubit]] - for fetching the required list upon channel selection
- [[Synchronization Cubit]] - for fetching new messages on external events




