# Custom API Documentation
This page provides information about BotOfTheSpecter's custom API functionality, which allows you to integrate the bot with external services and create custom applications.

## API Overview
The BotOfTheSpecter API enables programmatic access to various bot features, allowing developers to build custom integrations, extensions, and applications that interact with the bot's functionality.

## Authentication
All API requests require authentication using your unique API key. This key is essential for all BotOfTheSpecter integrations, including API access, Websocket server connections, and third-party platform integrations.

### Obtaining Your API Key
1. Log in to the [BotOfTheSpecter Dashboard](https://dashboard.botofthespecter.com/)
2. Navigate to **Dashboard** -> **Profile**
3. Locate your API key in the "API Key Management" section of the Profile page

> **⚠️ Warning:** Keep your API key secure. Do not share it publicly or include it in client-side code. Treat it like a password. Your API key provides full access to your BotOfTheSpecter account and associated integrations.

### API Key Regeneration
If you believe your API key has been compromised:

1. Go to **Dashboard** -> **Profile**
2. Click the regenerate button in the API Key section
3. **Important:** Regenerating your API key will require a full restart of all BotOfTheSpecter components, including the Twitch Chat Bot, Discord Bot, and Stream Overlays. After regenerating your key, you must manually restart these components via the dashboard to apply the new key and maintain functionality.

## Webhook Integrations
The API supports webhook integrations with various third-party services. These integrations allow BotOfTheSpecter to receive real-time notifications from external platforms and trigger appropriate actions in your Twitch chat or stream overlays.

## API Endpoints
BotOfTheSpecter's API provides several endpoints that allow you to interact with different features of the bot. All API requests must include your API key as a query parameter or in the request header.

### Bot Information
These endpoints provide information about the bot's current status and API usage.

* `GET /versions` - Retrieve the current version information for all BotOfTheSpecter components
* `GET /api/song` - Check your remaining song request API calls
* `GET /api/exchangerate` - Check your remaining exchange rate API calls
* `GET /api/weather` - Check your remaining weather API calls

### Commands
Access the same functionality available via chat commands through API calls.

* `GET /quotes` - Get a random quote from your quotes database
* `GET /fortune` - Receive a random fortune
* `GET /kill` - Retrieve kill command responses
* `GET /joke` - Get a random joke (filtered based on your Module Settings)
* `GET /weather` - Get weather data and trigger a WebSocket weather event

### WebSocket Triggers
These endpoints allow you to manually trigger WebSocket events for your stream overlays.

* `GET /websocket/tts` - Trigger text-to-speech functionality
* `GET /websocket/walkon` - Trigger a walk-on audio event
* `GET /websocket/deaths` - Update the death counter display
* `GET /websocket/stream_online` - Trigger stream online events
* `GET /websocket/stream_offline` - Trigger stream offline events
* `POST /SEND_OBS_EVENT` - Send custom events to the WebSocket server for OBS integration

### Webhooks
These endpoints process incoming webhook requests from external services.

* `POST /fourthwall` - Receive and process FOURTHWALL webhook requests
* `POST /kofi` - Receive and process Ko-fi webhook requests

### System Status
Monitor the health of BotOfTheSpecter's components.

* `GET /heartbeat/websocket` - Check if the WebSocket server is operational
* `GET /heartbeat/api` - Check if the API server is operational
* `GET /heartbeat/database` - Check if the database server is operational

## Using the API
To use the BotOfTheSpecter API, append your API key to the request URL as a query parameter:
