Transform App.jsx into a small "Command Center" page.

Requirements:
- Keep everything in App.jsx (no new files).
- Create an array of actions: id, title, description, keywords, run().
- Render a search input and a filtered list of actions.
- Typing filters by title/description/keywords (case-insensitive).
- Keyboard:
  - Ctrl+K focuses the search input
  - Esc clears the search and removes selection
  - ArrowUp/ArrowDown moves a highlighted selection in the list
  - Enter runs the selected action
- Show a small, minimal toast message (no library) for actions like "Copied!" or "Theme toggled".
- Add a "dark mode" toggle action that switches a CSS class on the root element.
- Follow copilot-instructions.md: minimal code, no unnecessary comments, simple and readable.




Update App.css to make the UI look clean and modern:
- centered container
- nice input
- list with hover + selected state
- subtle borders and spacing
- dark mode styles when the root has class "dark"
- make sure the styling is easily readable in dark and light mode
Keep CSS minimal and readable.




Add more realistic actions:
- "Copy On-Call Phone" (copies a placeholder number)
- "Copy Support Email"
- "Open Incident Handbook" (window.open to a placeholder URL)
- "Generate Status Update" (creates a short status text and copies it)
Each action should show a toast describing what happened.





Now please write a comment under every line of code for better understanding