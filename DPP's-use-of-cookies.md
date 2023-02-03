As of [#85](https://github.com/lvl-mattwells/DevsPlayingPoker/pull/85) DPP no longer uses cookies for any reason.

***

This document describes how Devs Playing Poker (DPP) uses cookies on the site.

DPP uses a session cookie to help maintain a user's connection to their room between page refreshes. As of writing this is the only cookie in use and is considered essential for the functionality of the app. Because this cookie is considered essential we do not ask for consent from the user before storing the cookie on the user's browser.

The session cookie does not store any personal information. The cookie value is a randomly generated ID. The only other information stored in the database with this ID is a date that specifies when the session should expire. The cookie is set once the user makes a request to the web server that is not for a static asset.