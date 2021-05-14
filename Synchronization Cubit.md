## Cubits: Synchronization Cubit

This cubit is responsible for keeping the app in sync with the server via two mechanisms:
- Push notification, powered by Firebase
- SocketIO synchronization, primarily via websockets. It's used to sync data in realtime

It does not interact with the UI directly, but rather is consumed by other cubits to update their correspoding states.

**Tasks that should be performed by Synchronization cubit:**
1. Trigger local push notifications. When the app is in foreground, push notifications aren't shown by default (iOS/Android), but they still are registered by the [Firebase Messaging Plugin](https://pub.dev/packages/firebase_messaging), and we can use another [plugin](https://pub.dev/packages/flutter_local_notifications) for local notifications, via which we can force the notification. But we have to take into account that user currently might be viewing the channel/thread, and we should not show notifications from selected channel/thread (for better UX), in order to achive this we should compare the channel/thread which is found in notification payload with the one provided by [Globals Cubit](Globals Cubit.md), which is responsible for keeping track of current global application state.
2. Trigger navigation to requested page, after user clicks on push notification. The navigation itself can be handled by [Navigator Cubit](Navigator Cubit.md), Synchronization cubit only has to emit the state with necessary information.
3. Handle events received via socketIO channel. If the workspace is switched, the [Workspaces Cubit](Workspaces Cubit.md) will cause Synchronization cubit to update it's subscriptions to socketIO rooms (each workspace has a bunch of rooms, which can be requested from API). After that Synchronization cubit should make sure that socketIO channel stays alive (by running periodic healthchecks), and listen to any event which might come over the channel. Once the event arrives, it should parse it, figure out what type the event is, extract data and emit correspoding state, for example, it might be a new message in channel or channel name has channged. The list of possible events can be found on [SocketIO Events](SocketIO Events.md) page.
