# Setting a timer

Type into the command bar at the bottom of the screen and press **Enter** (or click **Start timer**). You don't need to
click the bar first: start typing anywhere and it takes focus.

A timer has an optional **name** and a **duration**. As you type, the line under the bar shows how Chronograph read your
input, for example `tea · 4 min`.

## Examples

| You type | You get |
|---|---|
| `tea 4m` | "tea", 4 minutes |
| `focus 25` | "focus", 25 minutes (a bare number is minutes) |
| `1:30` | 1 minute 30 seconds |
| `1:00:00` | 1 hour |
| `90s` | 90 seconds |
| `1h30` | 1 hour 30 minutes |
| `1h 15m` | 1 hour 15 minutes |
| `2m 30` | 2 minutes 30 seconds |
| `4m tea` | "tea", 4 minutes (the name can come after the time) |
| `level 2 boss 5m` | "level 2 boss", 5 minutes |

Units can be written short or long: `h`, `hr`, `hrs`, `hour`, `hours`; `m`, `min`, `mins`, `minute`, `minutes`; `s`,
`sec`, `secs`, `second`, `seconds`. Decimals work too (`1.5h`).

## Limits and hints

| Hint under the bar | Why |
|---|---|
| Type a name and a time, like tea 4m | The bar is empty |
| Add a time, like 5m, 1:30 or 1h15 | No duration was found |
| Needs at least 1 second | The duration is zero |
| Up to 24 hours | The duration is longer than 24 hours |
| Name up to 40 characters | The name is too long (emoji are welcome) |
| That's too long | The whole entry is over 80 characters |

## While a timer runs

- **Pause** / **Resume** and **Reset** sit under the countdown. Reset goes back to the full duration, paused.
- Starting a new timer replaces the current one.
- The tab title shows the time left, for example `4:00 · tea · Chronograph`.

## When time is up

A **Time's up** dialog opens and the alarm sound loops until you press **Stop** (or Esc). **+1 min** adds a minute. The
tab title flashes, and if you turned on notifications and the tab is hidden, a system notification appears.

If the computer was asleep or the tab was closed when the timer ended, Chronograph rings as soon as it's running again
and shows "Ended at HH:MM". If you come back more than an hour after the end, it shows a quiet note instead of ringing.
