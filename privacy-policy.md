# Paintbox Privacy Policy

**Working draft — review it against the live app and services before making it public.**

- Developer: **MoNo Studios**
- Publisher: **MoNoKitty**
- Privacy/support email: **brayden452861@gmail.com**
- Intended age group: **Meta Children category (ages 10–12)**
- Store content rating: **ESRB Everyone**
- Last updated: December 7, 2026

## Who this policy covers

This policy covers the Paintbox VR application and its online features, including multiplayer rooms, voice chat, published worlds, moderation, model search, and update checks. It applies to the PC and Meta Quest builds. Paintbox is developed by MoNo Studios and published by MoNoKitty.

## Data Paintbox processes

Paintbox can work locally. Online features send some information over the network so rooms, shared worlds, and moderation can work.

### Saved on your device

- Your chosen player name, a random persistent player ID, settings, and local world saves.
- Avatar/model files and other content you download or choose to use.
- If you choose Sketchfab downloads, your Sketchfab API token is saved in the app's local data and sent to Sketchfab when you request a model download.

### Multiplayer

When you play online, Paintbox sends your display name and persistent player ID, live head and hand position/orientation, hand movement, avatar information, and gameplay changes such as object movement, paint, and shared world state. This lets other players see and interact with you in the room.

Room services also receive details such as the room code, room/world name, host name and ID, player list and IDs, player count, game mode, and whether the room is public. Network connection information, including local and public IP addresses, may be used to discover or connect players. Direct peer connections can make an IP address visible to other participants or their network path.

### Microphone and voice chat

The current game defaults its microphone setting to on and requests microphone permission on Android. While you are hosting or joining an online room with the mic enabled, Paintbox detects speech activity and sends short audio chunks to the other players. The inspected game code does not save voice as recordings. Voice chat is not sent while you are offline. You can turn the mic off in the game's Online settings or revoke microphone permission in your device settings.

### Published worlds and reports

- If you publish a world, Paintbox sends its title, description, author/display name, preview image, world data, and model files used in it. Public worlds can be viewed and downloaded by other players.
- If you send a moderation report, it may include the category, target/player/world/server name or ID, your display name and player ID, the room code, reason, and details you enter. The moderation service also receives your IP address for abuse prevention and stores it with the report.
- For moderation and ban checks, the app sends room and player-list details to the moderation service while you host a room. It also checks whether a player ID or room has been banned or closed.

### Optional online services

- Sketchfab receives model search terms when you search its library. If you download a model, Sketchfab processes the request and your API token.
- Paintbox checks GitHub for update information and may download updates from the Paintbox update repository.
- Paintbox contacts a public IP lookup service and Google's STUN service to help establish online connections.

This list reflects the current project code reviewed for this draft. Future builds may add or change data flows; this policy should be updated with the app.

## How data is used

Paintbox uses the information above to save your local settings and worlds, connect players, show your avatar and actions, transmit voice chat, host and share worlds, process safety reports, apply moderation decisions, search/download models you request, and check for game updates.

The publisher confirms that Paintbox has no ads. The project code reviewed did not show an in-game analytics SDK.

## Who receives data

- **Other players:** People in your room receive the name, avatar, live pose, voice (when enabled), and shared gameplay/world information needed for the session.
- **World and moderation services:** Paintbox uses Cloudflare Worker endpoints to host published worlds and support reports, room moderation, and bans. The moderation worker stores report and ban information in a database.
- **Lobby brokers:** Online room discovery and relay use public MQTT brokers operated by EMQX, HiveMQ, or Mosquitto. Native builds use plain MQTT/TCP for this lobby connection; browser builds use secure WebSockets.
- **Optional providers:** Sketchfab handles model searches/downloads, GitHub hosts update files, and Google provides the STUN service used to help connect players.
- **Meta:** Meta processes information under its own platform policies when you use a Meta Quest device or Meta services.

Paintbox's current multiplayer code does not provide end-to-end encryption. Room and gameplay traffic may travel directly between players or through a lobby relay. Avoid sharing sensitive information in voice chat or a room.

Published worlds are visible to other users. Other players may keep copies or screenshots after a world is unpublished, and third-party providers process network requests under their own policies.

## Storage and retention

- Local settings, IDs, saves, and downloaded files remain on your device until you delete them or clear/uninstall Paintbox.
- Published worlds are intended to stay available until the owner removes them or the service operator removes them. The game project does not include the world-service implementation, so its deletion timing and backup retention period have not been verified.
- The moderation worker stores reports and ban records in its database without automatic expiry. Closing a report changes its status but does not delete it; expired bans may also remain stored.
- Room listings are updated while a host is online. Stale listing cleanup is handled by the moderation service.

Network providers may also keep connection logs under their own retention policies.

## Your choices and deletion requests

- Play offline to avoid multiplayer voice, pose sharing, and room discovery.
- Turn off your microphone in Online settings or revoke the app's microphone permission in device settings.
- Unpublish a world from the app's world controls. This does not remove copies other players already downloaded.
- Delete local app data or uninstall Paintbox to remove locally saved settings, profile ID, and saves.

To ask for deletion or access to information held by Paintbox, contact **brayden452861@gmail.com**. Include your player name and, if available, your player ID and the world/report involved. Do not send a password or payment details. The game does not currently provide an in-app account deletion request.

## Children's privacy

Paintbox is intended primarily for children ages 10–12. The game code reviewed does not implement age verification or parental consent inside Paintbox; the publisher says parental approval is handled through an external process. Online play can process display names, persistent player IDs, voice, head/hand pose, and game state as described above. Parents or guardians can contact **brayden452861@gmail.com** with privacy or deletion requests.

## Changes to this policy

When Paintbox's data practices change, the publisher should update this page and the policy link in the app listing. The date at the top will show when this policy was last revised.

## Contact

- **Developer:** MoNo Studios
- **Publisher:** MoNoKitty
- **Privacy contact:** brayden452861@gmail.com
