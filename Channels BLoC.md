## Channels BLoC
The BLoC provides access to the list of channels in selected workspace. It also allows to reload channels, and updates single channels based on events from socketIO stream. 

It listenes to [Workspaces BLoC](Workspaces BLoC), for change in workspace selection, and reloads the neccessary channels for selected workspace.
