# Jeopardy Live — setup

A single static website with three screens and Firebase Realtime Database. No npm/build step. One game per Firebase project. Use nicknames or team names, not sensitive student information. Obtain school approval before using its network or student devices.

1. Go to https://console.firebase.google.com/ and create a project. Analytics is optional. Create a Realtime Database (Build > Realtime Database), choose a US region if appropriate, and start in locked mode.
2. Under Authentication > Sign-in method, enable Anonymous and Email/Password. Under Users, add a host user with an email and a strong password. Copy that user's UID (not the password).
3. Open database-rules.json, replace REPLACE_WITH_HOST_UID with that UID, paste the entire JSON into Realtime Database > Rules, and Publish. These rules allow signed-in clients to read the show, but only the host can change the round and only registered users can submit their own first buzz per round. Do not use public test-mode rules.
4. In Project settings > General > Your apps, register a Web app (</>). Copy the firebaseConfig object into config.js, preserving `export const firebaseConfig =`. Include databaseURL; if missing, copy the exact URL displayed on the Realtime Database Data tab. Do not put the host password in any source file.
5. Create a public GitHub repository named jeopardy-buzzer and upload index.html, style.css, app.js, config.js to its root. In Settings > Pages, select Deploy from a branch, main and /(root), then Save. Open the published URL. Under Firebase Authentication > Settings > Authorized domains, add YOUR-USERNAME.github.io (domain only). Do not upload student information to GitHub.
6. Links (replace YOUR-USERNAME):
   - Host: https://YOUR-USERNAME.github.io/jeopardy-buzzer/?role=host
   - Projector: https://YOUR-USERNAME.github.io/jeopardy-buzzer/?role=display
   - Players: https://YOUR-USERNAME.github.io/jeopardy-buzzer/?role=player
7. Sign in on host screen, press Reset placements to initialize. Open the projector link in a separate browser tab/window, preferably on a separate device; fullscreen it. Participants choose one of four slots and enter their team name on their iPads. The host can rename or release slots while buzzers are locked. Click Open buzzers. First buzz turns the winning device green, all accepted buzzes are ranked. Lock buzzers to stop entries. Reset placements clears rankings and preserves names and the current open/locked state. Lock first if you want the next round to start locked. After releasing a slot, reset before reopening.

## Rehearsal / limitations
Test on actual school Wi-Fi with all iPads before the event. Check Firebase access is not blocked. Try simultaneous presses, repeated presses, reset, lock, and disconnect/reconnect. Rank uses Firebase server receipt timestamps, not physical touch times; network latency can affect results, and ties within a millisecond are broken deterministically by slot number. This is not a precision hardware buzzer. Host should adjudicate close results. Keep the host console on one device; multiple host sessions can race. Keep each contestant in the same browser tab; reopening may create a new anonymous identity. Anyone with the public site can join, so distribute player link only to contestants, supervise the roster, and use a dedicated temporary project. A contestant can create additional accounts; this is not a high-security competition system. Offline buzzes already in flight may arrive after reconnection while the same round is still open. Close the round if connectivity fails. After the event, delete the show data in Firebase console and disable/delete the temporary project if no longer needed.

Firebase docs: https://firebase.google.com/docs/database/web/start and https://firebase.google.com/docs/auth/web/anonymous-auth

## Updating from version 1
Replace app.js, style.css and index.html, retain your configured config.js, and publish the new database rules with your host UID. Old player registrations are not used. Reset placements before starting.
