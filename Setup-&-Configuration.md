# Setup & Configuration
This guide explains how to set up and configure BotOfTheSpecter for your Twitch channel in a clear, step-by-step manner.

## Prerequisites
* A valid Twitch account.
* A device with a stable internet connection to access the BotOfTheSpecter dashboard.

## Setup
1. Open the [Dashboard](https://dashboard.botofthespecter.com/).
2. Log in using your Twitch account credentials.
3. Assign moderation privileges to BotOfTheSpecter on your Twitch channel:
   - Navigate to your Twitch Streamer Dashboard.
   - Go to Community > Roles Manager.
   - Add BotOfTheSpecter as a moderator so it can send messages and manage chat.
4. Refresh the dashboard after assigning moderator privileges.
5. Click the **Run Bot** button.
   - Note: It may take a few minutes for the bot to connect. If it does not connect immediately, refresh the dashboard and click **Run Bot** again.

## Configuration
BotOfTheSpecter can be configured in two ways:
* **In Chat:** Use chat commands to adjust various settings once the bot is active.
* **Dashboard:** Manage settings via a user-friendly interface on the dashboard.

Before you start streaming, we recommend configuring the following options:

### Timed Messages
Set up timed messages by navigating to Dashboard -> Bot Functions -> Timed Chat Messages.

Timed messages work as follows:
* Message: The text the bot sends to chat.
* Interval: The number of minutes between messages (minimum 5 minutes, maximum 60 minutes).
* Chat Lines: The minimum number of chat messages required to trigger the timed message (minimum 5 messages).

For an existing timed message, you can:
* Change the interval.
* Adjust the required chat lines.
* Update the message text.
* Enable or disable the message (enabled means it will post; disabled means it will not).

To remove a timed message, select it and click "Remove Message".

### Bot Point System
Navigate to Dashboard -> Bot Functions -> Bot Point System to adjust chat game points. In the settings form you can:
* Rename your channel’s points (e.g., "SpecterBucks", "Coins").
* Set points earned per chat message.
* Define points for following the channel.
* Specify points for subscribing.
* Set points per cheer.
* Determine points per raid viewer (multiplied by the number of viewers joining during a raid).
* Apply a subscriber multiplier.
* Exclude certain users from earning points (by default, BotOfTheSpecter and your Twitch account are excluded).

### Custom Commands
Visit Dashboard -> Bot Functions -> Manage Custom Commands to create commands that trigger specific actions or messages in chat. Custom commands can use dynamic variables:
* `(count)`: Displays how many times a command has been used.
  - Example: "This command has been used (count) times." might display "This command has been used 5 times."
* `(user)` or `(author)`: Tags a user. If no user is tagged, it defaults to the user issuing the command.
  - Example: "(author) is saying that (user) is awesome!" might display "BotOfTheSpecter is saying that John is awesome!"
* `(daysuntil.DATE)`: Counts the days until a specified date.
  - Example: "There are (daysuntil.2025-12-25) days until Christmas." might show "There are 289 days until Christmas."

### Walkons
Walkons let you play an audio file when a user speaks in the chat for the first time each stream:
1. Upload an MP3 file. Ensure the filename matches the user’s username in lowercase.
2. Start your streaming software and enable the audio overlay for testing.
Configure Walkon Audio under Dashboard -> Bot Functions -> Walkon Audio.

### Sound Alerts
Configure sound alerts for channel point redemptions by going to Dashboard -> Bot Functions -> Sound Alerts.
Steps:
1. Upload your audio file by clicking "Upload MP3 Files" and selecting the appropriate channel point.
2. Confirm your Twitch rewards are created and synchronized with BotOfTheSpecter.
3. Sound alerts will play via Specter Overlays when a channel point is redeemed.
4. Ensure your streaming software is running with the audio overlay enabled for testing.

### Video Alerts
New in version 5.3, video alerts function like sound alerts but play a video:
1. Upload your video file by clicking "Upload MP4 Files" and linking it to the appropriate channel point.
2. Confirm your Twitch rewards are defined and synced.
3. Video alerts play through Specter Overlays when triggered by a redeemed channel point.
4. Enable your streaming software with the video overlay for testing.

### Built-in Commands
To adjust built-in commands, navigate to Dashboard -> Bot Settings -> Built-in Commands. This section includes commands such as:
* `!shoutout`
* `!lurk` and `!unlurk`
* `!clip`
* `!joke`
* `!translate`
Additionally, you can configure usage permissions (Everyone, Mods, VIPs, or various subscription tiers). It is recommended to restrict commands for adding, editing, and removing custom commands (`!addcommand`, `!editcommand`, `!removecommand`) to moderators only.

### Module Settings
Access specific module settings via Dashboard -> Bot Settings -> Module Settings. Here you can:
* Block certain joke categories using the Joke Blacklist (options include: Miscellaneous, Coding, Development, Halloween, Pun, NSFW, Religious, Political, Racist, Sexist, Dark, Explicit).
* Set up custom welcome messages for different user types using the (user) variable:
   - New Member: "(user) is new to the community; let's welcome them!"
   - Returning Member: "Welcome back, (user)!"
   - New VIP: "ATTENTION! A very important person has joined, welcome (user)!"
   - Returning VIP: "ATTENTION! Welcome back, (user)!"
   - New Mod: "MOD ON DUTY! Welcome, (user)! Your presence empowers the chat."
   - Returning Mod: "MOD ON DUTY! Welcome back, (user)! Your presence empowers the chat."
* Enable or disable welcome messages globally with a checkbox.
* (Coming soon) Configure Twitch Alerts for live notifications on key events.

### Chat Protection
Manage chat protection by navigating to Dashboard -> Bot Settings -> Chat Protection:
* Enable URL Blocking to control which URLs are shared.
* Whitelist specific links to bypass blocking.
* Blacklist links to automatically remove them from chat, which helps prevent spam or phishing attempts.

### Subathon Timer
Configure your Subathon Timer by visiting Dashboard -> Bot Functions -> Subathon Settings.
Key details:
* To add time manually, type: `!subathon addtime [minutes]` (e.g., `!subathon addtime 10` adds 10 minutes).
* Options include:
   - Starting Minutes: 60 (initial timer duration).
   - Cheer Add: 5 minutes per 100 bits.
   - Tier 1 Subscription: 10 minutes.
   - Tier 2 Subscription: 20 minutes.
   - Tier 3 Subscription: 30 minutes.

### Discord Bot Integration
Integrate Discord by navigating to Dashboard -> Bot Integrations -> Discord Bot.
Steps:
1. Link your Discord account to your BotOfTheSpecter account.
2. Once linked, access the integration settings.
3. Invite the Discord bot to your server using the provided invite link.
Webhook configuration options:
* Twitch Logs: Receives events such as new followers, cheers, subscriptions, and raids.
* Mod Logs: Monitors Twitch moderation actions (timeouts, bans).
* Live Notice: Notifies your Discord server when you go live.
Additionally, you can configure a voice channel to display your live status by providing:
* Live Channel ID (for the voice channel).
* Guild ID (Discord Server ID).
* Custom text for live ("I'm live on Twitch") and offline ("I'm offline on Twitch") statuses.

### Fourthwall Integration
To integrate Fourthwall for tracking purchases and donations, navigate to Dashboard -> Bot Integrations -> Fourthwall Integration.
Steps:
1. Log in to your Fourthwall admin dashboard.
2. Click **Settings** and then the **For developers** link.
3. Create a webhook using the URL:
   https://api.botofthespecter.com/fourthwall?api_key=YOUR_API_KEY
4. Select the desired events: Order placed, Gift purchase, Donation, Subscription purchased.

### Ko-Fi Integration
Integrate your Ko-Fi account for tracking donations by navigating to Dashboard -> Bot Integrations -> Ko-fi Integration.
Steps:
1. Log in to your Ko-Fi account.
2. Under **Stream Alerts**, click the three dots labeled **More**.
3. Choose the **API** option.
4. Enter the webhook URL:
   https://api.botofthespecter.com/kofi?api_key=YOUR_API_KEY
5. Click the **Update** button.

### Spotify Music Integration
Link your Spotify account by navigating to Dashboard -> Bot Integrations -> Link Spotify.
Request Access:
1. Send an email to admin@botofthespecter.com with your Spotify-associated email.
2. Include only your Twitch username.
3. The process is automated and typically completes within 24 hours.
4. If linking fails after 24 hours, contact support via the BotOfTheSpecter Discord server.
After successful linking, the dashboard will display:
"Spotify Connected! Your Spotify account is linked and ready to go. Rock on!"
Important:
* Restart the bot after a first-time setup to ensure recognition.
* If music commands are unresponsive, verify your connection on the Link Spotify page, relink if needed, and restart the bot.
Available Commands:
* `!song` – Display the current track.
* `!songrequest [song title] [artist]` or `!sr [song title] [artist]` – Request a song.

### Dashboard Profile
From the Dashboard -> Profile, you can view:
* Your join date on the BotOfTheSpecter platform.
* Your most recent login.
* Your channel's configured timezone.
* The location used for weather events (for the `!weather` command).
API Key Management:
* The API key is displayed on this page. It is required for API and Websocket integrations.
* If compromised, regenerate the key—but note that this will require restarting the Twitch Chat Bot, Discord Bot, and Stream Overlays.
Heart Rate Integration:
* If you use HypeRate.io, set up the Heart Rate Code here to enable the `!heartrate` command.
Storage Usage:
* Displays the total storage used by your uploaded files.
* Storage limits vary by subscription:
   - Standard: 2MB
   - Premium: 5MB, 10MB, or 20MB (depending on your tier)
For details on your premium status and features, visit Dashboard -> Premium.

This completes the setup and configuration guide for BotOfTheSpecter. If you require further assistance or encounter any issues, please visit our Discord server.