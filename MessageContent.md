## Models: Message Content
This is a complementary model used to hold the content of the message which is composed of 2 parts:
1. The string input by the user
2. Parsed structure of the input + some additional elements (e.g. attachments) 


**List of fields in Message Content model:**
| Field name  | Field type    | Field description                                                             | Nullable? |
|-------------|---------------|-------------------------------------------------------------------------------|-----------|
| originalStr | String        | Text input by user, may be absent if the message contains only attachments    | true      |
| prepared    | List<dynamic> | Parsed structure of the message, which is the list of Strings, Maps and Lists | false     |

_Note:_ **prepared** field should be parsed by special parser which understands 
the [syntax](https://www.notion.so/twake/Twake-Blocks-WIP-b09b4a57ee034964872a37c022cc2ff5) used by twake, 
in order to convert it to list of [WidgetSpans](https://api.flutter.dev/flutter/widgets/WidgetSpan-class.html), for later rendering.
