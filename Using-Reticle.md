# Using Reticle

## Dwelling

To click, *dwell*: hold the pointer still inside an invisible square called the **target**. A ring fills around the pointer, and when it's complete Reticle clicks exactly where the pointer is.

- **Target size**: 30 to 100 px at 100 % scaling (default 60). The size stays the same on screen when monitors use different scaling.
- **Dwell time**: 0.3 to 5 s (default 2 s).
- If the pointer leaves the target square before the ring is full, nothing happens.
- After a click, move the pointer out of the square before the same spot can click again. Leaving the pointer at rest never repeats a click.
- Reticle never moves the pointer. If you drift a little inside the square, the ring and the click point follow you.

## The toolbar

A floating toolbar is docked to an edge of the screen (top centre by default). It never takes keyboard focus and doesn't appear on the taskbar. Its buttons also work by dwelling:

| Button | What it does |
|---|---|
| **Rest** | Pauses clicking on the screen. The toolbar buttons still respond, so dwell on a click type to resume. |
| **Left click** | The default. Every dwell is a left click. |
| **Right click** | The next dwell right-clicks, then Reticle goes back to left click. |
| **Double click** | The next dwell double-clicks, then Reticle goes back to left click. |
| **Drag** | The first dwell presses the button and the second releases it. A grey ring follows the pointer while you hold. |
| **Settings** | Opens [[Settings]]. Also switches back to left click. |

Each button fills from the bottom while you dwell on it.

### Locking a click type

Choose Right click, Double click or Drag **twice in a row** to lock it. A padlock appears, and every dwell uses that click type until you pick another one.

### Swapped mouse buttons

Reticle uses logical buttons. If Windows is set to use the right button as primary, *Left click* still sends your primary button.

## Notification area icon

Reticle runs from the notification area (system tray), not the taskbar.

- **Left-click** the icon to open Settings.
- **Right-click** it to see *Settings* and *Close application*. *Close application* exits immediately.

To exit from Settings, use **Exit Reticle**, which asks for confirmation first.
