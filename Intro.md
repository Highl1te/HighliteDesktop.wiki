# HighLiteDesktop Project Documentation

## Overview
HighLiteDesktop is an Electron-based desktop client for the Highspell game, featuring a modular plugin system, custom UI enhancements, and integration with remote assets and game servers. The project is structured for extensibility, allowing new plugins and helpers to be added easily.

---

## Project Structure

- **src/renderer/client/**
  - **client.ts**: Main entry point. Loads plugins, sets up the game client, manages hot reload, and injects assets.
  - **highlite/core/**: Core classes and interfaces for plugin management, game hooks, and global state.
  - **highlite/plugins/**: All game and UI plugins (e.g., InventoryTooltips, CoinCounter, PMAlerts, etc.).
  - **helpers/**: Utility modules for IndexedDB, world selection, titlebar, user management, etc.
  - **static/**: CSS and icons for Global highlite UI styling.

---

## Main Components

### 1. Plugin System
- **Plugin Registry**: `PLUGIN_REGISTRY` in `client.ts` is the single source of truth for all plugins. Each plugin is registered and started via the `Highlite` core instance.
- **Plugin Class**: Each plugin extends a base `Plugin` class, providing hooks for initialization, settings, and event handling.
- **Hot Reload**: Custom HMR logic allows plugins to be reloaded during development without restarting the client.

### 2. Game Client Loader
- **obtainGameClient()**: Fetches and caches the latest game client JS from the remote server, using IndexedDB for local storage.
- **generatePage()**: Handles DOM injection, asset loading, and script management for the game client and UI.

### 3. Helpers
- **IndexDBWrapper**: Utility for persistent local storage.
- **setupWorldSelectorObserver**: Injects world selection UI into the login screen.
- **userHelper**: Manages user-related features and helpers.

---

## Plugins (examples)
- **CoinCounter**: Tracks and displays coin totals.
- **PMAlerts**: Notifies the user of private messages.
- **DropLog**: Logs item drops.
- **ChatItemTooltip**: Displays tooltips for chat-linked items.
- **FPSLimiter**: Allows the user to limit the game's frame rate.
- **BankSearch**: Adds search functionality to the bank UI.
- **InventoryTooltips**: Shows detailed tooltips for inventory items, including stat comparisons and edible effects.
---

## How Plugins Work
- Plugins are registered in `client.ts` and managed by the `Highlite` core.
- Each plugin can define settings, event listeners, and UI components.
- Plugins interact with the game state via `this.gameHooks` and other global objects like `this.gameLookups['Skills']`.
- Plugins can inject CSS, listen for DOM events, and modify the UI.

---

## Adding a New Plugin
1. Create a new file in `src/renderer/client/highlite/plugins/`.
2. Extend the base `Plugin` class and implement required methods (`init`, `start`, `stop`, etc.).
3. Add your plugin to the `PLUGIN_REGISTRY` in `client.ts`.
4. (Optional) Add custom CSS to `static/css/` and import it in your plugin or `client.ts`.

---

## Hot Module Replacement (HMR)
- During development, plugins can be hot-reloaded using the custom HMR logic in `client.ts`.
- The system tracks plugin classes and reloads them when their source files change.

---

## Asset Management
- Remote assets (game client JS, icons, etc.) are fetched and cached using IndexedDB.
- CSS and icons are loaded from the `static/` directory.

---

## Example: InventoryTooltips Plugin
- Shows tooltips for inventory items on hover.
- Compares hovered item stats to currently equipped item.
- Displays edible effects and stat changes (positive/negative).
- Injects custom CSS for tooltip styling.

---

## Contributing
- Add new plugins by following the structure above.
- Use JSDoc comments for all public methods and classes.
- Keep the `PLUGIN_REGISTRY` up to date.
- Test plugins with hot reload enabled for best development experience.

---

## License
See [LICENSE](https://github.com/Highl1te/HighliteDesktop/blob/main/LICENSE)file for details.

---

## Contact
For questions or contributions, contact the project owner or open an issue on the repository.

