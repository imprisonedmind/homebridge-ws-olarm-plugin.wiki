# Olarm WebSocket Homebridge Plugin

Welcome to the **Olarm WebSocket Homebridge Plugin** wiki! This plugin integrates your Olarm alarm system with Homebridge, allowing you to control and monitor your alarm system through HomeKit-enabled devices.

---

## Contents

- [[Installation](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#installation)](#installation)
- [[Configuration](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#configuration)](#configuration)
- [[Usage](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#usage)](#usage)
- [[Troubleshooting](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#troubleshooting)](#troubleshooting)
- [[Changelog](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#changelog)](#changelog)
- [[Contributing](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#contributing)](#contributing)
- [[License](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#license)](#license)
- [[Acknowledgements](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#acknowledgements)](#acknowledgements)
- [[Advanced Configuration](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#advanced-configuration)](#advanced-configuration)
- [[Development](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#development)](#development)
- [[API Reference](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#api-reference)](#api-reference)
- [[FAQ](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#faq)](#faq)

---

## Installation

### Prerequisites

- **Homebridge**: Ensure that you have Homebridge installed and running. Refer to the [[Homebridge](https://github.com/homebridge/homebridge/wiki)](https://github.com/homebridge/homebridge/wiki) documentation for installation instructions.
- **Node.js**: Node.js version **14.18.1** or higher is required.

### Install the Plugin

You can install the plugin globally using npm:

```bash
npm install -g homebridge-ws-olarm-plugin
```

Alternatively, install it via Homebridge Config UI X:

1. Open Homebridge Config UI X in your browser.
2. Navigate to the **Plugins** tab.
3. Search for `homebridge-ws-olarm-plugin`.
4. Click **Install**.

[[Back to top](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#olarm-websocket-homebridge-plugin)](#olarm-websocket-homebridge-plugin)

---

## Configuration

After installing the plugin, you need to configure it to connect to your Olarm account.

### Basic Configuration

Add the platform configuration to your `config.json` file:

```json
{
  "platforms": [
    {
      "platform": "OlarmWSHomebridgePlugin",
      "name": "My Olarm",
      "userEmailPhone": "your-email-or-phone",
      "userPass": "your-password"
    }
  ]
}
```

#### Configuration Fields

- **platform**: (Required) Must be `"OlarmWSHomebridgePlugin"`.
- **name**: (Required) A friendly name for your Olarm platform.
- **userEmailPhone**: (Required) The email address or phone number associated with your Olarm account.
- **userPass**: (Required) The password for your Olarm account.

### Config Schema

For reference, here is the `config.schema.json` used by the plugin:

```json
{
  "pluginAlias": "OlarmWSHomebridgePlugin",
  "pluginType": "platform",
  "singular": true,
  "schema": {
    "type": "object",
    "properties": {
      "name": {
        "title": "Name",
        "type": "string",
        "required": true,
        "default": "My Olarm"
      },
      "userEmailPhone": {
        "type": "string",
        "title": "User Email or Phone",
        "description": "The email or phone number used to log in to your Olarm account."
      },
      "userPass": {
        "type": "string",
        "title": "User Password",
        "description": "The password used to log in to your Olarm account."
      }
    }
  }
}
```

[[Back to top](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#olarm-websocket-homebridge-plugin)](#olarm-websocket-homebridge-plugin)

---

## Usage

Once the plugin is installed and configured, Homebridge will automatically discover your Olarm devices and make them available in HomeKit.

### Features

- **Security System Control**: Arm, disarm, and set your alarm system to stay or sleep mode directly from the Home app.
- **Real-time Updates**: Receive real-time status updates of your alarm system through MQTT.

### Supported Alarm States

The plugin supports the following alarm states:

- **Disarmed**: The alarm system is disarmed.
- **Armed Away**: The alarm system is armed in away mode.
- **Armed Stay**: The alarm system is armed in stay mode.
- **Armed Night**: The alarm system is armed in sleep/night mode.
- **Triggered**: The alarm system has been triggered.

### Controlling the Alarm System

In the Home app:

1. Open the **Home** app on your iOS device.
2. Find your alarm accessory (named according to your Olarm area names).
3. Tap on the accessory to change its state:
   - **Disarm**: Disarms the alarm system.
   - **Arm Away**: Arms the system in away mode.
   - **Arm Stay**: Arms the system in stay mode.
   - **Arm Night**: Arms the system in sleep/night mode.

### Notifications

Set up notifications in the Home app to receive alerts when the alarm system changes state.

[[Back to top](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#olarm-websocket-homebridge-plugin)](#olarm-websocket-homebridge-plugin)

---

## Troubleshooting

If you encounter issues with the plugin, here are some common solutions.

### Common Issues

#### No Devices Found

**Symptoms**: The plugin does not discover any devices, or accessories do not appear in the Home app.

**Solutions**:

- Verify your Olarm account credentials (`userEmailPhone` and `userPass`) in the `config.json` file.
- Ensure your Olarm devices are correctly set up and active in your Olarm account.
- Restart Homebridge to force a re-initialization of the plugin.

#### MQTT Connection Errors

**Symptoms**: Errors related to MQTT connections appear in the Homebridge logs.

**Solutions**:

- Ensure that the plugin has network access to `mqtt-ws.olarm.com` on port `443`.
- Check that your firewall or network settings are not blocking outbound connections.

#### Authentication Errors

**Symptoms**: The plugin logs show authentication failures or token refresh errors.

**Solutions**:

- Verify that your Olarm account credentials are correct.
- If you recently changed your Olarm password, update it in the `config.json` file and restart Homebridge.

### Enabling Debug Logging

To get more detailed logs, enable debug logging for the plugin:

1. Start Homebridge with the `-D` flag: `homebridge -D`.
2. Review the logs for detailed information.

[[Back to top](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#olarm-websocket-homebridge-plugin)](#olarm-websocket-homebridge-plugin)

---

## Changelog

### Version 1.1.7

- Initial release of the Olarm WebSocket Homebridge Plugin.
- Supports arm, disarm, stay, and sleep modes.
- Real-time updates via MQTT.

[[Back to top](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#olarm-websocket-homebridge-plugin)](#olarm-websocket-homebridge-plugin)

---

## Contributing

We welcome contributions to improve the plugin.

### How to Contribute

1. Fork the repository.
2. Create a new branch: `git checkout -b feature-name`.
3. Make your changes.
4. Commit your changes: `git commit -am 'Add new feature'`.
5. Push to the branch: `git push origin feature-name`.
6. Submit a pull request.

### Reporting Issues

If you encounter any issues, please open an issue on the [[GitHub Issues](https://github.com/imprisonedmind/homebridge-ws-olarm-plugin/issues)](https://github.com/imprisonedmind/homebridge-ws-olarm-plugin/issues) page.

[[Back to top](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#olarm-websocket-homebridge-plugin)](#olarm-websocket-homebridge-plugin)

---

## License

This project is licensed under the MIT License - see the [[LICENSE](https://github.com/imprisonedmind/homebridge-ws-olarm-plugin/blob/main/LICENSE)](https://github.com/imprisonedmind/homebridge-ws-olarm-plugin/blob/main/LICENSE) file for details.

[[Back to top](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#olarm-websocket-homebridge-plugin)](#olarm-websocket-homebridge-plugin)

---

## Acknowledgements

- **Original Author**: Louw Hopley (<[louw@hopley.co.za](mailto:louw@hopley.co.za)>)
- **Maintainer**: Luke Stephens (<[lukexstephens@gmail.com](mailto:lukexstephens@gmail.com)>)

[[Back to top](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#olarm-websocket-homebridge-plugin)](#olarm-websocket-homebridge-plugin)

---

## Advanced Configuration

### Customizing Accessory Names

The plugin uses the area names from your Olarm system for the accessory names. To customize these:

1. Log in to your Olarm account.
2. Rename the areas/zones as desired.
3. Restart Homebridge to apply the changes.

### Multiple Olarm Devices

If you have multiple Olarm devices linked to your account, the plugin will automatically discover and add them.

### Managing Accessories

To remove accessories:

1. Remove the accessory from the Home app.
2. Stop Homebridge.
3. Remove the accessory's cache from Homebridge if necessary.
4. Start Homebridge.

[[Back to top](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#olarm-websocket-homebridge-plugin)](#olarm-websocket-homebridge-plugin)

---

## Development

### Building from Source

To build the plugin from source:

1. **Clone the repository**:

   ```bash
   git clone https://github.com/imprisonedmind/homebridge-ws-olarm-plugin.git
   ```

2. **Navigate to the plugin directory**:

   ```bash
   cd homebridge-ws-olarm-plugin
   ```

3. **Install dependencies**:

   ```bash
   npm install
   ```

4. **Build the plugin**:

   ```bash
   npm run build
   ```

### Running in Development Mode

You can run the plugin in development mode:

1. **Link the plugin**:

   ```bash
   npm link
   ```

2. **Start Homebridge with the plugin**:

   ```bash
   homebridge -D
   ```

### Testing

Currently, the plugin does not include automated tests. Contributions for testing are welcome.

[[Back to top](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#olarm-websocket-homebridge-plugin)](#olarm-websocket-homebridge-plugin)

---

## API Reference

The plugin interacts with the Olarm API and MQTT services.

### Authentication (`auth.ts`)

- Handles user authentication and token management.
- Refreshes access tokens as needed.
- Stores tokens in `~/.olarmws-plugin/tokens.json`.

### MQTT Communication (`olarm.ts`)

- Connects to the Olarm MQTT broker at `mqtt-ws.olarm.com`.
- Subscribes to device topics to receive real-time updates.
- Publishes control messages to arm/disarm the system.

### Platform Integration (`platform.ts`)

- Initializes the plugin and handles the discovery of devices.
- Manages the accessories in Homebridge.

### Accessory Implementation (`platformAccessory.ts`)

- Implements the Homebridge accessory for each Olarm area.
- Handles the mapping of Olarm area states to HomeKit security system states.

### Types and Enums (`types.ts`)

- Defines TypeScript interfaces and enums for consistent type definitions across the plugin.

[[Back to top](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#olarm-websocket-homebridge-plugin)](#olarm-websocket-homebridge-plugin)

---

## FAQ

**Q: Does the plugin support zone sensors (e.g., door/window sensors)?**

A: Currently, the plugin only supports controlling the alarm system (arming/disarming). Support for individual zone sensors is not implemented yet.

**Q: Is secure MQTT communication used?**

A: Yes, the plugin connects to the Olarm MQTT broker using secure WebSockets (`wss` protocol) on port 443.

**Q: Can I use this plugin with multiple HomeKit homes or users?**

A: Yes, as long as the Homebridge instance is accessible to the HomeKit users, the accessories can be shared.

[[Back to top](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#olarm-websocket-homebridge-plugin)](#olarm-websocket-homebridge-plugin)

---

Feel free to explore the other pages of this wiki for more detailed information. If you have any questions or need further assistance, please open an issue on GitHub.

# Olarm WebSocket [Home](https://chatgpt.com/c/Home)bridge Plugin

**[Home](Home)** | **[[Installation](https://chatgpt.com/c/Installation)](Installation)** | **[[Configuration](https://chatgpt.com/c/Configuration)](Configuration)** | **[[Usage](https://chatgpt.com/c/Usage)](Usage)** | **[[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](Troubleshooting)** | **[[Changelog](https://chatgpt.com/c/Changelog)](Changelog)** | **[[Contributing](https://chatgpt.com/c/Contributing)](Contributing)** | **[[License](https://chatgpt.com/c/License)](License)** | **[[Acknowledgements](https://chatgpt.com/c/Acknowledgements)](Acknowledgements)** | **[[Advanced Configuration](https://chatgpt.com/c/Advanced-Configuration)](Advanced-Configuration)** | **[[Development](https://chatgpt.com/c/Development)](Development)** | **[[API Reference](https://chatgpt.com/c/API-Reference)](API-Reference)** | **[[FAQ](https://chatgpt.com/c/FAQ)](FAQ)**

---

[[Back to top](https://chatgpt.com/c/67437dab-e6ec-8004-82a0-054dacf9f80b#olarm-websocket-homebridge-plugin)](#olarm-websocket-homebridge-plugin)