# Asylum Companion

An unofficial Android companion app for Last Asylum. It is not made or endorsed by the game's developer.

## Install

**Updating from 0.3.0 or earlier:** uninstall the old app once before installing. You will need to sign in and enter your tracker key again.

1. On your Android phone (Android 8 or later), open the [latest release](../../releases/latest) and download `asylum-companion.apk`.
2. Open the file. If Android asks, allow your browser to install apps, then tap **Install**.
3. Open the app and sign in with Google.

This is a test build, so Android may warn that it comes from an unknown developer.

## What's new in 0.9.0

- Reminders to shield before Saturday's raid day and Kingdom War.

**Updating from 0.6.0 or later:** the app finds this version itself. Tap **Update**.

**Updating from 0.5.0 or earlier:** install 0.9.0 by hand, over the top of the old app. Later versions are found for you.

## How to use

### Joining your alliance

1. Sign in with Google.
2. If an admin has invited your address, tap **Join**.
3. If not, type your in-game name and tap **Ask to join**.
4. Wait for an admin to approve. The alliance opens by itself once they do.

You can cancel your request while it is waiting. Admins see your name and email address.

### The player list

- Shows the players in your alliance's tracked alliances. Each alliance is updated about hourly, or every half hour while someone is watching it.
- Search by name, or filter by **Targets**, **Watching**, shield state, alliance tag or title.
- Sort by **Strongest**, **Weakest**, **Nearest** or **Latest scan**. **Nearest** needs your base: tap **⋮**, then **My base**.
- **Share list** sends what you see to your alliance chat.
- A watched or marked player marked **Not refreshing** is in an alliance nobody tracks. Track it to keep them up to date.
- A shield reading is only as good as its age. Check how old it is before you act on it.

### Player pages

- See location, shield, squads, notes and history.
- **Copy** puts the coordinates on the clipboard. **Share to alliance chat** sends them on.
- Seen something in game? Tap **Report shield**, then **Shielded** or **Not shielded**.
- Mark a player's rank, or mark them as a target. Everyone in the alliance sees it.

### War targets

1. Tap **War targets**.
2. Pick the enemy alliances.
3. The list shows who is worth hitting. Players without a shield check in the last 6 hours are left off.
4. To start collecting an alliance nobody tracks yet, tap **Track this alliance**. This needs a working tracker key.
5. Admins can mark up to two tracked alliances as attack targets, to collect their squads and shields.

With your own tracker key you can also look up any alliance on the spot.

### Alerts

- **One player:** open their page and turn on **Watch**. You are told if they have no shield or have moved. Up to 20 players.
- **Enemy alliances:** on **War targets**, pick them and turn on **Alert me when their shields drop**.
- Alerts only work for players in tracked alliances. Allow notifications for the app.

### War-day reminders

- The app reminds alliance members to shield on Friday at 21:00 UTC and again on Saturday at 05:00 UTC.
- They are on unless you turn them off: tap **⋮** on the player list, then **War-day reminders**.
- Allow notifications for the app.

### Your tracker key

1. Open [lastasylumtracker.com](https://lastasylumtracker.com) and tap **Login with Patreon**. A free Patreon account is enough.
2. Open **API keys** and create your key.
3. Copy it. It starts with `lap_`.
4. In the app, open **My tracker key** and paste it.

Never share your key or paste it into chat.

- **Members:** the key is stored encrypted and other members can't read it. The person who runs the app's sync server can, and it is used to fetch data the alliance tracks.
- **Everyone else:** the key stays on your phone and is only sent to the tracker.

### Without an alliance

Tap **Browse and search** to look up servers, alliances and players with your own tracker key.

### For admins

- Open **⋮**, then **Admin**. A number on **⋮** means people are asking to join.
- Check the name and email address before you tap **Approve**. Anyone can type any name.
- You can also invite someone by the email address of their Google account.
- Removing a member ends their access straight away.
- Tracked alliances are set under **My tracker key** or in **War targets**, up to 8 of them.

## Privacy and game rules

The game's terms ban bots, scrapers and collecting information about other players, including their locations. Using tracker data could put your game account at risk.
