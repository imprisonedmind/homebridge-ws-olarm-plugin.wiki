# Installation

Follow these steps to install the Homebridge WS Olarm Plugin.

## Prerequisites

- Ensure you have [Homebridge](https://homebridge.io) installed and running.
- Node.js version >=14.18.1.
- An Olarm account with valid credentials.

## Steps

1. **Install the plugin via npm:**
   ```bash
   npm install -g homebridge-ws-olarm-plugin
   ```

2. Verify the installation:
After installation, the plugin should be listed in your Homebridge plugins.
   ```bash
   homebridge -P ~/.homebridge/node_modules/homebridge-ws-olarm-plugin
   ```

3. Restart Homebridge:
For the plugin to take effect, restart your Homebridge instance.
   ```bash
   sudo systemctl restart homebridge
   ```

Additional Notes
* The plugin is compatible with Homebridge version >=1.3.5.
* If you encounter issues during installation, refer to the [Troubleshooting](https://github.com/imprisonedmind/homebridge-ws-olarm-plugin/wiki/Installation/Troubleshooting.md) page.