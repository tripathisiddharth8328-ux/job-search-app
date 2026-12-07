JOB SEARCH WEB APP — FEATURE PLAN & DESIGN SPECIFICATION

PRODUCT GOAL
Build a responsive personal workspace for saving job opportunities and tracking applications. Use vanilla HTML, CSS, and JavaScript. Keep all data in the user's browser with localStorage; no server or account is required.

CORE USER JOURNEY
Save a job → record application details → update its status → manage follow-ups → review progress on the dashboard.

FEATURES
1. Dashboard
	- Summary counts for saved jobs, active applications, interviews, and offers.
	- Upcoming deadlines and follow-ups, with overdue items clearly identified.
	- Recently updated opportunities.
2. Job tracker
	- Add, view, edit, archive, and delete jobs.
	- Statuses: Wishlist, Applied, Interview, Offer, Rejected, Archived.
	- Capture role, company, location, job URL, employment type, salary range, date added, application date, deadline, contact, and notes.
	- Add dated activity entries for applications, interviews, and follow-ups.
3. Find and organize
	- Search by role, company, location, or notes.
	- Filter by status, location, employment type, and date.
	- Sort by date added, deadline, or company; provide a clear-filters action.
4. Data management
	- Export and import a JSON backup.
	- Confirm destructive actions, including deletion, data replacement, and clearing all records.
	- Explain that data is stored locally and can be lost when browser site data is cleared.

INFORMATION ARCHITECTURE
- Header: product name, Overview, Applications, and data/settings actions.
- Overview: progress summary, upcoming reminders, recent activity.
- Applications: search/filter controls and job cards or a table.
- Job editor: accessible add/edit form.
- Job details: job information, notes, activity history, and actions.

DESIGN SPECIFICATION
- Visual direction: calm, focused, editorial, and uncluttered; use whitespace, subtle borders, and restrained shadows.
- Palette: warm off-white page background (#F7F6F2), white surfaces, charcoal text (#252923), forest-green primary actions (#286A4B), amber for due soon, and red for overdue/destructive actions.
- Typography: system sans-serif; clear heading hierarchy; readable 14–16px body text.
- Layout: centered content with a maximum width around 1200px. Use a sidebar on wide screens, collapsible or compact navigation on tablet, and a single column on mobile.
- Components: metric cards, status badges, labeled form controls, filter chips, toast feedback, confirmation dialog, and useful empty states.
- Accessibility: semantic HTML, keyboard-operable controls, visible focus, associated labels, sufficient contrast, and status text that does not depend on color alone. Touch targets should be at least 44px.
- Responsive behavior: stack cards and filters on narrow screens; forms become full-width; prevent horizontal page scrolling.

DATA AND IMPLEMENTATION
- Use semantic HTML for page structure and forms; CSS custom properties for colors and spacing; JavaScript functions for storage, validation, filtering, and rendering.
- Store a versioned object under a key such as `jobSearchData.v1`, containing a schema version, jobs array, and settings.
- Suggested job fields: id, title, company, status, location, url, employmentType, salaryMin, salaryMax, dateAdded, dateApplied, deadline, followUpDate, contact, notes, activity, and updatedAt.
- Generate stable IDs (prefer `crypto.randomUUID()` with a fallback). Persist changes after each successful edit.
- Handle unavailable storage, quota errors, malformed saved JSON, and invalid imports with clear feedback. Validate imported records before use.
- Render user-entered content safely as text; do not inject it as HTML. No network calls are needed.

VALIDATION AND INTERACTION RULES
- Require a trimmed job title and company; validate optional URLs.
- Confirm permanent deletion and replacement of imported data.
- Show clear success, validation, and storage-error messages.
- Display missing optional values as “Not set.” Do not silently dismiss overdue reminders.

BUILD ORDER
1. Create responsive page structure, design tokens, navigation, and empty states.
2. Implement the job model and safe localStorage read/write wrapper.
3. Add create, view, edit, status-change, archive, and delete flows.
4. Add dashboard counts, search, filters, and sorting.
5. Add activity history, reminders, and import/export.
6. Test mobile layouts, keyboard use, refresh persistence, and invalid storage/import data.

MVP ACCEPTANCE CRITERIA
- Users can manage jobs and change their application status.
- Records persist after refresh and can be exported and restored.
- Search, filters, and sorting work together and can be reset.
- Dashboard counts match saved records; overdue follow-ups are visible.
- The app is responsive, keyboard accessible, and provides clear validation and error feedback.
