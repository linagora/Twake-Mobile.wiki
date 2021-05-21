## Cubits: Companies Cubit
For now company management happens on console side, so this cubit is pretty simple.
What it does:
- Fetch the list of available companies
- Manage companies selection
- Update [[Globals]] instance after selection

After companies selection, [[Workspaces Cubit]] and [[Channels Cubit]] (responsible for direct messages), should update their states respectively

Also, it should be possible to switch company programmatically, most common case being user click on notification.
