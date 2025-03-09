# Setup & Configuration
This page will guide you through the process of setting up and configuring BotOftheSpecter for your Twitch Channel.

## Prerequisites
*   A Twitch Account
*   A device with internet access to access the BotOfTheSpecter dashboard

## Setup
1.  Go to the [Dashboard](https://dashboard.botofthespecter.com/)
2.  Login via your Twitch Account
3.  Mod **BotOfTheSpecter** on your Twitch Channel. Ensure the bot has permissions to send messages and moderate the chat. You can do this by navigating to your Twitch Streamer Dashboard, then going to Community > Roles Manager.
4.  After making Specter a Mod, refresh the dashboard.
5.  Click **Run Bot**

    *   Note: It may take a few minutes for the bot to connect to your channel.
    *   If the bot doesn't connect, try refreshing the dashboard and clicking run again.

## Configuration

BotOfTheSpecter can be configured in a few ways:

*   **In Chat:** Once the bot is running and connected to your channel, you can use chat commands to configure various settings.
*   **Dashboard:** The dashboard provides a user-friendly interface for managing the bot's settings.

    The following are recommended to be done before you start streaming and you're using Specter for the first time.

    ### Timed Messages
    A great first configuration step is to set up timed messages. You can do this by navigating to the Dashboard -> Bot Functions -> Timed Chat Messages.

    The way our timed messages work at the time of writing is the following:

    *   Message - Set what the bot sends to chat.
    *   Interval - Minutes between 5-60 (a min of 5 minutes and a max of 60 minutes)
    *   Chat Lines: Trigger the timer only after X amount of messages being sent in your chat, min of 5 chat messages

    If you wish to edit a timed message that you have already created you may:

    *   Change the Interval time.
    *   Change the Chat Lines
    *   Change the message to send
    *   Enable and disable the message which will respectfully agree to either post = enable / not post = disabled

    And if you wish to remove the message completely from the system you can select it and click remove message

    ### Bot Point System
    To configure the internal bot point system for chat games, navigate to the Dashboard -> Bot Functions -> Bot Point System.

    To configure the bot point system, click the settings button on the page. This will bring up a settings form where you can change the following:

    *   Points name: Set the name of your channel's points (e.g., "SpecterBucks", "Coins", etc.).
    *   Points earned per chat message: Set how many points users earn for sending chat messages.
    *   Points earned for following the channel: Set how many points users earn for following your channel.
    *   Points earned for subscribing to the channel: Set how many points users earn for subscribing to your channel.
    *   Points earned per cheer sent: Set how many points users earn for each cheer they send.
    *   Points earned per raid viewer: This is how many points are earned per viewer that joins your channel during a raid. For example, if someone raids your channel with 12 people, each point earned is multiplied by 12 (e.g., 10 points x 12 viewers = 120 points for the user that raided).
    *   Subscriber multiplier: Set a multiplier for points earned by subscribers. This will multiply all point values for users that are subscribed to your channel.
    *   Excluding users: Specify which users should never earn points in your channel. By default, "BotOfTheSpecter" and your Twitch account are excluded because the bot will never use the points it earns, and you have unlimited points as the streamer.

    ### Custom Commands
    To configure custom commands, navigate to the Dashboard -> Bot Functions -> Manage Custom Commands. Custom commands allow you to create custom commands that trigger specific actions or messages in your chat. For example, you can create a command called "!youtube" that provides a link to your YouTube channel.

    When creating custom commands, you can also use custom variables. A few examples of these are:

    *   `(count)`: This variable counts how many times the specific command has been used and shows that number. The count tracks how many times this command has been used, not others.

        *   Example:
            *   This command has been used (count) times.
        *   In Twitch Chat:
            *   "This command has been used 5 times."
    *   `(user) | (author)`: This lets you tag someone by name when they use the command. If no one is tagged, it will tag the person who used the command. To always tag the user who issued the command use (author).
        *   Example:
            *   (author) is saying that (user) is awesome!
        *   In Twitch Chat:
            *   "BotOfTheSpecter is saying that John is awesome!"
    *   `(daysuntil.DATE)`: This shows how many days until a specific date, like a holiday or event.
        *   Example:
            *   There are (daysuntil.2025-12-25) days until Christmas.
        *   In Twitch Chat:
            *   "There are 289 days until Christmas."

    ### Walkons
    To configure Walkons, which is a feature that you may have never seen on twitch before, we were the first to do it. You can upload audio files (MP3) to the system and when the user talks for the first time per stream their walk-on audio file will play if there is one for them.

    Setting up Audio Walkons:

    1.  Upload your MP3 audio file. Make sure the filename matches the user's lowercase username.
    2.  Start your streaming software and enable the overlay with audio before testing.

    This can be done on our Dashbaord -> Bot Functions -> Walkon Audio

    ### Sound Alerts
    The next thing is sound alerts, every want custom channel point redeems to trigger sounds from users, this can be done from Dashboard -> Bot Functions -> Sound Alerts

    Setting up Channel Point Sound Alerts

    1.  Upload your audio file. Click 'Upload MP3 Files' and choose the channel point to trigger it.
    2.  Make sure your rewards are created on Twitch and synced with Specter to see them in the dropdown.
    3.  Sound alerts will play through Specter Overlays when the channel point is redeemed.
    4.  Start your streaming software and enable the overlay with audio before testing.

    ### Video Alerts
    Video alerts are a new thing to Specter only in Version 5.3, video alerts work the same as Sound Alerts with Channel Points, however this time a video will play.

    Setting up Channel Point Video Alerts

    1.  Upload your video file. Click 'Upload MP4 Files' and choose the channel point to trigger it.
    2.  Make sure your rewards are created on Twitch and synced with Specter to see them in the dropdown.
    3.  Video alerts will play through Specter Overlays when the channel point is redeemed.
    4.  Start your streaming software and enable the overlay with video before testing.

    ### Built-in commands

    Specter has a number of built-in commands that can be configured. To view these commands, navigate to Dashboard -> Bot Settings -> Built-in Commands. This section lists all the internal commands that Specter has pre-built.

    Some examples are:
    *   `!shoutout` - A universal shoutout command.
    *   `!lurk` & `!unlurk` - Universal lurking and unlurking commands.
    *   `!clip` - Makes Twitch clips of your live stream.
    *   `!joke` - Tells jokes.
    *   `!translate` - Translates text.

    Also on this page, you can edit the usage level or permission settings. These options are:

    *   Everyone
    *   Mods
    *   VIPs
    *   All Subscribers
    *   Tier 1 Subscribers
    *   Tier 2 Subscribers
    *   Tier 3 Subscribers

    These permissions will only allow those which match these permissions to use the built-in commands. So for example, the `!shoutout` command can be set to Mods only, the `!lurk` command is set to Everyone, and as an example from gfaUnDead `!songrequest` is set to All Subscribers as an extra perk for his channel.
    
    The options are endless. These are live updated, when you change this setting it's ready to go.

    We strongly recommend you leave the following commands to Mods only: `!addcommand` `!editcommand` and `!removecommand`. These three commands are to **add**, **edit** and **remove** custom commands from the bot.

    ### Module Settings
    
    To configure specific module settings, navigate to Dashboard -> Bot Settings -> Module Settings. This page allows you to customize how certain bot features function in your channel.
    
    On this page, you can:
    
    * **Joke Blacklist**: Control which joke categories are blocked in your channel. This helps ensure that the jokes the bot tells are appropriate for your audience and channel theme.
    
      You can choose one or more of these categories to block:
      - Miscellaneous
      - Coding
      - Development
      - Halloween
      - Pun
      - NSFW
      - Religious
      - Political
      - Racist
      - Sexist
      - Dark
      - Explicit
      
      Any category selected here will not be allowed to be posted by the bot when using the joke command.
    
    * **Custom Welcome Messages**: Set up personalized welcome messages for chatters. This adds a nice touch when viewers join your stream.
    
      You can set different welcome messages for various user types in your channel:
      
      > **Info**: You can use the (user) variable in any welcome message. It will be replaced with the username of the user entering the chat.
      
      - **Default New Member Welcome Message**:  
        `(user) is new to the community, let's give them a warm welcome!`
      
      - **Default Returning Member Welcome Message**:  
        `Welcome back (user), glad to see you again!`
      
      - **Default New VIP Welcome Message**:  
        `ATTENTION! A very important person has entered the chat, welcome (user)`
      
      - **Default Returning VIP Welcome Message**:  
        `ATTENTION! A very important person has entered the chat, welcome (user)`
      
      - **Default New Mod Welcome Message**:  
        `MOD ON DUTY! Welcome in (user), the power of the sword has increased!`
      
      - **Default Returning Mod Welcome Message**:  
        `MOD ON DUTY! Welcome in (user), the power of the sword has increased!`
      
      There is also an **Enable welcome messages** checkbox which controls whether any welcome messages are posted in chat. This setting is global - when enabled, appropriate welcome messages will be posted for users as they enter chat; when disabled, no welcome messages will be posted regardless of user type. This gives you control over when you want welcome messages to appear in your stream.
    
    * **Twitch Alerts** (coming soon): Configuration for Twitch notification alerts will be available in a future update.
      
      Twitch Alert sounds will let you set up audio notifications for key Twitch events:
      - **Followers**: Play a sound when someone follows your channel
      - **Cheers**: Play a sound when someone cheers with bits
      - **Subscriptions**: Play a sound when someone subscribes to your channel
      - **Raids**: Play a sound when someone raids your channel
      
      Unlike the Sound Alerts feature (which is triggered by channel point redemptions), these Twitch Alerts will automatically play when their corresponding Twitch events occur. This gives your stream's key moments consistent audio cues that enhance the viewer experience.
    
    These settings allow you to further customize how Specter interacts with your community and ensure it matches your channel's tone and content guidelines.

    ### Chat Protection
    
    To manage chat protection features, navigate to Dashboard -> Bot Settings -> Chat Protection. These settings help you control what types of content can be shared in your chat.
    
    * **Enable URL Blocking**: When enabled, this feature allows you to control which URLs can and cannot be shared in your Twitch chat.
    
    * **Whitelist Links**: Adding links to the whitelist allows them to be shared freely in your Twitch chat, regardless of any URL-blocking settings enabled for general link sharing. Whitelisted links are exempt from any automatic deletion, ensuring that trusted sources or specific links you approve can always appear in chat.
    
      This is particularly useful for allowing links to community resources, your own websites, or trusted external platforms, providing your viewers with easy access to valuable information while maintaining strict control over unapproved content.
    
    * **Blacklist Links**: Any link added to the blacklist will be permanently banned from appearing in your Twitch chat. Blacklisted links will be automatically detected and deleted by the Twitch bot without further intervention. This feature is invaluable for blocking spam, harmful, or distracting links that might detract from the viewer experience or violate chat guidelines.
    
      Blacklisting provides an additional layer of security, helping to prevent phishing attempts, unwanted advertisements, or disruptive content from appearing in your chat. By maintaining this list, you create a safer, more respectful, and distraction-free environment for your community.

    ### Subathon Timer
    
    To set up your Subathon Timer (a countdown timer that extends when viewers interact with your stream), navigate to Dashboard -> Bot Functions -> Subathon Settings.
    
    **Subathon Timer: Feature Update in Progress**

    We're currently improving the donation feature that adds time to your subathon. While we complete this work, you can easily add time manually using a simple command:

    * Enter `!subathon addtime [minutes]` in your chat
    * Example: Type `!subathon addtime 10` to add 10 minutes to the timer
    
    We'll notify you when the donation feature is ready. Thank you for your patience!

    **Configuration Options:**

    * **Starting Minutes**: 60  
      Sets the initial duration of your subathon timer in minutes. When you first start the timer, it will begin counting down from this value (default is 60 minutes).

    * **Cheer Add**: 5  
      Specifies how many minutes are automatically added to the timer when a viewer cheers. For every 100 bits received, the timer extends by this many minutes (default is 5 minutes per 100 bits).

    * **Tier 1 Subscription**: 10  
      The number of minutes added for each Tier 1 subscription received.

    * **Tier 2 Subscription**: 20  
      The number of minutes added for each Tier 2 subscription received.

    * **Tier 3 Subscription**: 30  
      The number of minutes added for each Tier 3 subscription received.

    ### Discord Bot Integration
    
    To set up Discord integration with your Twitch channel, navigate to Dashboard -> Bot Integrations -> Discord Bot.
    
    **Setup Process:**
    
    1. **Link Discord Account**: First, you need to link your Discord account with the BotOfTheSpecter website.
    
    2. **Access Integration Settings**: After linking your account, the Discord integration settings will become available.
    
    3. **Invite the Bot**: If you have a Discord server, you can invite the Discord bot to your server using the provided invite link.
    
    **Webhook Configuration:**
    
    Once the bot is on your server, you can set up three different webhook URLs (each must be a separate URL):
    
    * **Twitch Logs**: This webhook posts events from your Twitch channel to your Discord server, including:
      - New followers
      - Cheers (bits)
      - Subscriptions
      - Raids
    
    * **Mod Logs**: This webhook tracks moderation actions in your Twitch chat, such as:
      - Timeouts
      - Bans
    
    * **Live Notice**: This webhook sends a notification message to your Discord server whenever you go live on Twitch, alerting your community members that your stream has started.
    
    These integrations help keep your Discord community informed about your streaming activity and provide useful moderation tools to help manage your Twitch community.

    **Discord Voice Channel Status:**
    
    You can also configure a voice channel to show your live status:
    
    * **Live Channel ID**: Enter the Channel ID of the voice channel you wish to update with your live status. This is the channel that will change its name based on your streaming status.
    
    * **Guild ID**: Enter your Discord Server/Guild ID. This identifies which Discord server contains the voice channel you want to update.
    
    **Set Discord Channel Text:**
    
    Customize the text that appears on the voice channel based on your streaming status:
    
    * **Online Text**: Text to display when you're live (e.g., "I'm live on Twitch")
    
    * **Offline Text**: Text to display when you're not streaming (e.g., "I'm offline on Twitch")
    
    This feature acts as a status indicator in your Discord server - the voice channel will display your custom text with a green dot when you're live and a red dot when you're offline, giving your Discord members a quick visual cue about your streaming status.

    ### Fourthwall Integration
    
    To integrate Specter with your Fourthwall account for tracking purchases and donations, navigate to Dashboard -> Bot Integrations -> Fourthwall Integration.
    
    **Setup Steps:**
    
    1. Login to your Fourthwall admin dashboard.
    2. On the left-hand menu, click **Settings**.
    3. In the Site Settings page, find and click the **For developers** link.
    4. Click **Create webhook** in the webhooks section.
    5. In the URL field, enter:  
       `https://api.botofthespecter.com/fourthwall?api_key=`  
       Make sure to append your API key, which can be found on the Profile page of the BotOfTheSpecter dashboard.
    6. From the "Add Event" list, choose any or all of the following events:
       - Order placed
       - Gift purchase
       - Donation
       - Subscription purchased
    
    That's it! Your Fourthwall account is now integrated with Specter.

    ### Ko-Fi Integration
    
    To integrate Specter with your Ko-Fi account for tracking donations and support, navigate to Dashboard -> Bot Integrations -> Ko-fi Integration.
    
    **Setup Steps:**
    
    1. Log into your Ko-Fi account.
    2. When the manage page loads, on the left-hand side, under **Stream Alerts**, click the three dots where it says **More**.
    3. In the "More" section, click the **API** option.
    4. In the webhook URL field, enter:  
       `https://api.botofthespecter.com/kofi?api_key=`  
       Make sure to append your API key, which can be found on the Profile page of the BotOfTheSpecter dashboard.
    5. Once you've entered the URL, click the **Update** button.
    
    That's it! Your Ko-Fi account is now integrated with Specter.

    ### Spotify Music Integration
    
    To link your Spotify account with BotOfTheSpecter and enjoy music integration features, navigate to Dashboard -> Bot Integrations -> Link Spotify.
    
    **Request Access Process:**
    
    Due to Spotify API limitations, BotOfTheSpecter can only connect with a limited number of Spotify accounts (25 total). The dashboard will display how many slots are currently available. To request access:
    
    1. Send an email to **admin@botofthespecter.com** using the email address associated with your Spotify account
    2. In the body of the email, only include your Twitch username
    3. This is an automated process and typically takes less than 24 hours
    4. If you can't link your account after 24 hours, please contact support on the BotOfTheSpecter Discord server
    
    **After Successful Linking:**
    
    Once your Spotify account is successfully linked, you'll see a confirmation message:
    
    > "Spotify Connected! Your Spotify account is linked and ready to go. Rock on!"
    
    **Important Steps After Linking:**
    
    1. **First-time Setup**: If this is your first time linking, restart the bot so it recognizes the new connection.
    
    2. **Troubleshooting**: If the bot doesn't respond to music commands, return to the Link Spotify page to verify you're still connected. If not, relink your account and restart the bot.
    
    **Available Commands:**
    
    * `!song` - See what's currently playing on your Spotify
    * `!songrequest [song title] [artist]` or `!sr [song title] [artist]` - Allow viewers to request songs
      * Example: `!songrequest Stick Season Noah Kahan`

    ### Dashboard Profile
    
    To access your Specter dashboard profile settings, navigate to Dashboard -> Profile.
    
    **Account Information:**
    
    On this page, you can view:
    
    * When you joined the BotOfTheSpecter platform
    * When you last signed into the dashboard
    * What timezone is set for your channel
    * What location we have configured for weather events (used by the `!weather` command)
    
    **API Key Management:**
    
    Your API key is displayed on this page and is used for all integrations, including our API and Websocket server access. If your key is compromised, you can regenerate it here.
    
    > **⚠️ Warning**: Regenerating your API Key will require a restart of the entire system, including the Twitch Chat Bot, Discord Bot, and Stream Overlays. Please ensure you go back to the dashboard to restart them after regenerating your key.
    
    **Heart Rate Integration:**
    
    If you use HypeRate.io for heart rate monitoring, you can set up the Heart Rate Code on this page. This enables the `!heartrate` command in your chat, allowing viewers to see your current heart rate during streams.
    
    **Storage Usage:**
    
    Your profile displays the total storage used by your uploaded files (audio, video, etc.). The maximum storage allocation depends on your subscription level:
    
    * Standard: 2MB
    * Premium tiers: 5MB, 10MB, or 20MB (varies by tier)
    
    To view your current premium status and available features, navigate to Dashboard -> Premium.
    
    This completes the basic setup and configuration of BotOfTheSpecter for your Twitch channel. If you require assistance with specialized features or encounter any issues, please visit our Discord server.