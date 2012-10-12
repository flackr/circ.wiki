### Save + sync user state [Oct 12]
* restore previous state (channels, nick, chat history) on start-up
* sync nick and channel history across user’s Google account

### One Identity [Oct 19]
* Elect one client to act as server, other clients use that client's connection
* Sync client list with storage.sync

### Infinite chat history [Oct 26]
* Store chat history to local storage
* Retrieve chat history from a chat log
* Retrieve chat history from server client

### Priority 2 features [Nov 9]
* Settings
  * Custom highlighting
  * RSS feed injecting from logbot
  * Auto-NickServ
  * Load plugin / theme
* Hotkeys
* Various issue fixes
  * See [[issues|https://github.com/noahsug/circ/issues?state=open]]

### Scripting + themes [Nov 23]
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

### Look and feel [Dec 7]
 * Improve look and feel of app
 * Improve icon and web store promo image

### Upload to app store [when chrome.socket hits stable]

### SSL [when supported by chrome.socket]