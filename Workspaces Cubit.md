## Cubits: Workspaces Cubit
I suggest that this cubit should be the only logic component for managing workspace related functionality

**Task that should be handled by this cubit:**
- Fetching corresponding workspaces upon compony selection
- Changing current workspace
- Update [[Globals Cubit]] accordingly
- Adding new workspaces (provided user has necessary permissions)
- Editing workspaces (including collaborators management)
- Removing workspace (provided user has necessary permissions)

Upon workspace selection, [[Channels Cubit]] should update it's state, and load corresponding channels from selected workspace

Also, it should be possible to switch workspace programmatically, most common case being user click on notification.
