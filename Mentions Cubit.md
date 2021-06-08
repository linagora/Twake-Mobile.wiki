## Cubits: Mentions Cubit
This cubit manages the list of users, which can be mentioned in given workspace. 

**Tasks performed by this cubit:**
- It can provide that list filtered, based on the input given by user when typing the message
- It can parse any string, find all the substring which look like mentions, and run them against the list of users in given workspace, in order to find all the ids, which then (if found) can be attached to mentions. So what it does is it complements the mentions with users ids, for the subsequent use by twacode parser.
