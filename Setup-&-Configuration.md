# Setup & Configuration
This page will guide you through the process of setting up and configuring BotOftheSpecter for your Twitch Channel.

## Prerequisites
Before you begin, make sure you have the following:
*   **A Twitch Account:** You will need a Twitch account to use BotOfTheSpecter with your channel.
*   **Internet Access:**  A device with internet access is required to access the BotOfTheSpecter dashboard and manage your bot settings.


## Setup
Follow these steps to set up BotOfTheSpecter:

1.  **Access the Dashboard:** Go to the [BotOfTheSpecter Dashboard](https://dashboard.botofthespecter.com/) in your web browser.
2.  **Log in with Twitch:**  Log in to the dashboard using your Twitch account credentials.
3.  **Mod BotOfTheSpecter:**  Grant BotOfTheSpecter moderator permissions in your Twitch channel. This is essential for the bot to send messages and manage chat effectively.
    *   To mod the bot, navigate to your Twitch Streamer Dashboard, then go to **Community** > **Roles Manager**. Add "BotOfTheSpecter" as a moderator.
4.  **Refresh Dashboard:** After you have modded BotOfTheSpecter, refresh the dashboard page.
5.  **Run the Bot:** Click the **Run Bot** button on the dashboard to activate the bot for your channel.

    *   **Note:** It may take a few minutes for the bot to connect to your Twitch channel.
    *   **Troubleshooting:** If the bot does not connect after a few minutes, refresh the dashboard and click **Run Bot** again.


## Configuration
BotOfTheSpecter offers flexible configuration options:

*   **In-Chat Commands:**  Once the bot is active in your channel, you can use chat commands to adjust many settings directly in Twitch chat.
*   **Dashboard Interface:** The dashboard provides a graphical user interface for managing all bot settings in a more visual and organized way.

It is recommended to complete the following configurations before your first stream to ensure BotOfTheSpecter is set up to your preferences.

### Timed Messages
Setting up timed messages is a useful first step to automate engagement in your chat.

To configure timed messages:

1.  Navigate to the dashboard: **Dashboard** -> **Bot Functions** -> **Timed Chat Messages**.

Timed messages function based on the following parameters:

*   **Message:**  Enter the text you want the bot to send to your chat.
*   **Interval:** Set the time interval between each message in minutes (between 5 and 60 minutes).
*   **Chat Lines:**  Specify the minimum number of chat messages that must be sent in your chat before the timed message is triggered. The minimum is 5 chat messages.

**Editing Timed Messages:**

To modify an existing timed message:

*   **Interval:** Change the time interval between messages.
*   **Chat Lines:** Adjust the required number of chat messages before triggering.
*   **Message:** Modify the message text.
*   **Enable/Disable:** Toggle the message on or off. "Enable" will post the message, and "Disable" will prevent it from being posted.

**Removing Timed Messages:**

To delete a timed message entirely, select the message from the list and click the **Remove Message** button.


### Bot Point System
BotOfTheSpecter includes an internal point system that can be used for chat games and engagement.

To configure the point system:

1.  Navigate to the dashboard: **Dashboard** -> **Bot Functions** -> **Bot Point System**.
2.  Click the **Settings** button on the Bot Point System page. This will open the settings form.

In the settings form, you can customize the following:

*   **Points Name:**  Define the name for your channel's points (e.g., "SpecterBucks," "Coins," "Gems"). This is the name viewers will see and use.
*   **Points per Chat Message:**  Set the number of points viewers earn for sending messages in chat. Rewarding chat activity encourages interaction.
*   **Points for Following:**  Specify the points awarded to users when they follow your channel. This can incentivize follows.
*   **Points for Subscribing:**  Determine the points given to viewers when they subscribe to your channel.  Subscribers are highly engaged viewers and can be rewarded accordingly.
*   **Points per Cheer:**  Configure points earned for each cheer (using bits) sent in chat.  This rewards viewers who support with bits.
*   **Points per Raid Viewer:**  Set the points awarded per viewer joining your channel during a raid.  For example, if a raid brings 12 viewers, each point value is multiplied by 12.  *(e.g., if set to 10 points, the raider earns 120 points in total).*
*   **Subscriber Multiplier:**  Apply a multiplier to all point earnings for subscribers. This boosts the points earned by subscribers, giving them an extra perk.
*   **Excluded Users:**  List any users who should not earn points in your channel. By default, "BotOfTheSpecter" and your Twitch account are excluded. This is because the bot itself doesn't need points, and as the streamer, you have unlimited control.


### Custom Commands
Custom commands allow you to expand BotOfTheSpecter's functionality by creating unique chat commands that trigger specific messages or actions.

To manage custom commands:

1.  Navigate to the dashboard: **Dashboard** -> **Bot Functions** -> **Manage Custom Commands**.

Custom commands can be used for a variety of purposes, such as providing information, responding to common questions, or engaging with your viewers in creative ways. For example, you can create a `!youtube` command that instantly shares a link to your YouTube channel in chat.

**Custom Command Variables:**

BotOfTheSpecter supports variables within custom commands, allowing for dynamic responses. Here are a few examples:

*   **(count):**  Displays the number of times a specific command has been used. This tracks usage for each individual custom command.

    *   **Example:**
        *   **Command Response:** `This command has been used (count) times.`
        *   **Twitch Chat Output** (after the command has been used 5 times): `"This command has been used 5 times."`

*   **(user) | (author):**  Allows you to mention a user in the command's response. `(user)` will tag the mentioned user if someone is tagged when using the command. If no user is tagged, it defaults to tagging the command issuer.  `(author)` will always tag the user who issued the command, regardless of whether someone else is mentioned.

    *   **Example:**
        *   **Command Response:** `(author) is saying that (user) is awesome!`
        *   **Twitch Chat Output** (if user "John" uses the command without tagging anyone): `"BotOfTheSpecter is saying that BotOfTheSpecter is awesome!"` *(In this case (user) defaults to the author)*
        *   **Twitch Chat Output** (if user "BotOfTheSpecter" types: `!(command name) John`): `"BotOfTheSpecter is saying that John is awesome!"`

*   **(daysuntil.DATE):** Calculates and displays the number of days until a specific date. Use the format YYYY-MM-DD for the date.

    *   **Example:**
        *   **Command Response:** `There are (daysuntil.2025-12-25) days until Christmas.`
        *   **Twitch Chat Output:** `"There are 289 days until Christmas."` (This number will dynamically update as the date approaches).


### Walk-on Audio (Walkons)
Walk-on Audio, also known as "Walkons," is a unique feature that plays a custom audio clip when a viewer speaks in chat for the first time during a stream.

To set up Walk-on Audio:

1.  **Upload Audio File:** Go to **Dashboard** -> **Bot Functions** -> **Walkon Audio**. Upload your MP3 audio file.  **Important:** The filename of the MP3 file must exactly match the viewer's lowercase Twitch username.
2.  **Enable Overlay:** Ensure your streaming software is running and the BotOfTheSpecter overlay with audio enabled is active before testing.

**Note:** Walk-on Audio is triggered only once per viewer per stream session, on their first chat message.


### Sound Alerts
Sound Alerts allow viewers to trigger custom sounds during your stream by redeeming Twitch Channel Points.

To set up Channel Point Sound Alerts:

1.  **Upload Audio File:** Navigate to **Dashboard** -> **Bot Functions** -> **Sound Alerts**. Click **'Upload MP3 Files'** and select the audio file you wish to use.  Then, choose the specific Twitch Channel Point reward that will trigger this sound.
2.  **Sync Twitch Rewards:** Ensure that you have already created the corresponding Channel Point rewards on your Twitch channel and synced them with BotOfTheSpecter. This ensures your rewards appear in the dropdown list during setup.
3.  **Enable Overlay:** Sound alerts are played through the BotOfTheSpecter overlay. Make sure your streaming software is running and the overlay with audio is enabled before testing.
4.  **Test Sound Alerts:** Trigger the Channel Point reward in your Twitch chat to test if the sound alert plays correctly through the overlay.


### Video Alerts
Similar to Sound Alerts, Video Alerts allow viewers to trigger custom video clips during your stream using Twitch Channel Points. This feature requires BotOfTheSpecter Version 5.3 or later.

To set up Channel Point Video Alerts:

1.  **Upload Video File:** Go to **Dashboard** -> **Bot Functions** -> **Video Alerts**. Click **'Upload MP4 Files'** and upload your video file.  Then, select the Twitch Channel Point reward that should trigger this video alert.
2.  **Sync Twitch Rewards:**  Ensure that you have created the corresponding Channel Point rewards on your Twitch channel and synced them with BotOfTheSpecter. This is necessary for your rewards to be selectable in the setup dropdown.
3.  **Enable Overlay:** Video alerts, like sound alerts, play through the BotOfTheSpecter overlay.  Ensure your streaming software is running and the overlay with video enabled is active before testing.
4.  **Test Video Alerts:** Redeem the configured Channel Point reward in your Twitch chat to test if the video alert plays correctly through the overlay.


### Built-in Commands
BotOfTheSpecter comes with a set of pre-programmed, built-in commands that you can configure and use immediately.

To view and manage built-in commands:

1.  Navigate to the dashboard: **Dashboard** -> **Bot Settings** -> **Built-in Commands**.

This page displays a list of all available built-in commands.

**Examples of Built-in Commands:**

*   `!shoutout`: A versatile command for giving shoutouts to other Twitch channels.
*   `!lurk` & `!unlurk`:  Commands for viewers to indicate they are lurking (watching without actively chatting) or returning from lurking.
*   `!clip`:  Creates Twitch clips of your live stream.
*   `!joke`:  Tells a random joke in chat.
*   `!translate`: Translates text from one language to another.

**Permissions and Usage Levels:**

For each built-in command, you can adjust the permission level, controlling who is authorized to use it. The available permission levels are:

*   **Everyone:** All viewers can use the command.
*   **Mods:** Only moderators can use the command.
*   **VIPs:** Only VIPs and moderators can use the command.
*   **All Subscribers:** All subscribers, VIPs, and moderators can use the command.
*   **Tier 1 Subscribers:** Tier 1 subscribers, VIPs, and moderators can use the command.
*   **Tier 2 Subscribers:** Tier 2 subscribers, VIPs, and moderators can use the command.
*   **Tier 3 Subscribers:** Tier 3 subscribers, VIPs, and moderators can use the command.

These permission settings allow you to tailor command access based on user roles and channel needs. For example, you might set `!shoutout` to "Mods only" to ensure shoutouts are controlled, while keeping `!lurk` available to "Everyone."  As another example, the streamer "gfaUnDead" might set `!songrequest` to "All Subscribers" as a subscriber perk.

**Important Recommendation:**

It is highly recommended to restrict the following commands to "Mods only":  `!addcommand`, `!editcommand`, and `!removecommand`.  These commands manage custom commands and should be protected to prevent unauthorized modification of your bot's functionality.

**Live Updates:**

Changes to built-in command permissions are applied instantly. Once you modify a setting, it is immediately active.


### Module Settings
Module Settings allow you to further refine specific BotOfTheSpecter features to match your channel's personality and moderation preferences.

To access Module Settings:

1.  Navigate to the dashboard: **Dashboard** -> **Bot Settings** -> **Module Settings**.

On the Module Settings page, you can configure the following:

*   **Joke Blacklist:**  Control the categories of jokes that the `!joke` command will use. This feature helps ensure that jokes are always appropriate for your community.

    You can select one or more of the following categories to block:

    *   Miscellaneous
    *   Coding
    *   Development
    *   Halloween
    *   Pun
    *   NSFW (Not Safe For Work)
    *   Religious
    *   Political
    *   Racist
    *   Sexist
    *   Dark
    *   Explicit

    Any category you select will be excluded when the `!joke` command is used, ensuring the bot only tells jokes from allowed categories.

*   **Custom Welcome Messages:** Personalize the welcome messages that BotOfTheSpecter sends when viewers join your chat.  Custom welcome messages can enhance community feel.

    You can customize welcome messages for different types of users:

    > **Tip:**  Use the `(user)` variable within your welcome messages. It will automatically be replaced with the username of the viewer joining the chat.

    *   **Default New Member Welcome Message:**  *(Example: `(user) is new to the community, let's give them a warm welcome!`)*
    *   **Default Returning Member Welcome Message:** *(Example: `Welcome back (user), glad to see you again!`)*
    *   **Default New VIP Welcome Message:** *(Example: `ATTENTION! A very important person has entered the chat, welcome (user)`)*
    *   **Default Returning VIP Welcome Message:** *(Example: `ATTENTION! A very important person has entered the chat, welcome (user)`)*
    *   **Default New Mod Welcome Message:** *(Example: `MOD ON DUTY! Welcome in (user), the power of the sword has increased!`)*
    *   **Default Returning Mod Welcome Message:** *(Example: `MOD ON DUTY! Welcome in (user), the power of the sword has increased!`)*

    **Enable Welcome Messages:**  Use the **'Enable welcome messages'** checkbox to globally turn welcome messages on or off. When enabled, the appropriate welcome message will be posted when users join. When disabled, no welcome messages will be sent, regardless of user type.

*   **Twitch Alerts (Coming Soon):**  *Configuration for Twitch notification alerts will be added in a future update.*

    *Twitch Alerts will allow you to set up automatic audio notifications for key Twitch events, enhancing stream engagement:*

    *   **Followers:** Play a sound when someone follows your channel.
    *   **Cheers:** Play a sound when someone cheers with bits.
    *   **Subscriptions:** Play a sound when someone subscribes.
    *   **Raids:** Play a sound when someone raids your channel.

    *Unlike Sound Alerts (triggered by Channel Point redemptions), Twitch Alerts will automatically play whenever these Twitch events occur, providing consistent audio feedback for important stream moments.*


### Chat Protection
Chat Protection settings help you manage and filter content shared in your Twitch chat, maintaining a safe and positive environment.

To configure Chat Protection:

1.  Navigate to the dashboard: **Dashboard** -> **Bot Settings** -> **Chat Protection**.

On the Chat Protection page, you can manage the following:

*   **Enable URL Blocking:**  Activate this setting to control the sharing of URLs in your chat. When enabled, you can use whitelists and blacklists to manage allowed and blocked links.

*   **Whitelist Links:**  Create a list of URLs that are always permitted in your chat, even if URL Blocking is enabled. Whitelisted links bypass any URL blocking rules, ensuring that trusted sources or specific links are never blocked.

    *This feature is useful for consistently allowing links to essential resources, such as community guidelines, your website, or approved external platforms, while still maintaining general link control.*

*   **Blacklist Links:**  Create a list of URLs that are permanently prohibited in your chat. Any blacklisted link will be automatically detected and removed by BotOfTheSpecter.

    *Blacklisting is essential for automatically blocking spam, malicious links, or inappropriate content, helping to prevent phishing, unwanted advertisements, and disruptive behavior in your chat. Regularly maintaining your blacklist improves chat safety and community experience.*


### Subathon Timer
The Subathon Timer is a countdown timer that visually tracks a subathon event and extends the timer based on viewer interactions.

To set up the Subathon Timer:

1.  Navigate to the dashboard: **Dashboard** -> **Bot Functions** -> **Subathon Settings**.

**Feature Update Notice:**

*The donation feature for automatically adding time to the subathon timer is currently being improved. In the meantime, you can manually add time using the following chat command:*

*   `!subathon addtime [minutes]`  *(Example: `!subathon addtime 10` will add 10 minutes)*

*We will announce when the automatic donation feature is fully functional. Thank you for your understanding.*

**Configuration Options:**

*   **Starting Minutes:** `60` *(Default)*
    *   Set the initial countdown duration for your subathon, in minutes. When you start the timer, it will begin counting down from this value.
*   **Cheer Add:** `5` *(Default)*
    *   Specify the number of minutes added to the timer for every 100 bits cheered. *For example, with the default of 5, every 100 bits adds 5 minutes to the timer.*
*   **Tier 1 Subscription:** `10` *(Default)*
    *   Set the number of minutes added for each Tier 1 subscription.
*   **Tier 2 Subscription:** `20` *(Default)*
    *   Set the minutes added for each Tier 2 subscription.
*   **Tier 3 Subscription:** `30` *(Default)*
    *   Set the minutes added for each Tier 3 subscription.


### Discord Bot Integration
BotOfTheSpecter offers Discord integration, allowing you to connect your Twitch channel with your Discord server for enhanced community engagement and moderation.

To set up Discord Integration:

1.  Navigate to the dashboard: **Dashboard** -> **Bot Integrations** -> **Discord Bot**.

**Setup Process:**

1.  **Link Discord Account:**  First, link your personal Discord account to your BotOfTheSpecter account on the website.
2.  **Access Integration Settings:** After linking your account, the Discord integration settings page will become accessible.
3.  **Invite Discord Bot:** If you manage a Discord server, invite the BotOfTheSpecter Discord bot to your server using the provided invitation link on the settings page.

**Webhook Configuration:**

Once the BotOfTheSpecter Discord bot is in your server, you can configure webhooks to receive notifications from your Twitch channel. You can set up three separate webhook URLs for different types of logs (each webhook requires a unique URL):

*   **Twitch Logs Webhook:**  This webhook posts real-time updates from your Twitch channel to a designated Discord channel. Events include:
    *   New Followers
    *   Cheers (Bits)
    *   Subscriptions
    *   Raids

*   **Mod Logs Webhook:** This webhook tracks moderation actions performed by BotOfTheSpecter in your Twitch chat, sending logs to a Discord channel.  Events include:
    *   Timeouts
    *   Bans

*   **Live Notice Webhook:**  This webhook sends an automatic notification to a Discord channel whenever you go live on Twitch. This helps to inform your Discord community that your stream has started.

These integrations help bridge your Twitch and Discord communities, keeping your Discord members informed about your stream activity and providing valuable moderation logs within Discord.

**Discord Voice Channel Status:**

You can also configure a Discord voice channel to dynamically display your Twitch live status. This allows server members to quickly see if you are currently streaming.

*   **Live Channel ID:** Enter the Channel ID of the specific Discord voice channel you wish to use as your live status indicator. This voice channel's name will be automatically updated to reflect your online/offline status. *(To find a Channel ID, you need to enable Developer Mode in Discord settings)*.
*   **Guild ID:** Enter your Discord Server's Guild ID. This identifies your Discord server to BotOfTheSpecter. *(To find your Guild ID, you need to enable Developer Mode in Discord settings)*.

**Customize Voice Channel Text:**

You can customize the text displayed in the voice channel name to indicate your stream status:

*   **Online Text:** Enter the text to display when you are live on Twitch. *(Example: "🟢 LIVE on Twitch")*
*   **Offline Text:** Enter the text to display when you are offline. *(Example: "🔴 Offline on Twitch")*

With this feature, the designated Discord voice channel will act as a live status indicator, showing your "Online Text" with a green dot when you are live and your "Offline Text" with a red dot when you are offline. This provides a clear visual status for your Discord community.


### Fourthwall Integration
BotOfTheSpecter integrates with Fourthwall to track purchases and donations made through your Fourthwall merch store, allowing you to acknowledge supporters and trigger in-stream events.

To set up Fourthwall Integration:

1.  Navigate to the dashboard: **Dashboard** -> **Bot Integrations** -> **Fourthwall Integration**.

**Setup Steps:**

1.  **Log in to Fourthwall:** Go to your Fourthwall admin dashboard and log in.
2.  **Access Settings:** In the Fourthwall admin dashboard, find and click **Settings** in the left-hand menu.
3.  **Developer Settings:** On the Site Settings page, locate and click the **'For developers'** link.
4.  **Create Webhook:** In the webhooks section, click the **'Create webhook'** button.
5.  **Enter Webhook URL:** In the **URL** field, paste the following URL:
    `https://api.botofthespecter.com/fourthwall?api_key=`
    **Important:**  Append your BotOfTheSpecter API key to the end of this URL. You can find your API key on the Profile page of the BotOfTheSpecter dashboard. *Ensure the complete URL looks like:  `https://api.botofthespecter.com/fourthwall?api_key=YOUR_API_KEY` (replace `YOUR_API_KEY` with your actual API key).*
6.  **Select Events:** From the **'Add Event'** list, choose the Fourthwall events you want to track and trigger actions in BotOfTheSpecter. You can select any or all of the following:
    *   Order placed
    *   Gift purchase
    *   Donation
    *   Subscription purchased

**Integration Complete:**

Once you have completed these steps, your Fourthwall account is successfully integrated with BotOfTheSpecter. BotOfTheSpecter will now receive notifications from Fourthwall for the events you selected, enabling you to track sales and donations and potentially trigger alerts or commands in your Twitch chat based on these events (feature configuration may be required in other sections of the BotOfTheSpecter dashboard depending on desired actions).


### Ko-Fi Integration
BotOfTheSpecter can integrate with your Ko-Fi account to track donations and viewer support made through your Ko-Fi page.

To set up Ko-Fi Integration:

1.  Navigate to the dashboard: **Dashboard** -> **Bot Integrations** -> **Ko-fi Integration**.

**Setup Steps:**

1.  **Log in to Ko-Fi:**  Go to your Ko-Fi account and log in.
2.  **Access Stream Alerts Settings:** Once logged in, on the Ko-Fi manage page, locate **'Stream Alerts'** in the left-hand menu. Click the three dots (**)More** icon) next to "Stream Alerts".
3.  **Open API Settings:** In the "More" dropdown menu, click the **'API'** option.
4.  **Enter Webhook URL:**  In the **'webhook URL'** field, paste the following URL:
    `https://api.botofthespecter.com/kofi?api_key=`
    **Important:** Append your BotOfTheSpecter API key to the end of this URL. You can find your API key on the Profile page of the BotOfTheSpecter dashboard. *Ensure the complete URL looks like: `https://api.botofthespecter.com/kofi?api_key=YOUR_API_KEY` (replace `YOUR_API_KEY` with your actual API key).*
5.  **Update Ko-Fi Settings:** After entering the webhook URL with your API key, click the **'Update'** button on the Ko-Fi page to save the integration settings.

**Integration Complete:**

Your Ko-Fi account is now integrated with BotOfTheSpecter.  BotOfTheSpecter will now receive donation notifications from Ko-Fi, allowing you to track and potentially trigger in-stream actions based on Ko-Fi donations (feature configuration may be required in other sections of the BotOfTheSpecter dashboard depending on desired actions).


### Spotify Music Integration
BotOfTheSpecter offers Spotify integration, allowing you to display currently playing music and enable song requests in your Twitch chat.

To set up Spotify Integration:

1.  Navigate to the dashboard: **Dashboard** -> **Bot Integrations** -> **Link Spotify**.

**Spotify Access Request Process:**

*Due to limitations with the Spotify API, BotOfTheSpecter can only support a limited number of connected Spotify accounts (currently 25 slots total). The 'Link Spotify' page on the dashboard will display the number of available slots.*

To request Spotify integration access:

1.  **Send Access Request Email:** Email `admin@botofthespecter.com` using the email address associated with your Spotify account.
2.  **Include Twitch Username:** In the email body, only include your Twitch username.
3.  **Automated Processing:** The access request process is automated and usually takes less than 24 hours.
4.  **Support:** If you are unable to link your account after 24 hours, please contact support via the BotOfTheSpecter Discord server.

**Successful Linking Confirmation:**

Once your Spotify account is successfully linked, you will see a confirmation message on the 'Link Spotify' page:

> *"Spotify Connected! Your Spotify account is linked and ready to go. Rock on!"*

**Post-Linking Steps:**

1.  **Restart Bot (First-Time Link):** If this is your first time linking your Spotify account, you must restart the BotOfTheSpecter bot for the connection to be recognized.
2.  **Troubleshooting Connection:** If the bot does not respond to music commands after linking, revisit the 'Link Spotify' page on the dashboard to ensure you are still connected. If the connection is lost, relink your account and restart the bot.

**Available Music Commands:**

*   `!song`: Displays the currently playing song from your Spotify account in chat.
*   `!songrequest [song title] [artist]` or `!sr [song title] [artist]`: Allows viewers to request songs to be added to your Spotify queue.
    *   *Example: `!songrequest Stick Season Noah Kahan`*


### Dashboard Profile
The Dashboard Profile section allows you to manage your BotOfTheSpecter account settings and access important account information.

To access your profile settings:

1.  Navigate to the dashboard: **Dashboard** -> **Profile**.

**Account Information:**

On the Profile page, you can view the following account details:

*   **Join Date:** The date when you registered with the BotOfTheSpecter platform.
*   **Last Login:**  The date and time of your most recent dashboard login.
*   **Channel Timezone:** The timezone configured for your Twitch channel. This is used for time-sensitive bot features and commands.
*   **Weather Location:** The location set for weather-related commands (like `!weather`).

**API Key Management:**

Your unique API key is displayed on this page. This key is essential for all BotOfTheSpecter integrations, including API access, Websocket server connections, and integrations with other platforms.

> **⚠️ Warning: API Key Regeneration:**  If you believe your API key has been compromised, you can regenerate it on this page. **Important:** Regenerating your API key will require a full restart of all BotOfTheSpecter components, including the Twitch Chat Bot, Discord Bot, and Stream Overlays. After regenerating your key, you must manually restart these components via the dashboard to apply the new key and maintain functionality.

**Heart Rate Integration (HypeRate.io):**

If you use HypeRate.io for displaying your heart rate on stream, you can configure your HypeRate.io Heart Rate Code in this section.  Once configured, viewers can use the `!heartrate` command in your chat to see your current heart rate (data provided by HypeRate.io).

**Storage Usage:**

The 'Storage Usage' section displays the total storage space you have used for uploaded files within BotOfTheSpecter (audio files, video files, etc.).  Your maximum storage allocation depends on your BotOfTheSpecter subscription tier:

*   **Standard Tier:** 2MB Storage
*   **Premium Tiers:** 5MB, 10MB, or 20MB Storage *(depending on the specific premium tier)*

To review your current premium subscription status and feature access, navigate to **Dashboard** -> **Premium**.

---

**Final Note:**

*This guide covers the basic setup and configuration of BotOfTheSpecter. For more advanced features, troubleshooting, or further assistance, please visit our Discord server.*