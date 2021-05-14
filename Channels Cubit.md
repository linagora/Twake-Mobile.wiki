## Cubits: Channels Cubit
This cubit should manage everything related to channels, both public and private. 

**Task performed by this cubit:**
- Fetching the list of channels after workspace selection
- Channel selection, to open the list of messages in it
- Channel creation (public/private)
- Channel edition
- Channels deletion 

This cubit is dependent on [[Workspaces Cubit]], and should update it's state if selected workspace changes

Also it should listen for [[Synchronization Cubit]] in order to programmatically select required channel, when user taps on notification

## Cubits: Directs Cubits
This cubit is almost identical to the above, but it works companywise not workspacewise
