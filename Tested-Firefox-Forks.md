Versions that Work
==================

Firefox
-------

Fully compatible, no bugs.

IceCat
------

Fully compatible, no bugs. IceCat builds with WebRTC disabled, so re-enabling it does not work.

Waterfox
--------

Fully compatible, no bugs.

Versions that Do Not Work
=========================

All Android Versions
--------------------

[Issue 45](https://github.com/eyedeekay/I2P-in-Private-Browsing-Mode-Firefox/issues/45)

Lacks UI, doesn't seem hard to add though, [a patch that does *much* of what is required already exists, maybe it could be modified](https://bugzilla.mozilla.org/show_bug.cgi?id=1398097)? It should be easy as long as global.isValidCookieStoreId exists on Android, which judging by the patch it might.

Basilisk
--------

Will never be compatible, unless they optionally adopt the required WebExtensions.

Pale Moon
---------

Will never be compatible, no WebExtensions.