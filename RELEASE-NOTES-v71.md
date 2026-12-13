# Daily Sort v71

This release builds on the existing Daily Sort v69 source and includes the following repair pass:

- Split-screen paste editor keeps a useful height, native vertical resizing, and an explicit expand/shrink control.
- Add to Today and Add to Not Today controls are larger in compact windows.
- Today and Not Today headings remain large and readable in split-screen layouts.
- A plus menu sits beside the panel's existing dump/shift-to-editor arrow and can add a task/string, checklist, header, or emoji string.
- Task and section-header colors accept `{{Palette}} text {{/Color}}`; palette application replaces old wrappers instead of stacking them.
- Applying a palette colors the entire task card, including its checklist and details areas.
- Select All includes task cards and selectable section headers. Remove All Colors clears color styling from both.
- Checklist title is displayed separately from its checkbox rows; add-subtask and row reordering controls remain available.
- Completion controls no longer show an extra focus ring outside the circle.
- Drafts remain saved locally and sync through the existing encrypted session when connected. Internet connectivity is checked every five seconds; service-worker update checks are throttled separately.

The source is ready to publish to the existing GitHub Pages repository. The included updater script prompts for a GitHub token, backs up replaced local files, installs this source into `Documents\Daily Sort`, and pushes the complete project to `sumeetcyber/daily-sort` on `main`.
