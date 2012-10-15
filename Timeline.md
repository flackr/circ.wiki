### Save + sync user state [Oct 12]
* restore previous state (channels, nick, chat history) on start-up
* sync nick and channel history across user’s Google account

### One identity [Oct 26]
* Elect one client to act as server, other clients use that client's connection
* Sync client list with storage.sync

### Priority 2 features [Nov 9]
* Improve look and feel of app
* Settings
  * Custom highlighting
  * RSS feed injecting from logbot
  * Auto-NickServ
  * Load plugin / theme
* Hotkeys
* Various issue fixes
  * See [[issues|https://github.com/noahsug/circ/issues?state=open]]

### Infinite chat history [Nov 16]
* Store chat history to local storage
* Retrieve chat history from a chat log
* Retrieve chat history from server client

### Scripting + themes [Nov 30]
* Enhance API
  * Keyboard shortcuts
  * Tab completion
  * Insert message at a given time
  * Modify UI
  * Access to storage.sync
* Store scripts with storage.sync
* Script management in options page
  * Choose which scripts load on startup
  * Enable / disable scripts

### Upload to app store [when chrome.socket hits stable]
 * Improve icon and web store promo image

### SSL [when supported by chrome.socket]