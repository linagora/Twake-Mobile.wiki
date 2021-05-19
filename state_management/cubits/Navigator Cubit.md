## Cubits: Navigator Cubit
This cubit is responsible for keeping track of current pages hierarchy, and updating that hierarchy on demand, for e.g. opening/closing pages programmatically. It may have several dependencies, that it listenes to (other cubits), and it should update pages depending on their state.

It should be the only class which holds navigatorKey.

Also it can be used to navigate to necessary pages when user clicks on mentions.
