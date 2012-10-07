### Save + sync user state [Oct 12]

* restore previous state (channels, nick, chat history(?)) on start-up
* sync saved state across user’s Google account

### Priority 2 features [Oct 26]

* Settings
  * Custom highlighting
  * RSS feed injecting from logbot
  * auto-NickServ
  * Load plugin / theme
* Various issue fixes
  * See [[issues|https://github.com/noahsug/circ/issues?state=open]]

### One Identity [Nov 9]

* elect one client to act as server, other clients use that client's connection
* retrieve chat history from server
* sync client list over google account

### Scripting + themes [Nov 23]

* Enhance API
  * keyboard shortcuts
  * tab completion
  * insert message at a given time
  * modify UI
  * access to sync.storage
* Store scripts with sync.storage
* Script management in options page
  * choose which scripts load on startup
  * enable / disable scripts

### Look and feel [Dec 7]
 * Improve look and feel of app
 * Improve icon and web store promo image

### Upload to app store [when chrome.socket hits stable]

### SSL [when supported by chrome.socket]