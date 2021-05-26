## Models: LocalNotification

### Notifications of downloaded files
  

  After the download is complete a notification is displayed.<br />
  The method to show the notification is called in TwacodeRenderer class

***

   _showNotification_ method(NotificationPlugin class) has the following parameters: Map payload, bool isErr. Return type is Future<void<br />
   isErr - if we catch an error during the download<br />
   payload has the following structure<br />
   
     {'title': 'file name of the attachment plus download status - successful or not',
     'Body': 'file name',
     'payload': 'link of the path to the downloaded file on the device'}
    
   This method process the data and call _show_ method of FlutterLocalNotificationsPlugin.
   It is worth to mention that _showNotification_ will be called only after we await for the file to download either receive an exception 
   while downloading, onReceiveProgress method is used to display the downloaded percentage and then show the notification.

   In MessageTile class message_tile.dart file it is needed to initialize in initState _setOnNotificationClick_(NotificationPlugin class) 
   method to manage notification click, as a parameter gets onNotificationClick (MessageTile) (which manages the platform specific and uses the OpenFile 
   plugin to open files at the 
   given path).
   In body of _setOnNotificationClick_(NotificationPlugin class) is used initialize method of FlutterLocalNotificationsPlugin, pass 
   _initializationSettings_ and _onNotificationClick_ func which receives _payload path_






