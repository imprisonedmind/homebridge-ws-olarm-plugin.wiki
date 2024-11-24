# Usage

After installing and configuring the plugin, your Olarm alarm system should be available in HomeKit-enabled apps.

## Features

- **Arm/Disarm**: Control the alarm system's armed state.
- **Area Control**: Manage different areas (partitions) of your alarm system.
- **Status Monitoring**: Receive real-time updates of your alarm system's status.

## Controlling the Alarm System

1. **Open the Home app on your iOS device.**
2. **Find your Olarm accessory:**

   It should appear with the name you specified in the configuration.

3. **Change the security state:**

   - **Arm Away**: Fully arm the system.
   - **Arm Stay**: Arm the system in stay mode.
   - **Arm Night**: Arm the system in night mode.
   - **Disarm**: Disarm the system.

## Monitoring Status

- The plugin listens to MQTT messages from the Olarm system to update the status in real-time.
- Any changes made outside HomeKit (e.g., using the Olarm app) should be reflected in the Home app.

## Notes

- If the status does not update immediately, ensure your MQTT connection is stable.
- For issues, see the [Troubleshooting](Troubleshooting.md) page.