Magrathea Relocation Manager

HOW TO USE IT
- Double-click index.html to open the app in any modern web browser. No internet connection is needed.
- Follow the live countdown: it shows the days, hours, minutes and seconds left until the move (Saturday, January 16, 2027 at 8:00 am).
- Add a task by typing it in the text field, then click "Add task" or press Enter.
- Tick a task with its checkbox when it is done. The progress bar and the percentage update automatically.
- Click "Delete" next to a task to remove it.
- Click "Untick all" to reset every task to not done.
- Tasks are saved automatically in the browser (localStorage), so they are still there after you close or refresh the page.

WHAT I HAD TO ASK THE AI TO FIX
- Removed all external dependencies (CSS frameworks, Google Fonts, icon libraries) so the page works 100% offline.
- Fixed the saving logic: on the first launch the app now loads a starter checklist (4 tasks, 2 ticked) without any JSON parsing error, and empty or unreadable saved data no longer breaks the page.
- Adjusted the responsive CSS (flexbox wrapping, larger touch targets, viewport setting) so the layout stays correct on a phone-width screen.
- Corrected the countdown target date so it is exactly 5 weeks (35 days) from the start date, at 8:00 am.