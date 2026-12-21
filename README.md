SmutPhone

A phone for Minecraft. SmutPhone puts a working smartphone in your hand — messaging, social apps, music, a camera, games, a full in-game economy and more — and it works across every server, like a utility mod.

Minecraft: 1.21.11 (Fabric)
Java: 21 or newer
Version: 6.1.0 (The Security Update)
Requirements

Required (the mod won't load without these):

Dependency	Notes
Minecraft	1.21.11
Fabric Loader	0.17.0 or newer
Fabric API	any recent build for 1.21.11
Java	21 or newer (most launchers ship this)

Strongly recommended:

MCEF Modern — https://modrinth.com/mod/mcef-modern
Do I need MCEF Modern?

MCEF Modern embeds a real Chromium browser inside Minecraft. SmutPhone uses it for the in-phone web browser and the in-phone YouTube player.

With MCEF Modern: Google, websites and YouTube videos load fully inside the phone.
Without it: SmutPhone still runs. The browser drops to a lite, text-only mode (real pages as text, links and images, DuckDuckGo search), and YouTube searches on the phone but opens the actual video in your computer's normal browser.

So it isn't mandatory for the mod to work, but it is required if you want proper Google and YouTube on the phone itself. MCEF Modern is Fabric-only, client-side, and supports 1.21.11, so it drops straight in next to SmutPhone. Install it like any other mod.

Which jar do I use?

SmutPhone 6.1.0 comes as two builds, both made by the SmutPhone Cloud setup:

SmutPhone-friends.jar — the public mod. This is the one you give to everyone.
SmutPhone-admin.jar — your build. It has everything the public one has, plus the Admin panel. Keep it to yourself; it is effectively the admin key.

Put one SmutPhone jar in your mods folder. Never run both at once, and remove any older SmutPhone jar.

How it works

SmutPhone connects every phone to SmutPhone Cloud, a small server the owner runs on their own PC. The cloud keeps the shared economy (Bank, stocks, crypto, casino, Blockbook) and the access list, so everything works no matter which Minecraft server you're actually playing on.

Access: the first time you open the phone it asks for one shared password. Type it once and the phone remembers it. The password is checked on the cloud and is never stored inside the jar.

Install (players)
Install Fabric Loader for Minecraft 1.21.11, plus Fabric API.
(Recommended) Download MCEF Modern and put it in your mods folder: https://modrinth.com/mod/mcef-modern
Put the SmutPhone-friends.jar you were given in your mods folder. Remove any other SmutPhone jar.
Launch the game and join any world or server.
Open the phone, type the password you were given, and press Unlock.

The bottom of the lock screen shows the version and which cloud you're connected to. If it says no cloud, the wrong jar is loaded.

Host setup (the person running SmutPhone Cloud)
Unzip the SmutPhone Cloud kit and run SETUP.bat.
Give it your address (localhost to test on your own PC first) and the shared password (defaults to H01LOW).
It builds both jars — SmutPhone-friends.jar and SmutPhone-admin.jar — stamped with your cloud's address and certificate.
Run start-cloud.bat and leave it open whenever people want to use their phones.
For friends to reach you, forward TCP port 25599 on your router, or use a tunnel such as playit.gg and re-run SETUP.bat with the address it gives you.

Keep cloud.properties, relay.p12 and start-cloud.bat private. If the admin jar ever leaks, re-run SETUP.bat (it makes a fresh admin secret) and hand out the new jars.

Admin panel (admin build only)

Open the Admin app on the home screen, or Settings → About → Open Admin Panel. You'll see everyone who has used the mod, with who's online. Tap a player to:

Pause — their phone stops working; money and data are kept.
Ban — revokes access; money and data are still kept.
Restore — puts them back to normal.

Changes take effect instantly.

What's on the phone
Money: Bank, Stocks, Crypto (trading + idle mining), a Casino (blackjack, roulette, slots, coinflip, crash), and Blockbook listings and auctions.
Social & media: Blockbook, InstaCraft, BlickBlock, B, Snapblock, Blunder, Twitchcraft streaming, Blockify music, a camera with filters and selfie poses, and a Studio photo editor.
Games: Chess, Blockemon GO, Tower Defense, Among the Miners and a stack of arcade games with leaderboards.
Utilities: Messages, Contacts, FaceTime, Notes, Team, the browser and YouTube (see MCEF Modern above), Settings with Focus modes, themes and customisation.

See the full changelog for everything added in each version.

Credits
cpaik — creator of SmutPhone
Mistright — contributor
NebulaYT_ — PocketPhone, the phone mod SmutPhone is built on
Claude Opus 5.5 — code
GPT Astra — code
Emoji art: Twemoji by Twitter, Inc. and contributors (CC-BY 4.0)
MCEF Modern by DimasKama (https://modrinth.com/mod/mcef-modern), used as an optional library for the in-phone browser.
Notes
Everyone should be on the same SmutPhone version, and the cloud must be running for phones to work.
Music isn't bundled — add your own songs through Blockify's Folder button.
