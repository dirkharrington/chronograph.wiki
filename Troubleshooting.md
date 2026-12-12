# Troubleshooting

**The alarm made no sound.** Browsers only allow sound after you've interacted with the page. If the Time's up dialog
says "Click anywhere to turn on sound", click the page. Also check the volume in [[Settings]] and your system volume.

**No notification appeared.** Notifications show only when the tab is hidden, and only if you turned them on in
Settings and allowed them in the browser. On macOS, also check System Settings > Notifications for your browser.

**Alt+1 doesn't restart a timer.** On Linux, Chrome and Firefox keep Alt+1 to Alt+9 for switching tabs. Click the card
instead.

**"Not saving" appears.** Your browser is blocking local storage (for example in some private modes). The timer works,
but recent timers and settings are forgotten when you close the tab.

**"Something went wrong".** Click **Reload**. If it happens again, **Reset saved data** clears Chronograph's saved
settings, recent timers and current timer, then reloads.

**The page shows a notice instead of the app.** Chronograph refuses to run inside another site's frame. Open it
directly at https://dirkharrington.github.io/chronograph/.

If something else is wrong, please [open an issue](https://github.com/dirkharrington/chronograph/issues).
