### Save + sync user state [Oct 12]

* restore previous state (channels, nick, chat history) on start-up
* sync nick and channel history across user’s Google account
* store chat history to local storage

### Priority 2 features [Oct 26]

* Settings
  * Custom highlighting
  * RSS feed injecting from logbot
  * Auto-NickServ
  * Load plugin / theme
* Hotkeys
* Various issue fixes
  * See [[issues|https://github.com/noahsug/circ/issues?state=open]]

### One Identity [Nov 9]

* Elect one client to act as server, other clients use that client's connection
* Retrieve chat history from server
* Sync client list over google account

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