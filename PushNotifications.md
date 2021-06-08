This service moderately abstracts away the nitty-gritties of using [Firebase Messaging](https://pub.dev/packages/firebase_messaging) service and [Flutter Local Notifications Plugin](https://pub.dev/packages/flutter_local_notifications).

It provides the following streams of events, that can be more conveniently handled by consumers of the service:
1. Stream of messages from Firebase, which was received, while the application was in foreground
2. Stream of messages from Firebase which was triggered by user click on corresponding notification, while application was in background
3. Stream of [[LocalNotification]] messages, which was triggered by user clicks on corresponding local notifications


