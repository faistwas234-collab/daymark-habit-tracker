DAYMARK — INSTALLABLE PWA

Files:
- index.html: habit tracker
- manifest.webmanifest: install metadata
- sw.js: offline app shell cache and notification click handling
- icon-192.png / icon-512.png: app icons

IMPORTANT:
A PWA must be served from HTTPS (or localhost) to install and use its service worker.
Opening index.html directly as a file will still let the tracker work, but install/offline service-worker features will not activate.
The current reminder setting stores a preferred time only. Reliable scheduled reminders while the app/browser is closed require native Android scheduling or a push-notification backend; browser timers cannot guarantee this. Do not rely on this prototype for time-critical alerts.

To publish:
Host these files on an HTTPS static host, then open the site in Chrome on Android and use the browser menu > Install app / Add to Home screen.
