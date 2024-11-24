# Configuration

To configure the Homebridge WS Olarm Plugin, you need to update your Homebridge `config.json` file.

## Configuration Fields

- `platform`: (Required) Must be set to `"OlarmWSHomebridgePlugin"`.
- `name`: (Required) A name for your Olarm platform.
- `userEmailPhone`: (Required) Your Olarm account email or phone number.
- `userPass`: (Required) Your Olarm account password.

## Example Configuration

```json
{
  "platforms": [
    {
      "platform": "OlarmWSHomebridgePlugin",
      "name": "My Olarm",
      "userEmailPhone": "your-email@example.com",
      "userPass": "your-password"
    }
  ]
}
```

## Steps
Open the config.json file:

1. The file is usually located at ~/.homebridge/config.json.

2. Add the Olarm platform configuration:
Insert the configuration block within the "platforms" array as shown in the example above.

3. Save the file and restart Homebridge:
   ```bash
   sudo systemctl restart homebridge
   ```

## Additional Notes
* Ensure your credentials are correct to avoid authentication issues.
* For advanced configuration options, refer to the [Development](https://github.com/imprisonedmind/homebridge-ws-olarm-plugin/wiki/Development.md) page.