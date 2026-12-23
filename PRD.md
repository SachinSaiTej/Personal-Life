# Personal Life OS — Product Requirements Document

> **Document purpose:** This is the single source of truth for building the product. Read it before writing code. Follow the requirements and implementation order. Keep this document updated when a requirement or decision changes.

## 1. Product overview

**Product name:** Personal Life OS  
**Product type:** Personal productivity and life-management application  
**Primary platform:** macOS  
**Future platform:** Android  
**Primary experience:** An interactive dashboard that lives on the Mac desktop, behind normal application windows.

### Product goal

Build one simple place to:

- Plan the day.
- Manage tasks.
- Track habits.
- Set and follow goals.
- See personal progress.
- Write journal entries.
- Review each week and month.

### Product principles

- Keep the interface minimal and calm.
- Make important information easy to scan.
- Use short labels and clear actions.
- Avoid clutter, unnecessary notifications and long text.
- Make common actions possible in one or two clicks.
- Save changes automatically.
- Work offline.
- Keep personal data on the user's devices by default.
- Do not require an account or cloud service for the Mac application.

## 2. Scope and delivery order

### Phase 1 — Complete macOS application

Build the complete Mac application and all listed Mac features.

- [ ] Permanent interactive desktop window.
- [ ] Today dashboard.
- [ ] Tasks.
- [ ] Habits.
- [ ] Goals and milestones.
- [ ] Vision dashboard and life-balance wheel.
- [ ] Journal and daily photo.
- [ ] Calendar integration.
- [ ] Weekly Sunday Letter.
- [ ] Monthly Life Wrapped.
- [ ] Local database and backup/export.
- [ ] Settings and customization.

### Phase 2 — Android companion

Do not build the Android application during Phase 1.

Plan the Mac data model and repositories so Android can be added later.

Future Android scope:

- [ ] Native Android application.
- [ ] Local Android database.
- [ ] Pair Android with the Mac.
- [ ] Discover the Mac over local Wi-Fi.
- [ ] Two-way local synchronization.
- [ ] Offline changes and later synchronization.
- [ ] Optional direct peer-to-peer connection exploration.

## 3. Target users and usability requirements

The application should be comfortable for people who prefer low-friction, low-distraction interfaces, including people who find complex interfaces or long lists difficult to use.

### UX rules

- Show the most important information first.
- Use short headings and concise labels.
- Prefer checkboxes, simple cards and clear progress indicators.
- Avoid dense dashboards and excessive visual decoration.
- Do not show every detail at once.
- Use progressive disclosure for secondary actions and settings.
- Keep the number of actions needed to complete a common task low.
- Make text readable at normal desktop viewing distance.
- Support keyboard navigation and accessibility labels.
- Do not use colour as the only indicator of status.
- Avoid guilt-based language, streak-loss warnings or punitive messages.
- Let users hide modules they do not use.

## 4. Platform and technical decisions

### macOS

- Native application using SwiftUI.
- Use AppKit where required for desktop window behaviour.
- Use a transparent desktop-level window, positioned above the wallpaper and behind normal application windows.
- Use SQLite for local persistence.
- Prefer GRDB for explicit database access, migrations and transactions.
- Use Swift Concurrency for asynchronous work.
- Use EventKit for Apple Calendar access.
- Use native macOS notifications where enabled.
- Use local file storage for journal photographs and attachments.
- Use UserDefaults for lightweight preferences only.

### Android — future phase

- Kotlin.
- Jetpack Compose.
- Room / SQLite for local persistence.
- Local network discovery and authenticated communication with the Mac.
- No cloud backend is required for the planned local sync model.

### Architecture rules

- Separate UI, business logic, persistence and platform integration.
- Use repositories for data access.
- Do not put database logic directly in SwiftUI views.
- Keep core models independent of UI components.
- Use UUIDs for entity identifiers.
- Store timestamps consistently and handle the user's local time zone correctly.
- Include schema migrations.
- Use soft deletion or tombstones for records that will later synchronize.
- Track record revisions and changes in a way that supports future synchronization.
- Keep the app functional without internet access.
- Do not introduce a hosted backend in Phase 1.

## 5. Desktop application behaviour

### Main requirement

The dashboard must behave like an interactive desktop layer, not a normal application window.

### Requirements

- [ ] Show the dashboard above the wallpaper.
- [ ] Keep normal application windows above the dashboard.
- [ ] Allow dashboard controls to receive clicks when exposed.
- [ ] Keep desktop icons accessible.
- [ ] Support multiple displays.
- [ ] Support macOS Spaces as far as platform behaviour allows.
- [ ] Handle Mission Control and desktop switching gracefully.
- [ ] Provide a way to temporarily hide and show the dashboard.
- [ ] Launch at login, with user permission.
- [ ] Restore the previous layout after relaunch.
- [ ] Avoid stealing focus from the active application.
- [ ] Avoid blocking normal desktop interactions outside dashboard controls.

### Technical validation

Prototype and test the window behaviour before building the full dashboard.

- [ ] Verify window level and ordering.
- [ ] Verify mouse event handling.
- [ ] Verify Finder icon interaction.
- [ ] Verify Dock interaction.
- [ ] Verify full-screen application behaviour.
- [ ] Verify Spaces behaviour.
- [ ] Verify multi-monitor behaviour.
- [ ] Verify sleep and wake behaviour.
- [ ] Verify relaunch and login behaviour.

Do not claim a behaviour is supported until it has been tested on the target macOS version.

## 6. Main navigation and dashboard

### Main modules

1. Today
2. Tasks
3. Habits
4. Goals
5. Vision
6. Journal
7. Calendar
8. Life Wrapped
9. Sunday Letter
10. Settings

### Dashboard layout

The desktop dashboard should show a useful overview without looking crowded.

Default visible sections:

- Date and greeting.
- Today's top priorities.
- Morning, afternoon and evening tasks.
- Today's habits.
- Energy check-in.
- Upcoming calendar events.
- Quick notes.

Users can:

- Show or hide dashboard sections.
- Change section positions.
- Resize supported sections.
- Choose a light or dark appearance.
- Adjust background transparency and text contrast.
- Reset the layout to its default.

## 7. Feature requirements

## 7.1 Today — Daily overview

### Purpose

Show what matters today on one screen.

### Requirements

- [ ] Show current date and day.
- [ ] Show a short greeting.
- [ ] Show morning tasks.
- [ ] Show afternoon tasks.
- [ ] Show evening tasks.
- [ ] Show the user's top three priorities.
- [ ] Show today's habit checklist.
- [ ] Show today's energy level.
- [ ] Show upcoming calendar events.
- [ ] Show daily completion progress.
- [ ] Allow a task to be added without leaving the Today screen.
- [ ] Allow a habit to be completed without leaving the Today screen.
- [ ] Allow sections to be hidden or rearranged.

### Energy check-in

Allow the user to select:

- Very low.
- Low.
- Normal.
- High.
- Excellent.

Save one daily energy check-in. Allow the user to edit it later.

## 7.2 Tasks — To-do management

### Purpose

Capture tasks quickly and make it clear what needs attention.

### Requirements

- [ ] Create a task.
- [ ] Edit a task.
- [ ] Complete and reopen a task.
- [ ] Delete a task.
- [ ] Set a due date.
- [ ] Set a reminder.
- [ ] Set priority: Critical, High, Medium or Low.
- [ ] Assign a time of day: Morning, Afternoon or Evening.
- [ ] Add a category or tag.
- [ ] Create recurring tasks.
- [ ] Link a task to a goal.
- [ ] Show overdue tasks.
- [ ] Sort and filter tasks.
- [ ] Provide a quick-capture inbox.
- [ ] Save changes automatically.

### Task fields

- ID.
- Title.
- Optional description.
- Completion status.
- Priority.
- Due date.
- Optional reminder date and time.
- Time-of-day grouping.
- Optional category and tags.
- Optional linked goal.
- Created and updated timestamps.

## 7.3 Habits — Daily habit tracker

### Purpose

Track repeatable actions and see consistency over time.

### Example habits

- Water.
- Gym.
- Vitamins.
- Reading.
- Walking.
- Meditation.
- Sleep routine.

### Requirements

- [ ] Create, edit, archive and delete habits.
- [ ] Choose a tracking type.
- [ ] Set a daily or selected-day schedule.
- [ ] Record daily progress.
- [ ] Edit an earlier completion.
- [ ] Show daily progress.
- [ ] Show weekly results.
- [ ] Show monthly history.
- [ ] Show yearly history.
- [ ] Show current and longest streaks where relevant.
- [ ] Avoid treating missed days as failures.

### Supported tracking types

- Boolean: completed or not completed.
- Count: for example, glasses of water.
- Duration: for example, reading minutes.
- Quantity: for example, steps.

### Habit fields

- ID.
- Name.
- Icon.
- Tracking type.
- Target value and unit.
- Schedule.
- Active or archived status.
- Created timestamp.

### Habit completion fields

- ID.
- Habit ID.
- Date.
- Recorded value.
- Completion status.
- Updated timestamp.

## 7.4 Goals — Long-term goals and milestones

### Purpose

Turn bigger ambitions into visible, manageable steps.

### Default categories

- Health.
- Travel.
- Money.
- Creative.

Allow users to add custom categories.

### Requirements

- [ ] Create and edit goals.
- [ ] Add a description.
- [ ] Choose a category.
- [ ] Set a start date.
- [ ] Set a target date.
- [ ] Set a measurable target where applicable.
- [ ] Add milestones.
- [ ] Link tasks to a goal.
- [ ] Update progress.
- [ ] Show completed, active, paused and archived goals.
- [ ] Show overdue goals without using guilt-based language.

### Goal fields

- ID.
- Title.
- Description.
- Category.
- Status.
- Start date.
- Target date.
- Optional target value and unit.
- Current progress.
- Created and updated timestamps.

### Milestone fields

- ID.
- Goal ID.
- Title.
- Description.
- Due date.
- Completion status.
- Sort order.

## 7.5 Vision — Yearly overview and life balance

### Purpose

Show the user's year and personal progress in one place.

### Requirements

- [ ] Show yearly statistics.
- [ ] Show completed tasks.
- [ ] Show habit activity.
- [ ] Show goals achieved and progressed.
- [ ] Show journal activity.
- [ ] Show memorable events and experiences.
- [ ] Show a life-balance wheel.
- [ ] Allow the user to review or update life-balance scores.
- [ ] Show previous periods for comparison.

### Initial life-balance dimensions

- Health.
- Career.
- Finance.
- Relationships.
- Personal growth.
- Experiences.

### Life-balance rules

- Scores are self-assessed by the user.
- Use a consistent scale, such as 1–10.
- Allow the user to add a short note.
- Show historical scores.
- Do not present scores as objective measures of a person's life.

## 7.6 Journal — Daily reflection

### Purpose

Give the user a simple space to record thoughts and memories.

### Requirements

- [ ] Create a daily journal entry.
- [ ] Edit an entry.
- [ ] Save automatically.
- [ ] Show daily reflection questions.
- [ ] Allow free-form writing.
- [ ] Add a mood selection.
- [ ] Attach a photo of the day.
- [ ] Browse entries by date.
- [ ] Search journal entries.
- [ ] Keep journal content private by default.

### Daily questions

Provide a rotating set of short questions, such as:

- What made you happy today?
- What did you learn?
- What are you grateful for?
- What would you do differently?
- What are you looking forward to?

Questions should be configurable and skippable.

### Journal fields

- ID.
- Date.
- Text.
- Optional mood.
- Optional question responses.
- Optional photo references.
- Created and updated timestamps.

### Photo handling

- Store photo files locally.
- Store file references and metadata in SQLite.
- Do not store large image binaries directly in normal database rows.
- Handle missing or moved files gracefully.
- Include photos in backup/export.

## 7.7 Calendar — Events and schedule

### Purpose

Show upcoming events without requiring the user to open a separate calendar application.

### Phase 1 integration

- Use EventKit to read Apple Calendar events.
- Request permission only when the user enables calendar integration.
- Show today's events.
- Show upcoming events.
- Show event title, time and calendar.
- Handle all-day events.
- Handle time zones correctly.
- Provide a clear permission-denied state.
- Do not modify or delete external calendar events in the initial version.

### Future consideration

Evaluate Google Calendar support separately if required. Do not make it a Phase 1 dependency.

## 7.8 Life Wrapped — Monthly recap

### Purpose

Create a clear, enjoyable summary of the user's month.

### Requirements

- [ ] Generate a monthly recap from stored application data.
- [ ] Show tasks completed.
- [ ] Show habit activity.
- [ ] Show goal progress.
- [ ] Show journal activity.
- [ ] Show saved memories and photos.
- [ ] Show personal highlights.
- [ ] Allow the user to edit highlights.
- [ ] Allow the user to export a recap as an image or PDF.
- [ ] Allow the user to revisit older recaps.

### Rules

- Use actual recorded data.
- Never invent achievements or statistics.
- Clearly distinguish recorded facts from user-written reflections.
- If data is missing, show that it is unavailable rather than guessing.

## 7.9 Sunday Letter — Weekly reflection

### Purpose

Close the week with a warm, short and useful reflection.

### Requirements

- [ ] Generate a weekly summary.
- [ ] Include completed tasks.
- [ ] Include habit activity.
- [ ] Include goal progress.
- [ ] Include journal highlights when available.
- [ ] Include challenges or unfinished priorities without judgment.
- [ ] Suggest a gentle focus for the next week.
- [ ] Allow the user to edit and save the letter.
- [ ] Keep previous letters accessible.

### Generation rules

- Use only available application data.
- Do not invent emotions, events or accomplishments.
- Keep the letter concise and supportive.
- AI generation is optional and must not be required for the feature to work.
- Provide a deterministic template-based fallback.
- Do not send journal content to an external AI service without explicit user consent.

## 8. Notifications and reminders

### Requirements

- [ ] Allow reminders for tasks.
- [ ] Allow habit reminders.
- [ ] Allow configurable reminder times.
- [ ] Allow notifications to be disabled by module.
- [ ] Avoid duplicate notifications.
- [ ] Respect macOS notification permissions.
- [ ] Avoid excessive or guilt-based reminders.

## 9. Settings and customization

### Requirements

- [ ] Light and dark themes.
- [ ] Minimal default theme.
- [ ] Background transparency setting.
- [ ] Text contrast setting.
- [ ] Dashboard section visibility.
- [ ] Dashboard layout customization.
- [ ] Default start screen.
- [ ] Notification preferences.
- [ ] Calendar permissions and preferences.
- [ ] Data export.
- [ ] Database backup and restore.
- [ ] Launch at login setting.
- [ ] Hide/show dashboard control.
- [ ] Reset layout option.

## 10. Local data and privacy

### Requirements

- [ ] Store application data locally.
- [ ] Do not require internet for core functionality.
- [ ] Do not require user registration.
- [ ] Do not send analytics or personal content to a server by default.
- [ ] Store journal photos locally.
- [ ] Provide backup and restore.
- [ ] Provide data export.
- [ ] Protect sensitive files using appropriate macOS security facilities.
- [ ] Handle database errors without silently losing user data.

### Suggested storage layout

Use the application's standard Application Support directory.

```text
Application Support/
└── PersonalLifeOS/
    ├── database.sqlite
    ├── Photos/
    ├── Attachments/
    ├── Backups/
    └── Exports/
```

Use the macOS Application Support and security APIs rather than hardcoding a user-specific filesystem path.

## 11. Future local device synchronization

This is a future phase. Do not implement the Android app or sync transport in Phase 1.

### Product requirement

The user should be able to synchronize Mac and Android data without a hosted cloud backend.

### Preferred approach

- Mac acts as the local sync host.
- Android acts as a sync client.
- Devices discover each other over the same local Wi-Fi network.
- Use Bonjour / mDNS on macOS and Android Network Service Discovery where suitable.
- Exchange changes through an authenticated, encrypted local connection.
- Support offline edits on both devices.
- Synchronize when devices reconnect.
- Provide manual sync and connection status.

### Bluetooth

Bluetooth is not required for the first sync implementation.

Evaluate Bluetooth only if local Wi-Fi is insufficient for the intended experience. Do not assume Bluetooth is the easiest or most reliable transport for full database and photo synchronization.

### Future sync data requirements

- Stable UUIDs.
- Record revisions.
- Change log.
- Tombstones for deletions.
- Conflict detection.
- Retryable sync queue.
- Attachment metadata and transfer support.

### Conflict handling

- Preserve non-conflicting changes to different fields.
- Detect conflicting edits to the same field.
- Do not silently discard user data.
- Provide a recoverable resolution path.
- Make synchronization idempotent.

## 12. Suggested data model

Create migrations for the following entities.

### Core tables

- Task.
- TaskTag.
- TaskTagAssignment.
- Habit.
- HabitCompletion.
- Goal.
- GoalMilestone.
- Note.
- DailyRecord.
- EnergyLog.
- JournalEntry.
- JournalPhoto.
- ReflectionQuestion.
- LifeBalanceScore.
- WeeklyLetter.
- MonthlyRecap.
- AppPreference.

### Future synchronization tables

- SyncChange.
- SyncDevice.
- SyncConflict.

### Common model requirements

Where relevant, include:

- UUID primary key.
- Created timestamp.
- Updated timestamp.
- Revision number.
- Deleted timestamp or deletion marker.
- Stable relationships and foreign keys.

Avoid creating duplicate records when recurring tasks or scheduled summaries are generated more than once.

## 13. Non-functional requirements

### Performance

- Dashboard should appear quickly after launch.
- Common interactions should feel immediate.
- Database work must not block the main UI thread.
- Avoid unnecessary polling.
- Avoid continuous high CPU or memory usage.
- Handle large journal histories and photo collections efficiently.

### Reliability

- Autosave user changes.
- Use database transactions.
- Handle application termination safely.
- Recover gracefully after a crash.
- Validate database migrations.
- Never silently overwrite or delete user content.

### Accessibility

- Support VoiceOver labels.
- Support keyboard navigation.
- Maintain sufficient contrast.
- Respect system text-size and accessibility settings where possible.
- Do not rely on colour alone.

### Compatibility

- Declare a minimum supported macOS version after checking required APIs.
- Test on the actual target Mac.
- Test multiple display configurations.
- Test sleep, wake, login and Spaces behaviour.

## 14. Acceptance criteria

The Mac application is ready for its first complete release when:

### Desktop

- [ ] Dashboard appears above wallpaper and behind normal windows.
- [ ] Dashboard controls are interactive.
- [ ] Normal application use is not obstructed.
- [ ] Finder desktop icons remain usable.
- [ ] Multi-display and Spaces behaviour is tested.
- [ ] Launch-at-login works with user permission.

### Productivity

- [ ] Tasks can be created, edited, completed and deleted.
- [ ] Tasks can be grouped by time of day and priority.
- [ ] Habits support multiple tracking types.
- [ ] Weekly and yearly habit history is available.
- [ ] Notes autosave.
- [ ] Goals support milestones and progress.
- [ ] Vision shows yearly statistics and life-balance scores.
- [ ] Journal supports text, questions, mood and photos.
- [ ] Calendar events are displayed with permission.
- [ ] Weekly letters and monthly recaps use real stored data.

### Data

- [ ] Core features work offline.
- [ ] Data survives application restart.
- [ ] Backup and restore work.
- [ ] Export works.
- [ ] No mandatory cloud service exists.

## 15. Implementation order

Follow this order. Do not skip the desktop foundation.

### Milestone 1 — Desktop proof of concept

- [ ] Create the native macOS project.
- [ ] Create the desktop-level window.
- [ ] Implement transparent rendering.
- [ ] Test window ordering.
- [ ] Test mouse interaction.
- [ ] Test Finder icons and Dock.
- [ ] Test Spaces and multiple displays.
- [ ] Test hide/show and relaunch.

**Exit condition:** A stable, interactive desktop window.

### Milestone 2 — Application foundation

- [ ] Set up project modules.
- [ ] Set up SQLite and GRDB.
- [ ] Add schema migrations.
- [ ] Add repository interfaces.
- [ ] Add shared application state.
- [ ] Add error handling.
- [ ] Add backup and export foundations.

**Exit condition:** Data can be created, read, updated and deleted locally.

### Milestone 3 — Daily dashboard

- [ ] Build Today screen.
- [ ] Build task manager.
- [ ] Build habit tracker.
- [ ] Build quick notes.
- [ ] Build energy check-in.
- [ ] Add autosave.

**Exit condition:** Daily productivity features work end-to-end.

### Milestone 4 — Life management

- [ ] Build goals and milestones.
- [ ] Build Vision.
- [ ] Build life-balance wheel.
- [ ] Build Journal.
- [ ] Add local photo storage.
- [ ] Integrate Apple Calendar.

**Exit condition:** All primary personal life-management modules work.

### Milestone 5 — Reflection and finishing

- [ ] Build Sunday Letter.
- [ ] Build Life Wrapped.
- [ ] Add reminders.
- [ ] Add settings and customization.
- [ ] Test backup and restore.
- [ ] Test performance and accessibility.
- [ ] Test crash recovery.

**Exit condition:** Complete Mac-first product.

### Milestone 6 — Android preparation

- [ ] Review data model for cross-platform compatibility.
- [ ] Finalize sync protocol.
- [ ] Document pairing and security.
- [ ] Build Android application in a separate phase.
- [ ] Implement local network discovery.
- [ ] Implement two-way sync.

**Exit condition:** Mac and Android can exchange changes without a cloud backend.

## 16. Developer and coding-agent instructions

For Claude Code, Cursor, Codex or another coding agent:

1. Read this entire PRD before implementation.
2. Inspect the existing repository before changing files.
3. Follow the implementation order.
4. Do not implement Android during the Mac phase.
5. Do not introduce a cloud backend.
6. Do not replace native macOS desktop integration with a browser-only solution.
7. Keep modules independent and testable.
8. Use migrations for database changes.
9. Add tests for business logic and persistence.
10. Test desktop window behaviour on macOS rather than assuming it works.
11. Do not invent successful test results.
12. Update this PRD's checkboxes as work is completed.
13. Document technical decisions and deviations.
14. Ask for clarification only when a requirement is genuinely ambiguous or a decision is destructive.
15. Prefer the simplest implementation that meets the requirement.

### Definition of done for every feature

- [ ] UI implemented.
- [ ] Business logic implemented.
- [ ] Persistence implemented.
- [ ] Loading, empty and error states handled.
- [ ] Accessibility considered.
- [ ] Tests added.
- [ ] Feature manually verified.
- [ ] PRD checklist updated.

## 17. Out of scope for Phase 1

Do not build these unless explicitly requested later:

- Android application.
- Cloud-hosted backend.
- Mandatory user accounts.
- Cloud synchronization.
- Social features.
- Public profiles.
- Subscription or payment systems.
- Complex AI assistant.
- Automatic sharing of personal data.
- Unrequested integrations with third-party services.

## 18. Open technical decisions

Validate these during implementation rather than guessing:

- [ ] Minimum supported macOS version.
- [ ] Exact desktop window behaviour across Spaces and full-screen applications.
- [ ] GRDB setup and migration strategy.
- [ ] Calendar permission and event presentation details.
- [ ] Local photo backup and restore behaviour.
- [ ] Whether optional AI features are worth adding after the deterministic version works.
- [ ] Local Wi-Fi sync security and pairing protocol for the future Android phase.

---

## Final product definition

Personal Life OS is a minimal, local-first personal life-management application.

Its first release is a native macOS application with a permanent, interactive desktop dashboard. It includes daily planning, tasks, habits, goals, life-balance tracking, journaling, calendar events, weekly reflections and monthly recaps.

The Mac application must work independently and offline. Android is a later companion application that will synchronize directly with the Mac over a local connection, without requiring a hosted cloud backend.

**Build the Mac application first. Make it reliable. Add Android only after the Mac experience is complete.**
