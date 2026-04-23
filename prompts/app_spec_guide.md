# Complete App Specification Guide

A systematic guide for writing comprehensive prompts that provide all necessary details upfront, eliminating the need for follow-up questions.

---

## Standard Specification Structure

Use this structure to ensure completeness:

```
# [App Name] - [Platform] Application

## Overview
[2-3 sentences: Core functionality, target users, primary value proposition]

## Technical Stack
- Platform: [Web/iOS/Android/Desktop/Cross-platform]
- Primary Language: [Language]
- Framework: [Framework/Library]
- UI Framework: [Material Design / Human Interface Guidelines / Custom / Tailwind / etc.]
- State Management: [If applicable]
- Build Tools: [If applicable]

## Core Features (Specify: Functionality + User Actions + UI Components)
1. [Feature Name]: [Description] | User Actions: [Interactions] | UI Elements: [Components/Widgets]
2. [Feature Name]: [Description] | User Actions: [Interactions] | UI Elements: [Components/Widgets]

## Screen Definitions
- [Screen Name]: [Purpose] | Components: [UI elements] | User Capabilities: [Available actions] | Navigation: [How to reach/exit]

## Data Architecture
- [Model/Entity Name]: {
    field1: type (constraints, default: value),
    field2: type (constraints, default: value),
    relationships: [if applicable]
  }
- Enumerations: [EnumName: VALUE1, VALUE2, VALUE3, ...]
- Validation Rules: [Field-specific constraints]

## Configuration & Settings
- [Setting Name]: [Input Type/Range] = [Default Value] (Description)
- [Preference]: [Options] = [Default] (Purpose)

## System Requirements
- Required Permissions: [List with reasons]
- External APIs: [Service name, purpose, endpoints]
- Background Tasks: [Task description, trigger conditions]
- Authentication: [Method, provider, flow]
- Storage: [Type, what's stored, persistence strategy]
- Network Requirements: [Online/offline capabilities]

## Business Logic & Calculations
- [Process Name]: [Algorithm/Formula/Rules]
- [Calculation]: [Step-by-step logic or mathematical formula]
- [Workflow]: [State transitions, conditions, triggers]

## User Interaction Patterns
- [Interaction Type]: [Gesture/Action] results in [Response/Feedback]
- Navigation Flow: [How users move between screens]
- Input Validation: [Real-time vs on-submit, error display method]
- Feedback Mechanisms: [Loading states, success/error messages, haptics]

## Edge Cases & Error Handling
- [Scenario]: [Detection method] -> [Handling strategy]
- Empty States: [Condition] -> [Display message/CTA]
- Error States: [Error type] -> [User-facing message and recovery action]
- Boundary Conditions: [Limit] -> [Behavior at/beyond limit]

## Accessibility & Localization
- Screen Reader Support: [Specific requirements]
- Keyboard Navigation: [If applicable]
- Color Contrast: [Standards to follow]
- Text Scaling: [Support range]
- Localization: [Languages, date/time formats, currency]

## Performance Constraints
- Load Time Targets: [Specific metrics]
- Data Limits: [Maximum items, file sizes]
- Offline Functionality: [What works offline]
- Caching Strategy: [What to cache, invalidation rules]
```

---

## Completeness Checklist

Before submitting your specification, verify:

### Critical Elements (Required)
- Clear purpose and target user in overview
- Complete technical stack specification
- Every feature with: functionality, user actions, UI components
- All screens with: purpose, components, user capabilities, navigation
- Complete data models with types, constraints, and defaults
- Default values for every configuration option
- Platform-specific patterns explicitly stated

### Essential Details (Strongly Recommended)
- User interaction patterns for each feature
- Input validation rules and constraints
- Error handling strategies
- Empty state definitions
- Required permissions and APIs
- Navigation flow between screens
- Loading and feedback states
- Data persistence strategy

### Quality Enhancements (Recommended)
- Concrete usage examples
- Edge case handling
- Business logic algorithms
- Responsive/adaptive behavior
- Accessibility requirements
- Performance constraints
- Offline capabilities
- State management approach

---

## Precise Format Examples

### Feature Specification
```
Feature: [Name]
- Functionality: [What it accomplishes]
- User Actions: [Can perform X by doing Y, can perform Z by doing W]
- UI Components: [Specific widgets/elements visible]
- Required Data: [State/models needed]
- Triggers: [When/how it activates]
- Success State: [What happens when complete]
```

### Screen Specification
```
Screen: [Name]
- Purpose: [Why this screen exists]
- Layout Pattern: [List/Grid/Form/Dashboard/etc.]
- Components: [Specific UI elements with hierarchy]
- User Capabilities: [All possible interactions]
- Entry Points: [How users navigate here]
- Exit Points: [How users leave]
- State Dependencies: [What data must be loaded]
```

### Data Model Specification
```
[EntityName]:
  - id: UUID (auto-generated, immutable)
  - field1: String (max: 100 chars, required, default: "")
  - field2: Integer (range: 1-999, required, default: 1)
  - field3: Enum[OPTION1, OPTION2, OPTION3] (default: OPTION1)
  - field4: DateTime (nullable, default: null)
  - field5: Boolean (default: false)
  
  Relationships:
  - belongsTo: [OtherEntity] (foreign key: otherEntityId)
  
  Validation:
  - field1: Must not contain special characters
  - field2: Must be positive integer
```

### Configuration Specification
```
[Setting Name]:
  - Type: [Slider/Toggle/Picker/TextInput/Dropdown]
  - Options/Range: [Specific values or min-max]
  - Default: [Explicit default value]
  - Constraints: [Any limitations]
  - Storage: [Where/how persisted]
  - Effect: [What changes when modified]
```

---

## Specification Completeness Formula

A complete specification addresses:

1. **WHAT** - Application purpose, features, data structures
2. **HOW** - User interactions, workflows, algorithms, state changes
3. **WHERE** - Platform, screens, components, navigation paths
4. **WHEN** - Triggers, schedules, conditions, lifecycle events
5. **WHY** - Defaults rationale, validation rules, edge case handling
6. **WHO** - Target users, permissions, access levels

---

## Critical Gaps That Cause Follow-up Questions

| Missing Information | Consequence | Solution |
|---------------------|-------------|----------|
| Default values | Implementation assumes incorrectly | Specify every default explicitly |
| User action sequences | Unclear interaction flow | Detail each user capability per feature |
| Validation constraints | No input validation | Define field-level rules and limits |
| Error handling strategies | Application crashes or poor UX | Specify detection and recovery for each error type |
| Empty state handling | Blank screens confuse users | Define message and UI for no-data scenarios |
| Platform-specific patterns | Wrong UI paradigms used | Explicitly state iOS/Android/Web conventions |
| Navigation paths | Users get stuck | Map all entry/exit points for screens |
| State management | Data inconsistencies | Define how state flows and updates |
| Data persistence | Lost user data | Specify storage method and timing |
| Loading states | No user feedback | Define loading indicators for async operations |

---

## Specification Template

```markdown
# [Application Name]

## Overview
[2-3 sentences describing core functionality, target users, and value proposition]

## Technical Stack
- Platform: [Specific platform]
- Language: [Primary language]
- Framework: [Framework/library]
- UI Framework: [Design system]
- State Management: [Approach]
- Additional Tools: [Build tools, testing, etc.]

## Core Features
1. [Feature Name]: [Functionality] | User Actions: [Specific interactions] | UI Elements: [Components]
2. [Feature Name]: [Functionality] | User Actions: [Specific interactions] | UI Elements: [Components]

## Screen Definitions
- [Screen Name]: [Purpose] | Components: [Elements] | User Capabilities: [Actions] | Navigation: [Entry/exit]

## Data Architecture
- [Model Name]: {
    field: type (constraints, default: value)
  }
- Enumerations: [Name: VALUES]
- Validation Rules: [Constraints]

## Configuration & Settings
- [Setting]: [Type/Range] = [Default] (Purpose)

## System Requirements
- Permissions: [List with justification]
- APIs: [Services with endpoints]
- Background Tasks: [Tasks with triggers]
- Authentication: [Method and flow]
- Storage: [Type and strategy]

## Business Logic
- [Process]: [Algorithm or formula]
- [Calculation]: [Step-by-step logic]

## User Interaction Patterns
- [Action]: [Gesture/input] -> [Response]
- Navigation: [Flow description]
- Validation: [When and how]
- Feedback: [States and messages]

## Edge Cases & Error Handling
- [Scenario]: [Detection] -> [Handling]
- Empty States: [Condition] -> [Display]
- Error States: [Type] -> [Message and recovery]
- Boundaries: [Limit] -> [Behavior]

## Accessibility
- Screen Reader: [Requirements]
- Keyboard Navigation: [Support]
- Contrast: [Standards]
- Text Scaling: [Range]

## Performance
- Load Time: [Target]
- Data Limits: [Maximums]
- Offline: [Capabilities]
- Caching: [Strategy]
```

---

## Best Practices for Single-Prompt Success

1. **Precision Over Brevity**
   - Insufficient: "Users can customize settings"
   - Sufficient: "Users can modify theme (light/dark toggle), adjust font size (slider: 12-20px, default: 16px), enable notifications (toggle, default: true)"

2. **Always Specify Defaults**
   - Insufficient: "columns setting"
   - Sufficient: "columns: Integer = 3 (range: 1-6, user adjustable via stepper control)"

3. **Detail All Interactions**
   - Insufficient: "Display item list"
   - Sufficient: "Display items in scrollable list. Tap item to view details. Long-press to show context menu (edit/delete/share). Swipe left for quick delete. Pull down to refresh."

4. **Define Edge Cases Explicitly**
   - Insufficient: "Handle errors appropriately"
   - Sufficient: "Network timeout: Display 'Connection lost' alert with Retry button. Empty search results: Show 'No results found' message with search tips. Invalid input: Highlight field in red, display inline error message below field."

5. **Specify Platform Conventions**
   - Insufficient: "Add navigation"
   - Sufficient: "iOS: UINavigationController with back button in top-left. Android: Bottom navigation bar with 4 tabs. Web: Persistent top navigation with dropdown menus."

6. **Include Data Flow**
   - Insufficient: "Save user data"
   - Sufficient: "On form submit: Validate locally -> Show loading spinner -> POST to /api/users -> On success: Update local state, navigate to dashboard, show success toast. On failure: Display error message, keep form data, enable retry."

7. **Define State Transitions**
   - Insufficient: "Task status changes"
   - Sufficient: "Task states: TODO -> IN_PROGRESS (user clicks 'Start') -> COMPLETED (user clicks 'Complete') or -> CANCELLED (user clicks 'Cancel'). Cannot transition from COMPLETED to TODO. Display status badge color: TODO=gray, IN_PROGRESS=blue, COMPLETED=green, CANCELLED=red."

---

## Complete Example Specification

```markdown
# TaskMaster - Web Task Management Application

## Overview
A web-based task management application enabling users to create, organize, and track tasks with deadlines. 
Users can categorize tasks by project, set priorities, and filter views by multiple criteria. 
Designed for individual productivity and small team collaboration.

## Technical Stack
- Platform: Web (responsive design)
- Language: TypeScript
- Framework: React 18.2
- UI Framework: Tailwind CSS with custom design system
- State Management: React Context + useReducer
- Build Tools: Vite
- Storage: IndexedDB for offline support, REST API for sync

## Core Features

1. Task Management: Create, edit, delete tasks with title, description, due date, priority
   - User Actions: Click "New Task" button to open form modal, fill required fields, click Save to create. Click any task card to open edit modal. Click delete icon to show confirmation dialog.
   - UI Elements: Task cards with title/due date/priority badge, New Task FAB button (bottom-right), modal forms, confirmation dialogs

2. Filtering System: Filter tasks by status, priority, project, date range
   - User Actions: Click filter chips to toggle filters (multi-select allowed). Click "Clear Filters" to reset. Active filters persist across sessions.
   - UI Elements: Filter chip group (top of list), active filter badges, clear button, filtered count display

3. Project Organization: Group tasks into projects with color-coding
   - User Actions: Create projects via Settings page. Assign tasks to projects via dropdown in task form. View all tasks for a project by selecting project filter.
   - UI Elements: Project dropdown (in task form), project color indicator on task cards, project list in sidebar

4. Priority System: Three-level priority (High/Medium/Low) with visual indicators
   - User Actions: Select priority in task form via radio buttons. Sort task list by priority.
   - UI Elements: Priority badge on task cards (red/yellow/blue), priority selector in form, sort dropdown

## Screen Definitions

- Dashboard: Main task list view
  - Components: Header with app title, filter chips, sort dropdown, task list (scrollable), FAB button, sidebar (collapsible)
  - User Capabilities: View all tasks, apply filters, sort list, click task to edit, click FAB to create, toggle sidebar
  - Navigation: Default landing page, accessible from all pages via logo click
  - State: Requires tasks array, active filters, sort preference

- Task Detail Modal: Create/edit task form
  - Components: Modal overlay, form with title input, description textarea, due date picker, priority radio group, project dropdown, Save/Cancel buttons
  - User Capabilities: Input data, select date (calendar picker), choose priority/project, save or cancel
  - Navigation: Opens from Dashboard (FAB or task click), closes on Save/Cancel
  - State: Requires task object (if editing), project list

- Settings Page: Application configuration
  - Components: Tab navigation (General/Projects/Data), settings panels, save indicator
  - User Capabilities: Create/edit/delete projects, toggle theme, export/import data, clear all data
  - Navigation: Accessible from hamburger menu, returns to Dashboard via back button
  - State: Requires all settings, project list

## Data Architecture

- Task: {
    id: UUID (auto-generated, immutable),
    title: String (max: 200 chars, required, no default),
    description: String (max: 2000 chars, optional, default: ""),
    dueDate: Date (nullable, default: null, must be present or future),
    priority: Enum[HIGH, MEDIUM, LOW] (default: MEDIUM),
    status: Enum[TODO, IN_PROGRESS, COMPLETED, CANCELLED] (default: TODO),
    projectId: UUID (nullable, default: null, foreign key to Project),
    createdAt: DateTime (auto-generated, immutable),
    updatedAt: DateTime (auto-updated on save),
    completedAt: DateTime (nullable, set when status becomes COMPLETED)
  }
  
  Validation:
  - title: Required, trim whitespace, no special characters in first position
  - dueDate: If set, must be >= today
  - status: Can only transition TODO->IN_PROGRESS->COMPLETED, or any->CANCELLED

- Project: {
    id: UUID (auto-generated, immutable),
    name: String (max: 100 chars, required, unique),
    color: String (hex color code, default: "#3B82F6"),
    taskCount: Integer (computed, not stored),
    createdAt: DateTime (auto-generated)
  }
  
  Validation:
  - name: Required, unique (case-insensitive), trim whitespace
  - color: Must be valid hex color

- AppSettings: {
    theme: Enum[LIGHT, DARK, AUTO] (default: AUTO),
    defaultPriority: Enum[HIGH, MEDIUM, LOW] (default: MEDIUM),
    showCompletedTasks: Boolean (default: true),
    sortBy: Enum[DUE_DATE, PRIORITY, CREATED_DATE, TITLE] (default: DUE_DATE),
    sortDirection: Enum[ASC, DESC] (default: ASC)
  }

## Configuration & Settings

- Theme: Toggle (Light/Dark/Auto) = Auto (follows system preference)
- Default Priority: Radio group (High/Medium/Low) = Medium (applied to new tasks)
- Show Completed: Toggle = true (includes completed tasks in list view)
- Sort By: Dropdown (Due Date/Priority/Created/Title) = Due Date
- Sort Direction: Toggle (Ascending/Descending) = Ascending

## System Requirements

- Permissions: None required (browser-based)
- APIs: 
  - REST API at /api/v1/tasks (GET, POST, PUT, DELETE)
  - REST API at /api/v1/projects (GET, POST, PUT, DELETE)
  - Authentication via JWT bearer token
- Background Tasks: 
  - Auto-sync every 5 minutes when online
  - Check for overdue tasks daily at midnight local time
- Authentication: 
  - Email/password login
  - JWT token stored in httpOnly cookie
  - 7-day expiration, refresh token flow
- Storage: 
  - IndexedDB for local task cache (enables offline mode)
  - Sync queue for offline actions
  - Clear cache on logout
- Network Requirements: 
  - Fully functional offline
  - Auto-sync when connection restored
  - Show online/offline indicator in header

## Business Logic & Calculations

- Task Sorting:
  - By Due Date: null dates last, then ascending/descending by date
  - By Priority: HIGH > MEDIUM > LOW, then by created date
  - By Created Date: Ascending/descending by createdAt timestamp
  - By Title: Alphabetical, case-insensitive

- Overdue Detection:
  - Task is overdue if: status != COMPLETED AND dueDate < today
  - Display "Overdue by X days" badge in red

- Project Task Count:
  - Count all non-cancelled tasks with matching projectId
  - Update in real-time when tasks change

- Filter Logic:
  - Multiple filters use AND logic (all must match)
  - Status filter: Show tasks matching selected statuses (OR within status)
  - Priority filter: Show tasks matching selected priorities (OR within priority)
  - Project filter: Show tasks matching selected project
  - Date range filter: Show tasks with dueDate within range (inclusive)

## User Interaction Patterns

- Task Creation: Click FAB -> Modal opens -> Fill form -> Click Save -> Validate -> Create task -> Close modal -> Show success toast -> Scroll to new task
- Task Completion: Click checkbox on task card -> Immediate state change -> Visual feedback (strikethrough, fade) -> Update in background -> If fails, revert with error toast
- Task Deletion: Click delete icon -> Confirmation dialog -> Confirm -> Delete task -> Fade out animation -> Show undo toast (5 seconds) -> If undo, restore task
- Filter Application: Click filter chip -> Toggle active state -> Refilter list -> Animate list change -> Update URL params -> Persist to localStorage
- Navigation: All transitions use 200ms fade
- Input Validation: Real-time for title (character count), on-blur for dates, on-submit for required fields
- Feedback: Loading spinner for async operations > 300ms, success toasts (3s auto-dismiss), error toasts (persist until dismissed)

## Edge Cases & Error Handling

- Empty Task List: Display centered message "No tasks yet" with illustration, "Create your first task" button (opens modal)
- Empty Filtered List: Display "No tasks match your filters" with active filter badges, "Clear filters" button
- Network Error on Save: Display error toast "Unable to save. Changes saved locally and will sync when online.", add to sync queue
- Duplicate Project Name: Inline error below name input "A project with this name already exists", disable Save button
- Invalid Due Date (past): Inline error "Due date must be today or later", highlight field in red
- Empty Title on Submit: Inline error "Title is required", focus title input, disable Save
- Offline Mode: Show blue banner "You're offline. Changes will sync when you reconnect.", enable all features with local storage
- Overdue Tasks: Display red "Overdue" badge, bold due date in red, sort to top when sorting by due date
- Maximum Tasks Reached (1000): Display warning dialog "You've reached the maximum of 1000 tasks. Please archive or delete some tasks to continue."
- Session Expired: Redirect to login page, preserve current state in localStorage, restore after re-login
- Sync Conflict: Show dialog "This task was modified elsewhere. Keep your version or accept the remote version?", display both versions, user chooses

## Accessibility

- Screen Reader: All interactive elements have aria-labels, form fields have associated labels, modal focus trap, announce filter/sort changes
- Keyboard Navigation: Full keyboard support (Tab/Shift+Tab), Enter to submit forms, Escape to close modals, Space to toggle checkboxes/filters
- Color Contrast: WCAG AA compliance (4.5:1 for text, 3:1 for UI components)
- Text Scaling: Support 100%-200% zoom without layout breaking
- Focus Indicators: Visible 2px outline on all interactive elements

## Performance

- Initial Load: < 2 seconds to interactive
- Task List Rendering: Virtualize list beyond 100 items
- Data Limits: Maximum 1000 tasks, 50 projects
- Offline: Full CRUD operations, queue up to 100 pending syncs
- Caching: Cache task list in IndexedDB, invalidate on sync, 7-day expiration for unused data
```

---

## Validation Criteria

Your specification is complete when:

- Any developer can implement the application without asking questions
- Every feature has clear functionality, user interactions, and UI components
- All data models include types, constraints, defaults, and validation rules
- All edge cases have defined detection and handling strategies
- Platform and technical stack are unambiguous
- State management and data flow are explicit
- User feedback mechanisms are specified for all async operations
- Navigation paths are completely mapped
- Accessibility requirements are defined
- Performance constraints are stated

---

## Core Principle

**Objective:** Provide all implementation details in a single specification, enabling immediate development without clarification.

**Standard:** If a detail is relevant to implementation, it must be included. Comprehensive detail prevents ambiguity.

**Formula:** WHAT + HOW + WHERE + WHEN + WHY + WHO = Complete Specification