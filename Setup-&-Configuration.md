# Setup & Configuration
This page will guide you through the process of setting up and configuring BotOftheSpecter for your Twitch Channel.

## Prerequisites
* A Twitch Account
* A device with internet access to access the BotOfTheSpecter dashboard

## Setup
1. Go to the [Dashboard](https://dashboard.botofthespecter.com/)
2. Login via your Twitch Account
3. Mod **BotOfTheSpecter** on your Twitch Channel. Ensure the bot has permissions to send messages and moderate the chat. You can do this by navigating to your Twitch Streamer Dashboard, then going to Community > Roles Manager.
4. After making Specter a Mod, refresh the dashboard.
5. Click **Run Bot**
    * Note: It may take a few minutes for the bot to connect to your channel.
    * If the bot doesn't connect, try refreshing the dashboard and clicking run again.

## Configuration

BotOfTheSpecter can be configured in a few ways:

*   **In Chat:** Once the bot is running and connected to your channel, you can use chat commands to configure various settings.
*   **Dashboard:** The dashboard provides a user-friendly interface for managing the bot's settings.

    The following are recommended to be done before you start streaming and you're using Specter for the first time.

    *   ### Timed Messages
        A great first configuration step is to set up timed messages. You can do this by navigating to the Dashboard -> Bot Functions -> Timed Chat Messages.
        *   The way our timed messages work at the time of writing is the following:
            *   Message - Set what the bot sends to chat.
            *   Interval - Minutes between 5-60 (a min of 5 minutes and a max of 60 minutes)
            *   Chat Lines: Trigger the timer only after X amount of messages being sent in your chat, min of 5 chat messages
        *   If you wish to edit a timed message that you have already created you may:
            *   Change the Interval time.
            *   Change the Chat Lines
            *   Change the message to send
            *   Enable and disable the message which will respectfully agree to either post = enable / not post = disabled
        *   And if you wish to remove the message completely from the system you can select it and click remove message
    *   ### Bot Point System
        Another great configuration is the internal bot point system for chat games, this can be done on the Dashboard -> Bot Functions -> Bot Point System.
        *   To configure the bot point system, click the settings button on the page. This will bring up a settings form where you can change the following:
            *   Points name: Set the name of your channel's points (e.g., "SpecterBucks", "Coins", etc.).
            *   Points earned per chat message: Set how many points users earn for sending chat messages.
            *   Points earned for following the channel: Set how many points users earn for following your channel.
            *   Points earned for subscribing to the channel: Set how many points users earn for subscribing to your channel.
            *   Points earned per cheer sent: Set how many points users earn for each cheer they send.
            *   Points earned per raid viewer: This is how many points are earned per viewer that joins your channel during a raid. For example, if someone raids your channel with 12 people, each point earned is multiplied by 12 (e.g., 10 points x 12 viewers = 120 points for the user that raided).
            *   Subscriber multiplier: Set a multiplier for points earned by subscribers. This will multiply all point values for users that are subscribed to your channel.
            *   Excluding users: Specify which users should never earn points in your channel. By default, "BotOfTheSpecter" and your Twitch account are excluded because the bot will never use the points it earns, and you have unlimited points as the streamer.
    *   ### Custom Commands
        Another great configuration is custom commands, this can be done on the Dashboard -> Bot Functions -> Manage Custom Commands. These custom commands can be anything the user wishes to have put into chat via a command trigger, for example everyone needs to know how to view your videos on youtube, so a custom command called "!youtube" can be added here.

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
            *   "There are 75 days until Christmas."

    *   ### Walkons
        Another configuration the user can do is Walkons. This feature is a strong feature that you may have never seen on twitch before, we were the first to do it. You can upload audio files (MP3) to the system and when the user talks for the first time per stream their walk-on audio file will play if there is one for them.

        Setting up Audio Walkons:

        1.  Upload your MP3 audio file. Make sure the filename matches the user's lowercase username.
        2.  Start your streaming software and enable the overlay with audio before testing.
        This can be done on our Dashbaord -> BotFunctions -> Walkon Audio

    *   ### Sound Alerts
        The next thing is sound alerts, every want custom channel point redeems to trigger sounds from users, this can be done from Dashboard -> Bot Functions -> Sound Alerts

        Setting up Channel Point Sound Alerts

        1.  Upload your audio file. Click 'Upload MP3 Files' and choose the channel point to trigger it.
        2.  Make sure your rewards are created on Twitch and synced with Specter to see them in the dropdown.
        3.  Sound alerts will play through Specter Overlays when the channel point is redeemed.
        4.  Start your streaming software and enable the overlay with audio before testing.

    *   ### Video Alerts
        Video alerts are a new thing to Specter only in Version 5.3, video alerts work the same as Sound Alerts with Channel Points, however this time a video will play.

        Setting up Channel Point Video Alerts

        1.  Upload your video file. Click 'Upload MP4 Files' and choose the channel point to trigger it.
        2.  Make sure your rewards are created on Twitch and synced with Specter to see them in the dropdown.
        3.  Video alerts will play through Specter Overlays when the channel point is redeemed.
        4.  Start your streaming software and enable the overlay with video before testing.