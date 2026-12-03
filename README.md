# Plant Tracker

A plant watering tracker built for iPhone, styled with Art Deco touches and an aqua-to-dark-green gradient palette.

## Features

- Unlimited plant cards. Add, edit, or delete a plant, with a name, an optional check interval (how often to check whether it needs water), optional adoption date, and notes.
- Each card shows days since the last watering and, when the plant has a check interval, the next check date, over a faint Art Deco palm-leaf pattern. Cards sort so the plant due for a check soonest is on top; plants with no check interval follow, longest since watered first.
- Tap the checkmark after watering. Tap it again to undo today's log.
- When a check is due or overdue, a Checked, Not Needed button appears on the card. Tap it if the plant doesn't need water yet: the next check moves to tomorrow and days since last watered keeps counting. Tap it again to undo.
- Overdue cards turn burgundy, plants due today turn amber, and plants watered today get the gradient frame.
- Optional fertilizing schedule per plant, shown as a line on the card and logged from the plant's page or the calendar.
- The plant page shows watering intervals: the last interval between waterings, the average of the last 5 intervals, and how that compares with the check interval.
- Tap a plant for its own calendar. Tap any past day to add or remove a watering or feeding. Upcoming due dates are outlined.
- All tab: a sortable list of every plant with its adoption date. Tap a name or date to edit it in place, tap the arrow to open the plant, or use Add plant at the bottom of the list.
- Optional adoption date for each plant, set when adding or editing it.
- The week view runs Monday to Sunday, with a faint highlight behind today's column in the current week.
- Swipe left or right anywhere on a screen to move between tabs.
- Calendar tab with a combined month view (plants watered each day, feedings, and each plant's next check date) and a week grid.
- Days end at midnight Eastern.
- Works offline after the first visit, and installs to the Home Screen with its own icon.
- Data is saved on the device. Export/Import in Settings handles backups.

When you change index.html, bump `CACHE` in sw.js so installed copies pick up the update.
