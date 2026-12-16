# Acacia Meet changes (7 Dec 2026)

- New Dashboard in the same format as the Acacia Inventory / CRM / Mail dashboard: greeting, 7D / 30D / 90D / 12M / Custom range, Export (CSV) and Schedule buttons (Join a meeting for non-admins), lime Meetings held card, Minutes in meetings, Upcoming meetings and Recordings cards, Meeting activity chart (this period vs previous), dark Time in meetings panel with average attendance, Upcoming meetings, Recent meetings, Team members, Workspace overview and Quick actions. The Attendance report stays underneath. Light and dark mode both work.
- Files changed: acacia-dashboard.js (new), app.js (Dashboard page uses the new dashboard; each meeting now also saves its start time so it can be charted by date; older meetings without it are still counted in the report), index.html (loads Font Awesome and acacia-dashboard.js).
- Meetings, Calendar, Team, Chat and every other page are untouched.

## Font list
- Settings > Appearance > Font now shows the requested list, grouped by first letter.
- A saved font that is no longer in the list goes back to the site default.
- File changed: acacia-appearance.js.
