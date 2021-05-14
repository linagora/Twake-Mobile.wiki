## Cubits: Globals Cubits
This cubit acts like big global variables storage, and keeps the following state:
1. Selected HOST (e.g. https://chat.twake.app)
2. Selected company
3. Selected workspace
4. Selected channel/direct
5. Selected thread
6. Current JWToken (to be used by other services)
7. Current Firebase Cloud Messaging Token
8. Current user's ID

This cubit should be implemented either as class with static getter/setters or as a Singleton class.
