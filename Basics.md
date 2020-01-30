What it Does
============

Privacy Settings Configuration, WebRTC Obedience
------------------------------------------------

 * **[Network Privacy Settings](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/privacy/network)**
  - networkPredictionEnabled: Forced off.
  - peerConnectionEnabled: Switchable, but by default webRTC is disabled. A checkbox is offered to enable it.
  - webRTCIPHandlingPolicy: Forced to value proxy_only.
 * **[Services Privacy Settings](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/privacy/services)**
  - passwordSavingEnabled: Left untouched.
 * **[Websites Privacy Settings](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/privacy/websites)**
  - cookieConfig: Reject third-party cookies. Persistence left untouched.
  - firstPartyIsolate: First Party Isolation turned on.
  - hyperlinkAuditingEnabled: Disabled.
  - protectedContentEnabled: Left untouched.
  - referrersEnabled: Disabled.
  - resistFingerprinting: Enabled.
  - thirdPartyCookiesAllowed: Third-party cookies disabled.
  - trackingProtectionMode: Enabled.

Contextual Identity/Application Identity/History Management
-----------------------------------------------------------

 * **[I2P Browsing Context](https://github.com/eyedeekay/I2P-in-Private-Browsing-Mode-Firefox/wiki/The-I2P-Browser-Context)**
 * **[E-Mail Client Context](https://github.com/eyedeekay/I2P-in-Private-Browsing-Mode-Firefox/wiki/The-E-Mail-Context)**
 * **[Bittorrent Client Context](https://github.com/eyedeekay/I2P-in-Private-Browsing-Mode-Firefox/wiki/The-Bittorrent-Context)**
 * **[Router Console Admin](https://github.com/eyedeekay/I2P-in-Private-Browsing-Mode-Firefox/wiki/The-Router-Console-Context)**

Proxy Configuration
-------------------

  * Rules for proxy configuration are decided on a per-contextual-identity basis. The rules themselves will be be enumerated on the documentation pages themselves.

I2P Integration
---------------

 * There is an indicator for proxy readiness that shows when the proxy is available.
 * There is a self-contained i2pcontrol client called toopie.html inside of the plugin which gives feedback about the state of the I2P Router is doing.

What it Doesn't
===============

Inject content into pages
-------------------------

Block or filter scripts
-----------------------

Detect or mitigate vulnerabilities in Firefox
---------------------------------------------
