STORMDROP - PARTY / PAUSE UPDATE

Open index.html in a modern browser. Three.js is loaded from a CDN, so an internet connection is needed for the game engine library.

NEW FEATURES
- PARTY button in the lobby.
- Create a six-character room code or join a code.
- Add display names to a local friends list (saved on this device).
- Local preview player-avatar position sync between tabs/windows in the same browser profile and same site origin, using BroadcastChannel.
- In-game pause menu with Resume, Settings, Party & Friends, and Exit Match.
- Press ESC or click MENU / ESC during a match to open the pause menu.
- Settings can be opened from the pause menu and applied before resuming.

IMPORTANT MULTIPLAYER LIMITATION
This is a local multiplayer preview, not a complete online multiplayer service. It synchronizes player avatar positions between browser tabs/windows that share the same origin. Each tab still runs its own bots, combat, loot, storm, and match simulation. It does not provide shared combat state, public matchmaking, accounts, or internet play between different devices. Those features require a hosted authoritative game server and a signaling/network service, which are not part of a standalone HTML file.
