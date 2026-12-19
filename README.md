# Light War - Camera Laser Battle

Play with friends using your phone cameras. Create a room, share the 5-letter code, join, pick teams, fire!

## Upload to GitHub Pages
1. Create a new GitHub repository and upload `index.html` and `.nojekyll` (unzip first).
2. Settings -> Pages -> Deploy from branch -> `main` / root -> Save.
3. Open `https://YOUR-NAME.github.io/REPO-NAME/` on every phone (HTTPS is required for the camera).

## How to play
- One player taps CREATE ROOM and shares the code (or the share link).
- Friends enter the code and tap JOIN ROOM. Up to 4 players, 2 teams (change your team in the lobby).
- Host taps START BATTLE. Aim the crosshair at an opponent and press FIRE. First team to 10 kills wins.
- VIEW: MY CAM = you play in the same place, your camera sees your friend. VIEW: FRIEND CAM = you shoot at the friend's live video from far away.

## Notes
- Hit detection runs on your phone (face detection where the browser supports it, plus skin-colour detection). Use the sensitivity buttons in the lobby: EASY / NORMAL / HARD.
- Uses PeerJS (loaded from CDN) with public STUN/TURN servers. If a connection fails on some mobile networks, try Wi-Fi.
