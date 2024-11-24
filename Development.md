# Development

This page provides information for developers interested in contributing to the plugin.

## Prerequisites

- Node.js version >=14.18.1
- TypeScript
- Familiarity with Homebridge plugin development

## Project Structure

- `src/`: Contains the TypeScript source code.
  - `auth.ts`: Handles authentication with the Olarm API.
  - `olarm.ts`: Interfaces with the Olarm MQTT services.
  - `platform.ts`: Main platform class for Homebridge.
  - `platformAccessory.ts`: Defines the accessory behavior.
  - `settings.ts`: Plugin settings and constants.
  - `types.ts`: Shared type definitions.
- `config.schema.json`: Defines the plugin configuration schema.
- `package.json`: Project metadata and dependencies.

## Setting Up the Development Environment

1. **Clone the repository:**

   ```bash
   git clone https://github.com/imprisonedmind/homebridge-ws-olarm-plugin.git
   ```
2. Install dependencies:
   ```bash
   cd homebridge-ws-olarm-plugin
   npm install
   ```
3. Build the project:
   ```bash
   npm run build
   ```
4. Link the plugin for local development:
   ```bash
   npm link
   ```
5. Run Homebridge with the plugin:
   ```bash
   homebridge -D
   ```

# Testing Changes
* Use ```npm run watch``` to watch for changes and rebuild automatically.
* Restart Homebridge after making changes to see the effects.


# Publishing a New Version
1. Update the version in ```package.json```.

2. Commit changes and create a git tag:
   ```bash
   git commit -am "Bump version to x.x.x"
   git tag x.x.x
   git push --tags
   ```

3. Publish to npm:
   ```bash
   npm publish
   ```

# Contributing
* Fork the repository and create a feature branch.
* Ensure code passes linting and tests.
* Submit a pull request with a detailed description.

# Dependencies
* MQTT.js: For MQTT communication.
* Node Fetch: For HTTP requests to the Olarm API.
* fs-extra: For file system operations.

# License
This project is licensed under the MIT License.

# Contact
* Author: Luke Stephens
* Email: lukexstephens@gmail.com
* Original Author: [Louw Hopley](https://github.com/LouwHopley)